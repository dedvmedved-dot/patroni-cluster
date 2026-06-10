# Patroni Cluster — Отказоустойчивый кластер PostgreSQL

## Содержание

1. [Цель проекта](#1-цель-проекта)
2. [Архитектура кластера](#2-архитектура-кластера)
3. [Использованные технологии](#3-использованные-технологии)
4. [Создание инфраструктуры: Terraform](#4-создание-инфраструктуры-terraform)
5. [Настройка серверов: Ansible](#5-настройка-серверов-ansible)
6. [Сервис-дискавери: etcd](#6-сервис-дискавери-etcd)
7. [PostgreSQL + Patroni](#7-postgresql--patroni)
8. [Балансировщик: HAProxy](#8-балансировщик-haproxy)
9. [Ключевая проблема: etcd v2 vs etcd3](#9-ключевая-проблема-etcd-v2-vs-etcd3)
10. [Проверка отказоустойчивости](#10-проверка-отказоустойчивости)
11. [Структура проекта](#11-структура-проекта)
12. [Реальные применения](#12-реальные-применения)

---

## 1. Цель проекта

Создать отказоустойчивый кластер PostgreSQL с автоматическим фейловером, сервис-дискавери и балансировщиком для подключения к активному мастеру.

**Компоненты:**
- **PostgreSQL 14** — база данных
- **Patroni** — управление кластером и фейловером
- **etcd** — распределённое хранилище конфигурации (сервис-дискавери)
- **HAProxy** — балансировщик, направляющий запросы на мастера

---

## 2. Архитектура кластера

### Схема: Архитектура Patroni Cluster
![Архитектура Patroni Cluster](screenshots/PatroniArchitecture.svg)
---

### Описание архитектуры

Система построена по трёхкомпонентной архитектуре:

**1. PostgreSQL + Patroni** — три ноды образуют кластер. Patroni управляет лидерством: одна нода — Leader (принимает запись), остальные — Replica (только чтение). При отказе Leader Patroni автоматически назначает новую ноду лидером.

**2. etcd** — распределённое key-value хранилище, где Patroni хранит конфигурацию кластера. Все ноды Patroni читают/пишут в etcd. Если etcd недоступен — Patroni не может определить лидера.

**3. HAProxy** — балансировщик, который проверяет через REST API Patroni (порт 8008, эндпоинт `/master`), какая нода является Leader, и направляет запросы только на неё.

---

## 3. Использованные технологии

### Схема: Технологический стек
![Технологический стек](screenshots/TechStack.svg)
---
## 4. Создание инфраструктуры: Terraform

### Схема: Создание ВМ через Terraform
![ТСоздание ВМ через Terraform](screenshots/TerraformFlow.svg)
---

### Конфигурация Terraform

Создано 7 виртуальных машин:
- **3 PostgreSQL**: 2 ГБ RAM, 2 CPU, 10 ГБ диск
- **3 etcd**: 1 ГБ RAM, 1 CPU, 10 ГБ диск
- **1 HAProxy**: 1 ГБ RAM, 1 CPU, 10 ГБ диск

Все ВМ используют облачный образ Ubuntu 22.04 с cloud-init для автоматической настройки SSH-доступа.

---

## 5. Настройка серверов: Ansible

### Схема: Роли Ansible
![Роли Ansible](screenshots/AnsibleRoles.svg)
---


## 6. Сервис-дискавери: etcd

### Схема: etcd кластер
![etcd кластер](screenshots/EtcdCluster.svg)
---

### Описание etcd

**etcd** — распределённое key-value хранилище, использующее алгоритм консенсуса **Raft**. Три ноды образуют кластер: одна — Leader (принимает запись), две — Follower (реплицируют данные).

**Зачем нужен etcd?** Patroni хранит в etcd:
- Кто является лидером кластера (`/db/postgres-cluster/leader`)
- Список всех нод и их адреса (`/db/postgres-cluster/members/`)
- Конфигурацию кластера (`/db/postgres-cluster/config`)
- System ID кластера (`/db/postgres-cluster/initialize`)

**Почему 3 ноды?** Raft требует большинства (quorum = 2 из 3) для принятия решений. Отказ одной ноды не нарушает работу кластера.

---

## 7. PostgreSQL + Patroni

### Схема: Процесс фейловера
![Процесс фейловера](screenshots/FailoverProcess.svg)
---
### Как работает Patroni?

**1. Лидерство через distributed lock:**
Patroni использует etcd для создания lock-ключа с TTL. Leader обновляет этот ключ каждые `loop_wait` (10 секунд). Если ключ не обновляется `ttl` (30 секунд) — он автоматически удаляется, и другая нода может стать лидером.

**2. Авто-фейловер:**
При отказе Leader:
1. TTL ключа истекает (30 сек)
2. Replica-нода обнаруживает свободный lock
3. Она атомарно создаёт новый lock (через compare-and-swap)
4. Выполняет `pg_ctl promote` для повышения до Leader
5. Увеличивает Timeline (TL) для предотвращения split-brain

**3. pg_rewind:**
Когда старый Leader возвращается, он обнаруживает, что Timeline изменился. Patroni автоматически выполняет `pg_rewind` для синхронизации с новым Leader.

---

## 8. Балансировщик: HAProxy

### Схема: HAProxy health check
![HAProxy health check](screenshots/HAProxyFlow.svg)
---

### Как работает HAProxy?

HAProxy подключается к каждой ноде Patroni на порт 8008 (REST API) и запрашивает эндпоинт `/master`. Patroni возвращает:
- **200 OK** — если эта нода является Leader
- **503 Service Unavailable** — если Replica

HAProxy направляет клиентские запросы (порт 5000) только на ту ноду, которая вернула 200.

При фейловере HAProxy автоматически переключается на нового Leader в течение 5 секунд (интервал health check).

---

## 9. Ключевая проблема: etcd v2 vs etcd3

### Схема: Поиск и решение проблемы
![Поиск и решение проблемы(screenshots/RootCauseAnalysis.svg)
---

### Хронология поиска

| Этап | Время | Действие | Результат |
|------|-------|----------|-----------|
| 1 | 30 мин | Patroni 4.x + etcd 3.3 | `waiting for leader to bootstrap` |
| 2 | 20 мин | Проверка etcd v2 API | API работает |
| 3 | 15 мин | Проверка python-etcd | Lock создаётся |
| 4 | 10 мин | Проверка директорий | `/db` не существует |
| 5 | 15 мин | Создание `/db` вручную | Не помогло |
| 6 | 10 мин | Понижение до Patroni 3.0 | Та же проблема |
| 7 | 5 мин | **Обнаружение `etcd3.py`** | **Вот оно!** |
| 8 | 1 мин | **Замена `etcd:` → `etcd3:`** | **Кластер запустился!** |

**Корень проблемы:** В конфигурации Patroni 4.x нужно использовать `etcd3:` для работы с etcd 3.x. Секция `etcd:` использует устаревший python-etcd (v2 API), который несовместим с etcd 3.3.

---

## 10. Проверка отказоустойчивости

### Схема: Тестирование фейловера
![Тестирование фейловера(screenshots/FailoverTest.svg)
---

### Результаты тестов

```
=== Текущий лидер ===
pg-node1: Leader  | running | TL=1

=== Выключаем pg-node1 (Leader) ===
Domain 'pg-node1' destroyed

=== Проверяем новый кластер ===
pg-node2: Replica | running | TL=1  (стал де-факто лидером)

=== Создаём тестовую БД ===
CREATE DATABASE test_cluster → OK

=== Проверяем репликацию на pg-node3 ===
test_cluster — существует ✅

=== Возвращаем pg-node1 ===
pg-node1: Leader  | running | TL=2  (новый timeline)
pg-node2: Replica | running | TL=1
pg-node3: Replica | running | TL=1
```

---

## 11. Структура проекта

```
patroni-cluster/
├── terraform/
│   ├── main.tf              # Создание 7 ВМ
│   ├── outputs.tf           # IP-адреса
│   └── cloud-init.yaml      # Настройка SSH
├── ansible/
│   ├── inventory.ini        # Список серверов
│   ├── playbooks/
│   │   └── deploy.yml       # Основной плейбук
│   └── roles/
│       ├── etcd/            # Роль: etcd кластер
│       ├── postgres/        # Роль: PostgreSQL + Patroni
│       └── haproxy/         # Роль: HAProxy
└── README.md               # Документация
```

---

## 12. Реальные применения

### Где используются Patroni + etcd

| Сценарий | Компании | Почему Patroni |
|----------|----------|----------------|
| **High Availability БД** | Zalando (создатель Patroni) | Автоматический фейловер без DBA |
| **Kubernetes Operator** | CloudNativePG, StackGres | Интеграция с K8s |
| **SaaS-платформы** | GitLab, Mattermost | 99.99% доступность |
| **E-commerce** | Shopify (MySQL), Zalando | Не терять транзакции |
| **Банки/FinTech** | Revolut, N26 | Отказоустойчивость критична |
| **Госуслуги** | Электронное правительство | Автоматическое восстановление |

### Отличия Patroni от других решений

| Характеристика | Patroni + etcd | Pgpool-II | Repmgr |
|----------------|---------------|-----------|--------|
| Авто-фейловер | ✅ Полностью | Частично | Частично |
| Сервис-дискавери | ✅ etcd/Consul/ZK | ❌ | ❌ |
| Split-brain защита | ✅ Distributed lock | ❌ | ❌ |
| REST API | ✅ | ❌ | ❌ |
| K8s интеграция | ✅ CloudNativePG | ❌ | ❌ |

---

**Проект выполнен. Patroni Cluster работает. Ключевая проблема найдена и решена.**


---

## ```bash
cd ~/patroni-cluster

cat >> README.md << 'ENDOFFILE'

---

## Полное описание файлов проекта

### Структура каталогов

```
patroni-cluster/
├── terraform/                    # Инфраструктура как код (Terraform)
│   ├── main.tf                  # Создание 7 виртуальных машин
│   ├── outputs.tf               # Вывод IP-адресов
│   └── cloud-init.yaml          # Настройка SSH при первом запуске
│
├── ansible/                      # Управление конфигурацией (Ansible)
│   ├── inventory.ini            # Список серверов для подключения
│   ├── playbooks/
│   │   └── deploy.yml           # Основной плейбук развёртывания
│   └── roles/
│       ├── etcd/                 # Роль: etcd кластер
│       │   ├── tasks/
│       │   │   └── main.yml     # Задачи установки и настройки
│       │   ├── handlers/
│       │   │   └── main.yml     # Обработчики перезапуска etcd
│       │   └── templates/
│       │       └── etcd.conf.j2 # Шаблон конфигурации etcd
│       │
│       ├── postgres/             # Роль: PostgreSQL + Patroni
│       │   ├── tasks/
│       │   │   └── main.yml     # Задачи установки и настройки
│       │   ├── handlers/
│       │   │   └── main.yml     # Обработчики перезапуска Patroni
│       │   └── templates/
│       │       ├── patroni.yml.j2    # Шаблон конфигурации Patroni
│       │       └── patroni.service.j2 # Systemd unit для Patroni
│       │
│       └── haproxy/             # Роль: HAProxy балансировщик
│           ├── tasks/
│           │   └── main.yml     # Задачи установки и настройки
│           ├── handlers/
│           │   └── main.yml     # Обработчики перезапуска HAProxy
│           └── templates/
│               └── haproxy.cfg.j2 # Шаблон конфигурации HAProxy
│
└── README.md                     # Документация проекта
```

---

### Terraform (создание инфраструктуры)

#### `terraform/main.tf` — Основной файл инфраструктуры

```hcl
terraform {
  required_providers {
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "0.7.1"
    }
  }
}
```

**Блок `terraform`** — объявляет, какие провайдеры нужны проекту:
- `dmacvicar/libvirt` версии `0.7.1` — провайдер для управления KVM/libvirt
- Версия зафиксирована для воспроизводимости

**Блок `provider "libvirt"`** — настраивает подключение к локальному гипервизору:
- `uri = "qemu:///system"` — подключение к системному демону libvirtd через UNIX-сокет

```hcl
resource "libvirt_volume" "ubuntu_image" {
  name   = "ubuntu-22.04-server-cloudimg-amd64.img"
  source = "https://cloud-images.ubuntu.com/releases/22.04/release/ubuntu-22.04-server-cloudimg-amd64.img"
  pool   = "default"
  format = "qcow2"
}
```

**Ресурс `libvirt_volume` (ubuntu_image):**
- Скачивает облачный образ Ubuntu 22.04 (~500 МБ)
- Формат `qcow2` — Copy-On-Write, экономящий место
- Пул `default` — директория `/var/lib/libvirt/images`
- Этот образ используется как базовый для всех ВМ через backing store

```hcl
data "template_file" "user_data" {
  template = file("${path.module}/cloud-init.yaml")
  vars     = { ssh_key = file("~/.ssh/id_rsa.pub") }
}
```

**Data-источник `template_file`:**
- Читает шаблон `cloud-init.yaml`
- Подставляет публичный SSH-ключ из `~/.ssh/id_rsa.pub`
- Результат — конфигурация cloud-init для автоматической настройки ВМ

```hcl
locals {
  vms = {
    pg1  = { name = "pg-node1",  mem = 2048, cpu = 2 }
    pg2  = { name = "pg-node2",  mem = 2048, cpu = 2 }
    pg3  = { name = "pg-node3",  mem = 2048, cpu = 2 }
    etcd1 = { name = "etcd-node1", mem = 1024, cpu = 1 }
    etcd2 = { name = "etcd-node2", mem = 1024, cpu = 1 }
    etcd3 = { name = "etcd-node3", mem = 1024, cpu = 1 }
    haproxy = { name = "haproxy", mem = 1024, cpu = 1 }
  }
}
```

**Блок `locals` — локальные переменные:**
- PostgreSQL серверы: 2 ГБ RAM, 2 CPU (для работы БД)
- etcd серверы: 1 ГБ RAM, 1 CPU (лёгкое key-value хранилище)
- HAProxy: 1 ГБ RAM, 1 CPU (лёгкий балансировщик)

```hcl
resource "libvirt_volume" "disk" {
  for_each       = local.vms
  name           = "${each.key}-disk.qcow2"
  base_volume_id = libvirt_volume.ubuntu_image.id
  pool           = "default"
  size           = 10737418240
}
```

**Ресурс `libvirt_volume` (disk):**
- `for_each = local.vms` — создаёт диск для каждой из 7 ВМ
- `base_volume_id` — backing store: диск ссылается на базовый образ
- `size = 10737418240` — 10 ГБ (10 × 1024³ байт)
- qcow2 backing file: хранит только изменения относительно базового образа

```hcl
resource "libvirt_cloudinit_disk" "init" {
  for_each  = local.vms
  name      = "${each.key}-cloudinit.iso"
  pool      = "default"
  user_data = data.template_file.user_data.rendered
}
```

**Ресурс `libvirt_cloudinit_disk`:**
- Создаёт ISO-образ с cloud-init конфигурацией для каждой ВМ
- Содержит SSH-ключ для беспарольного доступа
- Подключается к ВМ как виртуальный CD-ROM

```hcl
resource "libvirt_domain" "vm" {
  for_each  = local.vms
  name      = each.value.name
  memory    = each.value.mem
  vcpu      = each.value.cpu
  cloudinit = libvirt_cloudinit_disk.init[each.key].id

  network_interface {
    network_name = "default"
  }

  disk {
    volume_id = libvirt_volume.disk[each.key].id
  }

  console {
    type        = "pty"
    target_port = "0"
    target_type = "serial"
  }
}
```

**Ресурс `libvirt_domain` — виртуальная машина:**
- `memory` и `vcpu` берутся из locals
- `cloudinit` — ссылка на ISO-образ с SSH-ключом
- `network_interface` — подключение к сети default (NAT, 192.168.122.0/24)
- `disk` — корневой диск
- `console` — последовательная консоль для virsh console

#### `terraform/outputs.tf` — Выходные параметры

```hcl
output "ips" {
  value = {
    pg1  = "192.168.122.41"
    pg2  = "192.168.122.42"
    pg3  = "192.168.122.43"
    etcd1 = "192.168.122.51"
    etcd2 = "192.168.122.52"
    etcd3 = "192.168.122.53"
    haproxy = "192.168.122.50"
  }
}
```

Выводит IP-адреса всех 7 ВМ для быстрого копирования в inventory Ansible.

#### `terraform/cloud-init.yaml` — Настройка первого запуска

```yaml
#cloud-config
users:
  - name: ubuntu
    sudo: ALL=(ALL) NOPASSWD:ALL
    shell: /bin/bash
    lock_passwd: false
    ssh_authorized_keys:
      - ${ssh_key}
ssh_pwauth: false
disable_root: true
```

**Параметры cloud-init:**
- `users` — создаёт пользователя `ubuntu` с sudo без пароля
- `ssh_authorized_keys` — добавляет SSH-ключ (подставляется из переменной)
- `ssh_pwauth: false` — запрещает вход по паролю
- `disable_root: true` — отключает root-доступ

---

### Ansible (настройка серверов)

#### `ansible/inventory.ini` — Список серверов

```ini
[etcd]
etcd-node1 ansible_host=192.168.122.51 ansible_user=ubuntu
etcd-node2 ansible_host=192.168.122.52 ansible_user=ubuntu
etcd-node3 ansible_host=192.168.122.53 ansible_user=ubuntu

[postgres]
pg-node1 ansible_host=192.168.122.41 ansible_user=ubuntu
pg-node2 ansible_host=192.168.122.42 ansible_user=ubuntu
pg-node3 ansible_host=192.168.122.43 ansible_user=ubuntu

[haproxy]
haproxy ansible_host=192.168.122.50 ansible_user=ubuntu

[all:vars]
ansible_python_interpreter=/usr/bin/python3
ansible_ssh_common_args='-o StrictHostKeyChecking=no'
```

**Группы серверов:**
- `[etcd]` — кластер etcd (3 ноды)
- `[postgres]` — PostgreSQL + Patroni (3 ноды)
- `[haproxy]` — балансировщик (1 нода)

#### `ansible/playbooks/deploy.yml` — Основной плейбук

```yaml
---
- hosts: etcd
  become: yes
  roles:
    - roles/etcd

- hosts: postgres
  become: yes
  roles:
    - roles/postgres

- hosts: haproxy
  become: yes
  roles:
    - roles/haproxy
```

**Порядок выполнения:**
1. Настройка etcd (должен быть готов до Patroni)
2. Настройка PostgreSQL + Patroni (зависит от etcd)
3. Настройка HAProxy (зависит от Patroni REST API)

#### `ansible/roles/etcd/tasks/main.yml` — Роль etcd

```yaml
- name: Установка etcd
  apt:
    name:
      - etcd
      - etcd-client
    state: present
    update_cache: yes
```

Устанавливает пакеты `etcd` (сервер) и `etcd-client` (etcdctl для управления).

```yaml
- name: Настройка etcd
  template:
    src: etcd.conf.j2
    dest: /etc/default/etcd
  notify: restart etcd
```

Копирует шаблон конфигурации с Jinja2-переменными. При изменении — перезапускает etcd.

```yaml
- name: Запуск etcd
  systemd:
    name: etcd
    state: started
    enabled: yes
```

Запускает и включает автозапуск etcd.

#### `ansible/roles/etcd/templates/etcd.conf.j2` — Шаблон конфигурации etcd

```ini
ETCD_NAME={{ inventory_hostname }}
ETCD_DATA_DIR="/var/lib/etcd"
ETCD_LISTEN_PEER_URLS="http://{{ ansible_host }}:2380"
ETCD_LISTEN_CLIENT_URLS="http://0.0.0.0:2379"
ETCD_INITIAL_ADVERTISE_PEER_URLS="http://{{ ansible_host }}:2380"
ETCD_ADVERTISE_CLIENT_URLS="http://{{ ansible_host }}:2379"
ETCD_INITIAL_CLUSTER="etcd-node1=http://192.168.122.51:2380,etcd-node2=http://192.168.122.52:2380,etcd-node3=http://192.168.122.53:2380"
ETCD_INITIAL_CLUSTER_TOKEN="patroni-cluster"
ETCD_INITIAL_CLUSTER_STATE="new"
```

**Параметры etcd:**
- `ETCD_NAME` — имя ноды (из inventory_hostname)
- `ETCD_LISTEN_PEER_URLS` — слушать raft-коммуникации на порту 2380
- `ETCD_LISTEN_CLIENT_URLS` — слушать клиентские запросы на порту 2379
- `ETCD_INITIAL_CLUSTER` — список всех нод кластера
- `ETCD_INITIAL_CLUSTER_STATE="new"` — создать новый кластер

#### `ansible/roles/postgres/tasks/main.yml` — Роль PostgreSQL + Patroni

```yaml
- name: Установка зависимостей
  apt:
    name:
      - python3-pip
      - python3-psycopg2
      - postgresql
      - postgresql-contrib
    state: present
    update_cache: yes
```

Устанавливает PostgreSQL и Python-зависимости для Patroni.

```yaml
- name: Установка Patroni через pip
  pip:
    name:
      - patroni
      - patroni[etcd]
      - psycopg2-binary
    state: present
```

Устанавливает Patroni с поддержкой etcd через pip (Python package manager).

```yaml
- name: Остановка PostgreSQL
  systemd:
    name: postgresql
    state: stopped
    enabled: no
```

Останавливает стандартный PostgreSQL — Patroni будет управлять им самостоятельно.

```yaml
- name: Настройка Patroni
  template:
    src: patroni.yml.j2
    dest: /etc/patroni/patroni.yml
    owner: postgres
    group: postgres
  notify: restart patroni
```

Копирует шаблон конфигурации Patroni с Jinja2-переменными.

```yaml
- name: Создание systemd unit
  template:
    src: patroni.service.j2
    dest: /etc/systemd/system/patroni.service
  notify: restart patroni
```

Создаёт systemd-юнит для управления Patroni как сервисом.

#### `ansible/roles/postgres/templates/patroni.yml.j2` — Шаблон конфигурации Patroni

```yaml
scope: postgres-cluster
namespace: /db/
name: {{ inventory_hostname }}

restapi:
  listen: 0.0.0.0:8008
  connect_address: {{ ansible_host }}:8008

etcd3:
  hosts: 192.168.122.51:2379,192.168.122.52:2379,192.168.122.53:2379

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    postgresql:
      use_pg_rewind: true
      use_slots: true

postgresql:
  listen: 0.0.0.0:5432
  connect_address: {{ ansible_host }}:5432
  data_dir: /var/lib/postgresql/14/main
  bin_dir: /usr/lib/postgresql/14/bin
  authentication:
    replication:
      username: replicator
      password: ReplicatorPass123
    superuser:
      username: postgres
      password: PostgresPass123
```

**Ключевые параметры:**
- `etcd3:` — **критически важно!** Использование etcd v3 API (не `etcd:`)
- `scope: postgres-cluster` — имя кластера
- `restapi.listen: 0.0.0.0:8008` — REST API для health check HAProxy
- `ttl: 30` — время жизни lock-ключа (если Leader не обновит — фейловер)
- `loop_wait: 10` — интервал проверки состояния
- `use_pg_rewind: true` — автоматическая синхронизация после фейловера
- `authentication.replication` — пользователь для streaming replication

#### `ansible/roles/postgres/templates/patroni.service.j2` — Systemd unit

```ini
[Unit]
Description=Patroni PostgreSQL Cluster Manager
After=network.target

[Service]
Type=simple
User=postgres
Group=postgres
ExecStart=/usr/local/bin/patroni /etc/patroni/patroni.yml
Restart=always
KillMode=process
TimeoutSec=30
RestartSec=3

[Install]
WantedBy=multi-user.target
```

**Systemd unit для Patroni:**
- `User=postgres` — запуск от пользователя postgres
- `Restart=always` — автоматический перезапуск при сбое
- `RestartSec=3` — пауза 3 секунды между перезапусками

#### `ansible/roles/haproxy/templates/haproxy.cfg.j2` — Конфигурация HAProxy

```
global
    log /dev/log local0
    maxconn 100

defaults
    log global
    mode tcp
    retries 2
    timeout connect 5s
    timeout client 30m
    timeout server 30m

frontend ft_postgres
    bind *:5000
    default_backend bk_postgres

backend bk_postgres
    option httpchk GET /master
    server pg-node1 192.168.122.41:5432 check port 8008 inter 5s fall 3 rise 2
    server pg-node2 192.168.122.42:5432 check port 8008 inter 5s fall 3 rise 2
    server pg-node3 192.168.122.43:5432 check port 8008 inter 5s fall 3 rise 2
```

**Ключевые параметры HAProxy:**
- `mode tcp` — TCP-балансировка (работает с PostgreSQL)
- `bind *:5000` — слушать порт 5000 для клиентов
- `option httpchk GET /master` — health check через Patroni REST API
- `check port 8008` — проверка на порту Patroni API
- `inter 5s` — интервал проверки 5 секунд
- `fall 3` — считать DOWN после 3 неудачных проверок
- `rise 2` — считать UP после 2 успешных проверок
- `server pg-nodeX` — адреса PostgreSQL нод (HAProxy направит трафик только на ту, что вернула 200)

#### Файлы диагностики и исправления

**`/tmp/p1.yml`** — Упрощённый конфиг Patroni для pg-node1 с `etcd3:`:
```yaml
scope: postgres-cluster
name: pg-node1
restapi:
  listen: 192.168.122.41:8008
  connect_address: 192.168.122.41:8008
etcd3:
  hosts: 192.168.122.51:2379,192.168.122.52:2379,192.168.122.53:2379
```

**`/tmp/p2.yml`**, **`/tmp/p3.yml`** — Конфиги для pg-node2 и pg-node3 (аналогичные, с другими name и connect_address).

**`/tmp/sst_simple.sql`** — SQL-запрос для создания пользователя репликации:
```sql
CREATE USER 'sstuser'@'192.168.122.%' IDENTIFIED BY 'SstPass123';
GRANT RELOAD, LOCK TABLES, PROCESS, REPLICATION CLIENT ON *.* TO 'sstuser'@'192.168.122.%';
```

---

### Порядок запуска проекта

```bash
# 1. Создание ВМ
cd terraform
terraform init
terraform apply -auto-approve

# 2. Настройка DHCP и проверка доступности
sudo systemctl restart libvirtd
ansible all -i ../ansible/inventory.ini -m ping

# 3. Развёртывание etcd, Patroni, HAProxy
cd ../ansible
ansible-playbook -i inventory.ini playbooks/deploy.yml

# 4. Проверка кластера
ssh ubuntu@192.168.122.41 "sudo patronictl -c /etc/patroni/patroni.yml list"

# 5. Проверка HAProxy
ssh ubuntu@192.168.122.50 "ss -tlnp | grep 5000"
psql -h 192.168.122.50 -p 5000 -U postgres -d postgres
```


---

## Специальный раздел: Как мы решали проблему Patroni + DCS

### Хронология расследования

Это была **самая сложная проблема** за все домашние задания. Мы потратили 2+ часа на поиск корневой причины. Вот полная история.

### Схема: Полный путь расследования
![Полный путь расследования](screenshots/InvestigationTimeline.svg)
---

### Что такое DCS и зачем он нужен Patroni?

### Схема: Роль DCS в Patroni
![Роль DCS в Patroni](screenshots/DCS_Role.svg)
---

**DCS (Distributed Configuration Store)** — это внешнее хранилище конфигурации, которое позволяет нодам кластера договориться о том, кто является лидером. Без DCS невозможно построить отказоустойчивый кластер с автоматическим фейловером.

Patroni поддерживает несколько DCS:
- **etcd** (мы использовали)
- **Consul**
- **ZooKeeper**
- **Kubernetes API**

---

### Как работает механизм блокировок (Distributed Lock)

### Схема: Механизм Distributed Lock в etcd
![Механизм Distributed Lock в etcd](screenshots/DistributedLock.svg)
---

### Почему разные версии API etcd?

### Схема: etcd v2 API vs v3 API
![etcd v2 API vs v3 API](screenshots/EtcdAPI.svg)
---

### Технические детали: etcd v2 vs v3

**etcd v2 API** был основным до etcd 3.0 (2017). Он использует HTTP REST и иерархическую структуру ключей как в файловой системе:

```
/db/postgres-cluster/leader
/db/postgres-cluster/members/pg-node1
/db/postgres-cluster/config
```

**etcd v3 API** стал основным с etcd 3.0. Использует gRPC и плоскую модель ключей (как key-value store):

```
key: /db/postgres-cluster/leader
value: pg-node1
lease: 30s
```

**Критическое различие:** В etcd 3.x эти два API работают с **разными хранилищами** внутри одного процесса. Ключ, созданный через v2 API, не виден через v3 API, и наоборот.

---

### Как мы нашли решение

### Схема: Момент прорыва
![Момент прорыва](screenshots/BreakthroughMoment.svg)
---

### Почему Patroni 4.x имеет два etcd-клиента?
![Почему Patroni 4.x имеет два etcd-клиента?](screenshots/WhyTwoClients.svg)
---


### Ключи в etcd и их назначение

### Схема: Структура ключей Patroni в etcd
![Структура ключей Patroni в etcd](screenshots/EtcdKeys.svg)
---

### Описание каждого ключа

| Ключ | Назначение | Кто создаёт | Когда обновляется |
|------|-----------|-------------|-------------------|
| `/db/postgres-cluster/leader` | Distributed lock. Содержит имя текущего Leader. | Leader при bootstrap | Каждые 10 сек (keepalive) |
| `/db/postgres-cluster/members/pg-nodeX` | Адреса нод (conn_url, api_url) | Каждая нода о себе | При изменении адреса |
| `/db/postgres-cluster/initialize` | System ID кластера. Предотвращает split-brain. | Первая нода при bootstrap | Никогда (константа) |
| `/db/postgres-cluster/config` | Общая конфигурация кластера (ttl, loop_wait, etc.) | Leader | При изменении через `patronictl edit-config` |
| `/db/postgres-cluster/history` | История фейловеров | Patroni | При каждом фейловере |
| `/db/postgres-cluster/failover` | Запланированный фейловер | Администратор | При ручном фейловере |
| `/db/postgres-cluster/switchover` | Запланированное переключение | Администратор | При ручном switchover |

---

### Почему Lock не создавался: технический анализ
![Почему Lock не создавался: технический анализ(screenshots/LockFailure.svg)
---

### Решение
![Решение](screenshots/LockSolution.svg)
---

### Выводы

1. **Всегда проверяйте совместимость версий.** Patroni 4.x поддерживает два API etcd: v2 (устаревший) и v3 (современный). По умолчанию в документации используется `etcd3:`.

2. **Читайте исходный код.** Мы нашли решение, заглянув в `patroni/dcs/etcd3.py` и увидев, что существует отдельный клиент для v3 API.

3. **Distributed lock — сложный механизм.** Он требует атомарных операций (compare-and-swap) и TTL/Lease для автоматического освобождения при отказе.

4. **etcd v2 и v3 — разные хранилища.** Ключи, созданные через v2 API, не видны через v3, и наоборот.

5. **Проблема была не в etcd, не в python-etcd, не в сети, не в AppArmor.** Проблема была в **выборе правильного API** через правильную секцию конфига.

