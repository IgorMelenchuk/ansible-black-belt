

# 🧩 **МОДУЛЬ 1. ОСНОВЫ ANSIBLE**

---

## 🎯 Цель

Понять, **что такое Ansible**, как он работает, как создавать первые **playbook’и**, управлять **inventory** и выполнять **автоматизацию** без агентов.
После этого модуля ты сможешь уверенно управлять несколькими серверами одной командой.

---

## 🔍 1. Что такое Ansible и зачем он нужен

**Ansible** — это инструмент для автоматизации серверной инфраструктуры.
Он позволяет **управлять конфигурациями, устанавливать пакеты, деплоить приложения, создавать пользователей, настраивать сервисы — всё через код.**

### 💡 Принцип работы:

Ansible подключается к серверам **по SSH**, выполняет команды и гарантирует **идемпотентность** — повторный запуск не меняет уже настроенное состояние.

---

### 📦 Основные понятия

| Термин           | Описание                                                                             |
| ---------------- | ------------------------------------------------------------------------------------ |
| **Control node** | Хост, где установлен Ansible и откуда запускаются команды                            |
| **Managed node** | Управляемая машина, к которой Ansible подключается по SSH                            |
| **Inventory**    | Список хостов, с которыми Ansible работает                                           |
| **Playbook**     | YAML-файл с описанием задач                                                          |
| **Task**         | Отдельное действие (например, “установить nginx”)                                    |
| **Module**       | Мини-программа, которая делает конкретную задачу (yum, apt, copy, template и т.д.)   |
| **Role**         | Организованный набор tasks, templates, vars и handlers                               |
| **Handler**      | Специальная задача, выполняемая при изменении состояния (например, перезапуск nginx) |

---

## ⚙️ 2. Установка Ansible

### 🐧 Ubuntu / Debian:

```bash
sudo apt update
sudo apt install -y ansible
```

Проверим версию:

```bash
ansible --version
```

---

## 🧩 3. Inventory — список управляемых машин

Inventory говорит Ansible, **куда** подключаться.
Формат может быть **INI** или **YAML**.

### Пример (INI):

`inventory.ini`

```ini
[web]
192.168.10.11
192.168.10.12

[db]
192.168.10.21

[all:vars]
ansible_user=igor
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

> 🔸 `[web]`, `[db]` — группы серверов.
> 🔸 В секции `[all:vars]` задаются общие переменные для всех хостов.

---

### Пример (YAML):

`inventory.yml`

```yaml
all:
  hosts:
    localhost:
      ansible_connection: local
  children:
    web:
      hosts:
        192.168.10.11:
        192.168.10.12:
    db:
      hosts:
        192.168.10.21:
  vars:
    ansible_user: igor
    ansible_ssh_private_key_file: ~/.ssh/id_rsa
```

---

Проверим подключение к хостам:

```bash
ansible all -i inventory.ini -m ping
```

> `-m ping` — модуль “ping”, проверяет доступность по SSH.
> Если всё работает — увидишь зелёные “pong” в ответ.

---

## 🧠 4. Playbook — сердце Ansible

Playbook — это YAML-файл, где мы описываем **что и где сделать**.

### Пример:

`install_nginx.yml`

```yaml
---
- name: Устанавливаем Nginx на web-серверах
  hosts: web
  become: yes     # выполняем от root
  tasks:
    - name: Устанавливаем пакет nginx
      apt:
        name: nginx
        state: present

    - name: Запускаем и включаем nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

### Запуск:

```bash
ansible-playbook -i inventory.ini install_nginx.yml
```

> `become: yes` — даёт root-права.
> `state: present` — гарантирует, что пакет установлен (идемпотентно).

---

## 🧰 5. Переменные (Variables)

Ansible позволяет задавать значения один раз и переиспользовать их в разных местах.

Пример:
`install_nginx.yml`

```yaml
---
- hosts: web
  become: yes
  vars:
    package_name: nginx
  tasks:
    - name: Устанавливаем {{ package_name }}
      apt:
        name: "{{ package_name }}"
        state: present
```

> Переменные оборачиваются в двойные фигурные скобки `{{ }}`.
> Можно использовать в названиях, путях, командах и шаблонах.

---

## 🧾 6. Handlers и notify

**Handlers** — это задачи, которые выполняются только при изменении состояния.
Например: если конфигурация изменилась — перезапустить сервис.

```yaml
---
- hosts: web
  become: yes
  tasks:
    - name: Обновляем конфиг nginx
      copy:
        src: nginx.conf
        dest: /etc/nginx/nginx.conf
      notify: restart nginx

  handlers:
    - name: restart nginx
      service:
        name: nginx
        state: restarted
```

> Здесь `notify` вызывает handler **только если файл был изменён**.
> Если изменений нет — сервис не трогается.

---

## 🧱 7. Теги и выбор задач

Иногда нужно запустить **только часть** playbook’а.

```yaml
- name: Устанавливаем nginx
  apt:
    name: nginx
    state: present
  tags: install

- name: Запускаем nginx
  service:
    name: nginx
    state: started
  tags: start
```

Запуск только задачи с тегом `install`:

```bash
ansible-playbook -i inventory.ini site.yml --tags install
```

---

## 🔒 8. Принцип идемпотентности

Ansible **никогда не делает одно и то же дважды**:

* Если пакет уже установлен — он не переустанавливается.
* Если конфиг не менялся — handler не вызывается.
* Это гарантирует стабильность при повторных запусках.

---

## 🧩 9. Как работает под капотом

1. Ansible читает inventory и конфиг (`ansible.cfg`).
2. Подключается к каждому хосту по SSH.
3. Загружает модули на целевой сервер.
4. Выполняет задачи.
5. Собирает факты (`ansible_facts`) — OS, IP, CPU, память.
6. Формирует отчёт в JSON.

> Всё работает **без установки агентов** — Ansible использует обычный SSH и Python на целевой машине.

---

## 🔧 10. Практические задания

### 🧩 Задание 1. Проверка доступности хостов

Создай inventory и проверь SSH-доступ:

```bash
ansible all -i inventory.ini -m ping
```

### 🧩 Задание 2. Установка пакета

Создай playbook `install_htop.yml`, который:

* устанавливает `htop`,
* проверяет его наличие,
* выводит сообщение `"htop установлен"`.

### 🧩 Задание 3. Handler

Создай playbook `nginx_config.yml`, который:

* копирует шаблон `nginx.conf`,
* вызывает handler `restart nginx` при изменении.

---

## 🧠 Тест для самопроверки

1. Что делает параметр `become: yes`?
2. Чем отличаются handlers от обычных tasks?
3. Как Ansible подключается к целевым хостам?
4. Что значит идемпотентность?
5. Для чего нужен `--tags` при запуске?

---

## 🧠 Best Practices

✅ Используй `ansible_user` и ключи в inventory — не вводи пароли.
✅ Всегда тестируй `--check` перед деплоем (dry-run).
✅ Храни playbooks в Git.
✅ Один playbook — одна логическая цель (не мешай всё подряд).
✅ Всегда используй handlers для рестартов сервисов.

---

## 💪 После этого модуля ты умеешь:

* Подключаться к серверам по SSH через Ansible
* Создавать inventory в INI и YAML
* Писать базовые playbook’и
* Использовать переменные и handlers
* Понимать идемпотентность и логику Ansible

---

# 🧠 **МОДУЛЬ 2. АРХИТЕКТУРА И ПРИНЦИПЫ РАБОТЫ ANSIBLE**

---

## 🎯 Цель

Разобраться в устройстве Ansible — от Control Node до Managed Node, понять, **как исполняются playbook’и, как работает “become”, что такое facts, precedence переменных и check-mode**.
Научиться создавать собственные модули и управлять выводом результатов.

---

## 🏗️ 1. Архитектура Ansible

```
┌──────────────────────────────────────────────┐
│                Control Node                  │
│ (ansible / ansible-playbook / ansible-galaxy)│
└────────────┬─────────────────────────────────┘
             │ SSH (без агента)
┌────────────┴─────────────────────────────────┐
│                 Managed Node                 │
│ (Python + модули выполняются локально)       │
└──────────────────────────────────────────────┘
```

### 📘 Как это работает:

1. Ansible читает **inventory** и **ansible.cfg**.
2. Подключается по **SSH** (или WinRM для Windows).
3. Копирует на целевой хост **модуль Python** (например `apt.py`).
4. Выполняет его, получает JSON-ответ.
5. Удаляет временные файлы.

→ Всё **без агента**, без фоновых процессов.

---

## ⚙️ 2. Основные исполняемые команды

| Команда             | Назначение                                 |
| ------------------- | ------------------------------------------ |
| `ansible`           | однократный запуск задачи на группе хостов |
| `ansible-playbook`  | выполнение сценария (playbook.yml)         |
| `ansible-config`    | просмотр активной конфигурации             |
| `ansible-inventory` | тест и вывод списка хостов                 |
| `ansible-doc`       | документация по модулям                    |
| `ansible-galaxy`    | скачивание ролей из репозитория            |

Пример:

```bash
ansible all -m ping
ansible web -a "uptime"
ansible-inventory -i inventory.yml --list
ansible-doc -s apt
```

---

## ⚙️ 3. Конфигурация Ansible (`ansible.cfg`)

При запуске Ansible ищет конфиг в порядке приоритета:

1. `ANSIBLE_CONFIG` (если задана переменная окружения)
2. `ansible.cfg` в текущей директории
3. `~/.ansible.cfg`
4. `/etc/ansible/ansible.cfg`

Пример рабочего файла:

```ini
[defaults]
inventory = ./inventory.yml
remote_user = igor
host_key_checking = False
retry_files_enabled = False
forks = 10
timeout = 30
log_path = ./ansible.log
```

> 💡 `forks` — число параллельных потоков (по умолчанию 5).
> 💡 `host_key_checking=False` — не требует ручного подтверждения ключей.
> 💡 `log_path` — сохраняет stdout/stderr в файл для дебага.

---

## 🔑 4. Принцип “become”

`become` — механизм повышения привилегий (аналог `sudo`).

```yaml
- hosts: all
  become: yes
  become_method: sudo
  become_user: root
  tasks:
    - name: Создать пользователя
      user:
        name: deploy
        state: present
```

**Как это работает:**

* Ansible подключается под `ansible_user` (например, igor).
* На сервере выполняет команду `sudo -H -S -n /bin/sh ...`.
* Передаёт пароль через stdin (если требуется).

> ⚙️ `become_user` можно менять для выполнения разных частей playbook’а от имени других пользователей.

---

## 🧩 5. Check mode и diff mode

Перед каждым деплоем нужно убедиться, **что ничего не сломается**.

### ✅ Check mode (“dry-run”)

```bash
ansible-playbook -i inventory site.yml --check
```

Ansible **не применяет изменения**, а только показывает, **что будет сделано**.

### 🔍 Diff mode

```bash
ansible-playbook -i inventory site.yml --diff
```

Показывает **разницу между текущим и новым состоянием** (например, изменённый конфиг nginx).

---

## 🧠 6. Переменные и их приоритет (Precedence)

Ansible имеет **14 уровней приоритета переменных**.
Вот упрощённая таблица (от слабого к сильному):

| Уровень | Где задаётся                     | Приоритет        |
| ------- | -------------------------------- | ---------------- |
| 1       | `defaults/main.yml` в роли       | 🔽 самый слабый  |
| 2       | inventory group_vars / host_vars |                  |
| 3       | vars внутри play                 |                  |
| 4       | extra vars (`-e key=value`)      | 🔼 самый сильный |

Пример:

```yaml
---
- hosts: web
  vars:
    pkg_name: nginx
  tasks:
    - debug:
        msg: "Устанавливаем {{ pkg_name }}"
```

Если запустить:

```bash
ansible-playbook site.yml -e "pkg_name=apache2"
```

→ В итоге будет `apache2`, потому что `-e` имеет высший приоритет.

---

## 🧠 7. Facts — “автоматические переменные системы”

Ansible собирает системную информацию при старте playbook’а.
Эти данные доступны через `ansible_facts`.

Пример:

```yaml
- hosts: all
  tasks:
    - name: Показать информацию о хосте
      debug:
        var: ansible_facts['distribution']
```

Пример вывода:

```
ok: [web01] => {
    "ansible_facts['distribution']": "Ubuntu"
}
```

> Чтобы посмотреть все facts:

```bash
ansible all -m setup
```

---

## 🧰 8. Модули — кирпичики Ansible

Ansible использует модули для выполнения конкретных задач.

| Категория           | Примеры                             |
| ------------------- | ----------------------------------- |
| Управление пакетами | `apt`, `yum`, `dnf`, `package`      |
| Работа с файлами    | `copy`, `template`, `file`, `fetch` |
| Сервисы             | `service`, `systemd`                |
| Пользователи        | `user`, `group`                     |
| Команды             | `command`, `shell`, `raw`           |

### Пример:

```yaml
- name: Создать директорию
  file:
    path: /opt/logs
    state: directory
    owner: root
    group: root
    mode: '0755'
```

---

## 💻 9. Создание собственного модуля на Python

Ansible позволяет писать свои модули, если стандартных не хватает.

`library/write_file.py`

```python
#!/usr/bin/python3
from ansible.module_utils.basic import AnsibleModule

def main():
    module = AnsibleModule(
        argument_spec={'path': {'required': True}, 'content': {'required': True}},
        supports_check_mode=True
    )

    path = module.params['path']
    content = module.params['content']

    with open(path, 'w') as f:
        f.write(content)

    module.exit_json(changed=True, msg=f"File {path} created")

if __name__ == '__main__':
    main()
```

В playbook’е:

```yaml
- hosts: all
  tasks:
    - name: Создать файл через кастомный модуль
      write_file:
        path: /tmp/test.txt
        content: "Hello from Ansible"
```

> ✅ Модули возвращают JSON → Ansible парсит его и решает, считать ли задачу “changed”.

---

## ⚙️ 10. Режимы выполнения: serial, forks, strategy

### 🔹 `serial`

Ограничивает количество хостов, обрабатываемых одновременно:

```yaml
- hosts: web
  serial: 2
  tasks:
    - name: Обновление по 2 хоста за раз
      apt:
        name: nginx
        state: latest
```

### 🔹 `forks`

Параллельные потоки (устанавливается в `ansible.cfg`).

### 🔹 `strategy`

Меняет поведение выполнения:

```yaml
strategy: free
```

→ все хосты выполняют задачи независимо, без ожидания друг друга.

---

## 🔧 11. Практические задания

### Задание 1. Проверь конфигурацию Ansible

1. Создай `ansible.cfg` с параметрами `forks=10`, `log_path=./ansible.log`.
2. Проверь активную конфигурацию:

   ```bash
   ansible-config dump | grep forks
   ```

---

### Задание 2. Используй facts

1. Создай playbook, который выводит:

   * hostname,
   * IP-адрес,
   * ОС.
2. Подсказка:

   ```yaml
   - debug:
       msg: "{{ ansible_facts['hostname'] }} - {{ ansible_facts['default_ipv4']['address'] }}"
   ```

---

### Задание 3. Кастомный модуль

1. Напиши свой модуль `write_file.py` (как выше).
2. Используй его для создания файла `/tmp/hello.txt` с контентом `"Test OK"`.
3. Убедись, что он помечается как “changed”.

---

## 🧩 Тест для самопроверки

1. Что делает `become` в Ansible?
2. Как включить dry-run без внесения изменений?
3. Где Ansible ищет конфигурационный файл?
4. Что такое facts и как их вывести?
5. Какой приоритет выше — `vars` или `-e`?
6. Что делает параметр `strategy: free`?

---

## 💡 Best Practices

✅ Всегда используй `check-mode` перед продакшеном.
✅ Логируй вывод в файл (`log_path`) — пригодится при расследовании.
✅ Старайся не использовать `shell`, если есть готовый модуль.
✅ Не пиши пароли в `vars` — используй Vault (будет в следующем модуле).
✅ Изучай facts — они часто решают половину проблем.

---

## 🏁 После этого модуля ты умеешь:

* Понимать архитектуру Ansible (controller → managed node)
* Работать с `ansible.cfg` и управлять потоками
* Использовать check/diff mode
* Работать с facts и приоритетом переменных
* Создавать собственные Python-модули

---

# 🧱 **МОДУЛЬ 3. РОЛИ, ШАБЛОНЫ И СТРУКТУРА ПРОЕКТА**

---

## 🎯 Цель

Понять, как проектировать большие Ansible-сценарии правильно:
структура директорий, шаблоны, параметры, переиспользуемые роли, условные выражения и циклы.

---

## 🧩 1. Зачем нужны роли

Когда инфраструктура растёт, один `site.yml` становится чудовищем на сотни строк.
Роли позволяют **логически разложить задачи по “модулям”**, где каждая роль отвечает за один сервис (nginx, postgres, backup, monitoring и т.д.).

```
playbooks/
└── roles/
    ├── nginx/
    │   ├── tasks/
    │   ├── templates/
    │   ├── vars/
    │   ├── defaults/
    │   └── handlers/
    └── postgresql/
```

Каждая роль — **самодостаточный блок**: можно использовать её в других проектах, делиться через Galaxy и версионировать отдельно.

---

## 🧱 2. Структура роли

```bash
roles/
└── nginx/
    ├── tasks/
    │   └── main.yml
    ├── templates/
    │   └── nginx.conf.j2
    ├── handlers/
    │   └── main.yml
    ├── vars/
    │   └── main.yml
    ├── defaults/
    │   └── main.yml
    ├── files/
    │   └── index.html
    └── meta/
        └── main.yml
```

**Назначение каталогов:**

| Каталог      | Что хранится                                      |
| ------------ | ------------------------------------------------- |
| `tasks/`     | основной список действий                          |
| `handlers/`  | обработчики изменений                             |
| `templates/` | Jinja2-шаблоны                                    |
| `files/`     | готовые файлы (копируются как есть)               |
| `vars/`      | “жёсткие” переменные роли                         |
| `defaults/`  | переменные по умолчанию (их можно переопределить) |
| `meta/`      | зависимости от других ролей                       |

---

## ⚙️ 3. Создание роли вручную

```bash
ansible-galaxy init roles/nginx
```

Ansible создаст каркас, в который можно добавить логику.

---

## 🧩 4. Пример роли nginx

### `roles/nginx/defaults/main.yml`

```yaml
nginx_port: 80
nginx_user: www-data
```

### `roles/nginx/tasks/main.yml`

```yaml
---
- name: Установить nginx
  apt:
    name: nginx
    state: present
  notify: restart nginx

- name: Развернуть конфигурацию
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    group: root
    mode: '0644'

- name: Разместить главную страницу
  copy:
    src: index.html
    dest: /var/www/html/index.html
    owner: "{{ nginx_user }}"
    mode: '0644'
```

### `roles/nginx/handlers/main.yml`

```yaml
---
- name: restart nginx
  service:
    name: nginx
    state: restarted
```

### `roles/nginx/templates/nginx.conf.j2`

```jinja2
user {{ nginx_user }};
worker_processes auto;
pid /run/nginx.pid;

events {
  worker_connections 1024;
}

http {
  server {
    listen {{ nginx_port }};
    location / {
      root /var/www/html;
      index index.html;
    }
  }
}
```

---

## 🧩 5. Использование роли в playbook’е

`site.yml`

```yaml
---
- hosts: web
  become: yes
  roles:
    - nginx
```

Запуск:

```bash
ansible-playbook -i inventory.yml site.yml
```

Ansible сам найдёт `roles/nginx/tasks/main.yml` и выполнит всё по цепочке.

---

## 🧠 6. Jinja2-шаблоны

**Jinja2** — это язык шаблонов, встроенный в Ansible.
Он позволяет вставлять переменные, вычисления, условия и циклы прямо в текстовые файлы.

Пример:

```jinja2
server {
  listen {{ nginx_port }};
  {% if enable_ssl %}
  listen 443 ssl;
  ssl_certificate {{ ssl_cert }};
  {% endif %}
}
```

Можно использовать фильтры:

```jinja2
# upper, lower, default, join, replace, to_yaml, from_json
{{ user_name | upper }}
{{ packages | join(', ') }}
```

---

## ⚙️ 7. Условные выражения и циклы

### Условие

```yaml
- name: Устанавливаем httpd на CentOS
  yum:
    name: httpd
    state: present
  when: ansible_facts['os_family'] == 'RedHat'
```

### Цикл

```yaml
- name: Создать пользователей
  user:
    name: "{{ item }}"
    state: present
  loop:
    - alice
    - bob
    - charlie
```

---

## 🧠 8. Переменные в роли

| Уровень                | Где задаются | Переопределяются?    |
| ---------------------- | ------------ | -------------------- |
| defaults               | внутри роли  | ✅ да                 |
| vars                   | внутри роли  | 🚫 нет               |
| host_vars / group_vars | в inventory  | ✅                    |
| extra vars (-e)        | из CLI       | ✅ (всегда выше всех) |

→ **defaults** — для гибкости, **vars** — для констант.

---

## 🔄 9. Зависимости между ролями

В `roles/nginx/meta/main.yml` можно указать зависимости:

```yaml
dependencies:
  - role: common
  - role: firewall
```

Тогда при вызове роли `nginx` автоматически применятся `common` и `firewall`.

---

## 🧩 10. Организация проекта (best structure)

```bash
project/
├── ansible.cfg
├── inventory.yml
├── site.yml
├── group_vars/
│   ├── all.yml
│   ├── web.yml
│   └── db.yml
├── host_vars/
│   ├── web01.yml
│   └── db01.yml
└── roles/
    ├── nginx/
    └── postgresql/
```

### Пример `group_vars/web.yml`

```yaml
nginx_port: 8080
enable_ssl: true
ssl_cert: /etc/ssl/certs/example.crt
```

---

## 🧩 11. Логика с `include_tasks` и `import_tasks`

| Команда         | Когда выполняется   | Особенности                |
| --------------- | ------------------- | -------------------------- |
| `import_tasks`  | на этапе парсинга   | статический импорт         |
| `include_tasks` | во время выполнения | можно использовать условия |

Пример:

```yaml
- name: Основные задачи
  import_tasks: install.yml

- name: Дополнительные при условии
  include_tasks: optional.yml
  when: enable_ssl
```

---

## 🧩 12. Лучшие практики ролей

✅ Имя роли = имя сервиса (`nginx`, `postgresql`, `monitoring`).
✅ Все пути и параметры — переменные, никаких “жёстких” значений.
✅ Используй handlers для рестартов, не делай `service: restarted` напрямую.
✅ Пиши шаблоны Jinja2 — не копируй конфиги.
✅ Один `main.yml` в tasks, не дроби без нужды.
✅ Все переменные роли объявляй в defaults с комментариями.

---

## 🔧 Практические задания

### 🧩 Задание 1. Создай роль nginx

1. Сгенерируй роль `ansible-galaxy init roles/nginx`.
2. Добавь в неё установку пакета и шаблон конфига.
3. Добавь handler “restart nginx”.
4. Проверь на локальной ВМ (или через `docker exec`).

---

### 🧩 Задание 2. Используй переменные и условия

1. Добавь переменную `enable_ssl`.
2. В шаблоне `nginx.conf.j2` добавь блок SSL, который включается только если `enable_ssl: true`.
3. Проверь поведение для двух серверов с разными параметрами.

---

### 🧩 Задание 3. Общие роли

1. Создай роль `common`, которая:

   * обновляет пакеты,
   * настраивает timezone,
   * создаёт пользователя `deployer`.
2. Добавь зависимость `common` в `meta/main.yml` роли `nginx`.
3. Проверь, что при деплое nginx роль common выполняется автоматически.

---

## 📊 Тест для самопроверки

1. Где задаются переменные, которые можно переопределить?
2. Чем `vars` отличается от `defaults`?
3. Для чего нужен шаблон Jinja2?
4. Что делает `ansible-galaxy init`?
5. Чем отличаются `import_tasks` и `include_tasks`?
6. Что происходит при изменении файла, к которому привязан handler?

---

## 🧠 Best Practices

✅ Делай роли **атомарными** — одна роль = один сервис.
✅ Размещай их в `/roles`, чтобы Ansible автоматически находил.
✅ Используй `defaults/main.yml` для параметров по умолчанию.
✅ Подписывай шаблоны комментариями и переменными.
✅ Проверяй роль через `ansible-lint` перед коммитом.
✅ Не храни пароли в ролях — выноси в Vault (будет в следующем модуле).

---

## 🏁 После этого модуля ты умеешь:

* Создавать и структурировать роли
* Использовать шаблоны Jinja2
* Применять условия, циклы и переменные
* Делать переиспользуемые роли и зависимости
* Строить “чистую” структуру проекта Ansible уровня компании

---

# 🔐 **МОДУЛЬ 4. ANSIBLE VAULT И УПРАВЛЕНИЕ СЕКРЕТАМИ**

---

## 🎯 Цель

Научиться **шифровать пароли, ключи и токены** в Ansible, работать с **Vault**, объединять его с ролями и переменными, а также правильно выстраивать структуру секретов для команды.

---

## 🧩 1. Проблема хранения секретов

Без Vault всё выглядит так:

```yaml
db_user: admin
db_password: "SuperSecret123"
```

Если такой файл попадёт в Git — всё, пароли в утечке.
Vault решает эту проблему: **он шифрует значения, но Ansible может их расшифровать во время выполнения**.

---

## 🧱 2. Основы Ansible Vault

### Создание зашифрованного файла:

```bash
ansible-vault create secrets.yml
```

Вводим пароль и попадаем в редактор (по умолчанию `vi`):

```yaml
db_user: admin
db_password: "UltraSecretPass"
```

После сохранения — файл полностью зашифрован.

### Просмотр содержимого:

```bash
ansible-vault view secrets.yml
```

### Редактирование:

```bash
ansible-vault edit secrets.yml
```

### Шифрование существующего файла:

```bash
ansible-vault encrypt group_vars/all.yml
```

Расшифровка:

```bash
ansible-vault decrypt group_vars/all.yml
```

---

## 🧩 3. Как это выглядит

Пример зашифрованного файла:

```yaml
$ANSIBLE_VAULT;1.1;AES256
62623162386134313433363238656633313832366533616230306661666531646232643733626564
3238323963613434343338643933616632346163313330650a373364383761353462333466313335
...
```

---

## 🧩 4. Использование Vault в playbook’ах

Playbook:

```yaml
---
- hosts: db
  become: yes
  vars_files:
    - secrets.yml
  tasks:
    - name: Создать пользователя БД
      postgresql_user:
        name: "{{ db_user }}"
        password: "{{ db_password }}"
```

Запуск:

```bash
ansible-playbook -i inventory db_setup.yml --ask-vault-pass
```

→ Ansible спросит пароль для расшифровки `secrets.yml` и подставит значения.

---

## 🧩 5. Автоматизация: vault-пароль из файла

Чтобы не вводить пароль вручную, можно использовать **vault-password-file**:

`ansible.cfg`

```ini
[defaults]
vault_password_file = ~/.ansible_vault_pass.txt
```

Теперь при запуске:

```bash
ansible-playbook -i inventory site.yml
```

Ansible автоматически возьмёт пароль.

> ⚠️ Файл с паролем должен быть в `.gitignore` и иметь права `600`.

---

## 🧠 6. Inline-шифрование (одно поле)

Иногда не нужно шифровать весь файл — только часть:

```bash
ansible-vault encrypt_string "SuperSecret123" --name "db_password"
```

Результат:

```yaml
db_password: !vault |
          $ANSIBLE_VAULT;1.1;AES256
          653138316137353539353335623261653234326135653233393566623235383032
          3064353030663138363261646133356234343737346233660a6534636230663961
          3530
```

Теперь этот YAML можно вставить прямо в `group_vars/all.yml`.

---

## 🧱 7. Разделение секретов по окружениям

Правильная структура проекта:

```
inventory/
├── prod/
│   ├── hosts.yml
│   └── group_vars/
│       └── all.yml  # зашифровано vault'ом
└── stage/
    ├── hosts.yml
    └── group_vars/
        └── all.yml  # отдельный vault
```

Каждое окружение (prod, stage, dev) имеет **свои ключи**, даже если логика ролей одинакова.

---

## ⚙️ 8. Vault IDs (несколько ключей)

Можно использовать разные ключи для разных групп файлов.
Например, у девопсов и безопасников разные vault-пароли.

Шифрование с ID:

```bash
ansible-vault encrypt --vault-id dev@prompt secrets_dev.yml
ansible-vault encrypt --vault-id prod@prompt secrets_prod.yml
```

Запуск playbook’а:

```bash
ansible-playbook site.yml --vault-id dev@prompt --vault-id prod@prompt
```

Ansible сам поймёт, какой ключ использовать для каждого файла.

---

## 🔍 9. Проверка корректности vault-файлов

Проверка всех шифрованных файлов проекта:

```bash
ansible-vault view group_vars/all.yml
ansible-vault view roles/db/vars/main.yml
```

Если хочешь убедиться, что vault вообще валиден:

```bash
ansible-vault rekey secrets.yml
```

(перешифровывает файл новым паролем, проверяя целостность).

---

## 🧠 10. Интеграция Vault с Git и CI/CD

### 🔹 Git hooks

Перед коммитом проверяй, что не попал незашифрованный YAML:

```bash
grep -R 'password:' group_vars/ | grep -v '!vault'
```

### 🔹 CI/CD

Можно хранить пароль в переменной окружения CI:

```bash
export ANSIBLE_VAULT_PASSWORD_FILE=/tmp/vault_pass.txt
ansible-playbook -i inventory.yml deploy.yml
```

> 💡 В GitLab CI:
> Храни `VAULT_PASS` как Secret Variable, а в шаге `before_script` создавай файл:
>
> ```bash
> echo "$VAULT_PASS" > ~/.ansible_vault_pass.txt
> ```

---

## 🧩 11. Ansible Vault + Templates

Можно безопасно использовать зашифрованные переменные в шаблонах:

`templates/config.j2`

```jinja2
database_user = {{ db_user }}
database_password = {{ db_password }}
```

Playbook:

```yaml
- hosts: db
  vars_files:
    - secrets.yml
  tasks:
    - template:
        src: config.j2
        dest: /etc/app/config.ini
```

→ Пароль будет расшифрован **в момент рендеринга шаблона** и никогда не попадёт в логи.

---

## 🧠 12. Типичные ошибки с Vault

| Ошибка                                              | Последствие                  | Решение                                |
| --------------------------------------------------- | ---------------------------- | -------------------------------------- |
| Добавлен незашифрованный `group_vars/all.yml` в Git | Утечка                       | `ansible-vault encrypt` перед коммитом |
| Общий пароль Vault для всех окружений               | Компрометация при утечке     | Использовать `vault-id`                |
| Файл `vault_password_file` в Git                    | Полный доступ злоумышленника | Добавить в `.gitignore`                |
| Расшифровка на проде без защиты                     | Утечка в логах CI            | Использовать временные ключи           |

---

## 🔧 Практические задания

### 🧩 Задание 1. Создай vault-файл

1. Создай `group_vars/all.yml` с переменными:

   ```yaml
   db_user: admin
   db_password: SuperSecret123
   ```
2. Зашифруй:

   ```bash
   ansible-vault encrypt group_vars/all.yml
   ```
3. Проверь расшифровку через:

   ```bash
   ansible-vault view group_vars/all.yml
   ```

---

### 🧩 Задание 2. Подключи vault к playbook

1. Создай playbook `deploy_db.yml`, который читает `vars_files: secrets.yml`.
2. Внутри шаблона `db.conf.j2` выведи логин и пароль.
3. Прогони `--check`, чтобы убедиться, что всё подставилось.

---

### 🧩 Задание 3. Inline vault

1. Сгенерируй зашифрованную строку:

   ```bash
   ansible-vault encrypt_string "MyRootPass" --name "root_password"
   ```
2. Вставь результат в `host_vars/web.yml`.
3. Используй переменную `{{ root_password }}` в шаблоне `/etc/shadow.j2`.

---

### 🧩 Задание 4. Vault IDs

1. Создай два vault-файла — `secrets_dev.yml` и `secrets_prod.yml`.
2. Зашифруй их разными ключами с ID `dev` и `prod`.
3. Проверь, что оба читаются корректно при запуске playbook’а с `--vault-id`.

---

## 📊 Тест для самопроверки

1. Что делает `ansible-vault create`?
2. Как подключить зашифрованный файл к playbook’у?
3. Что делает `encrypt_string`?
4. Как хранить пароль Vault безопасно?
5. Для чего нужен `--vault-id`?
6. Можно ли использовать vault-переменные в Jinja2-шаблонах?

---

## 🧠 Best Practices

✅ Всегда шифруй `group_vars` и `host_vars` с чувствительными данными.
✅ Используй разные vault-ключи для разных окружений.
✅ Никогда не коммить `vault_password_file`.
✅ Для CI/CD — пароль из переменной окружения.
✅ Проверяй содержимое `git diff` перед коммитом.
✅ Раз в квартал меняй ключи и делай `ansible-vault rekey`.

---

## 🏁 После этого модуля ты умеешь:

* Создавать и использовать Vault
* Шифровать файлы и отдельные строки
* Работать с `vault-id` и многоокружной архитектурой
* Интегрировать Vault в CI/CD
* Безопасно хранить пароли, ключи и токены в Ansible

---

# 🌐 **МОДУЛЬ 5. INVENTORY И ДИНАМИЧЕСКОЕ УПРАВЛЕНИЕ ОКРУЖЕНИЯМИ**

---

## 🎯 Цель

Научиться создавать статические и динамические **inventory**,
использовать переменные хостов и групп, объединять окружения,
а также автоматически генерировать списки машин из облаков, Docker и Terraform.

---

## 🧩 1. Что такое inventory

Inventory — это “карта мира” Ansible.
Здесь указано, **куда подключаться, под кем, какими ключами, и с какими параметрами**.

Без inventory Ansible не знает, где твои сервера, а с ним — может управлять хоть тысячей хостов одной командой.

---

## ⚙️ 2. Форматы inventory

Ansible поддерживает **INI**, **YAML** и **Dynamic inventory (JSON)**.

---

### 🧱 Пример 1. INI (классический вариант)

`inventory.ini`

```ini
[web]
192.168.1.10
192.168.1.11

[db]
192.168.1.20 ansible_user=postgres ansible_port=2222

[all:vars]
ansible_user=igor
ansible_ssh_private_key_file=~/.ssh/id_rsa
ansible_python_interpreter=/usr/bin/python3
```

> 📘 `[group_name]` — объявляет группу серверов.
> `[all:vars]` — переменные, применяемые ко всем хостам.

---

### 🧱 Пример 2. YAML (рекомендуемый формат)

`inventory.yml`

```yaml
all:
  hosts:
    localhost:
      ansible_connection: local
  children:
    web:
      hosts:
        web01:
          ansible_host: 192.168.1.10
        web02:
          ansible_host: 192.168.1.11
    db:
      hosts:
        db01:
          ansible_host: 192.168.1.20
  vars:
    ansible_user: igor
    ansible_ssh_private_key_file: ~/.ssh/id_rsa
```

> YAML читается проще, масштабируется лучше и поддерживает вложенные структуры.

---

## 🧠 3. Проверка inventory

Проверяем, что всё работает:

```bash
ansible all -i inventory.yml -m ping
```

Посмотреть содержимое:

```bash
ansible-inventory -i inventory.yml --list
```

---

## ⚙️ 4. Группы и иерархия

Inventory поддерживает **вложенные группы** — удобно для окружений (stage, prod).

`inventory.yml`

```yaml
all:
  children:
    stage:
      children:
        web:
          hosts:
            web01:
        db:
          hosts:
            db01:
    prod:
      children:
        web:
          hosts:
            web10:
        db:
          hosts:
            db10:
```

Запуск только на stage:

```bash
ansible-playbook -i inventory.yml site.yml -l stage
```

> `-l` (limit) ограничивает выполнение до указанной группы или хоста.

---

## 🧩 5. group_vars и host_vars

Это механизм подстановки переменных **по хостам и группам**.

```
group_vars/
├── all.yml
├── web.yml
└── db.yml
host_vars/
├── web01.yml
└── db01.yml
```

### Пример `group_vars/web.yml`

```yaml
nginx_port: 8080
server_role: frontend
```

### Пример `host_vars/db01.yml`

```yaml
db_name: main
db_port: 5432
```

Теперь playbook автоматически подставит эти переменные, без явного `vars:`.

---

## 🧱 6. Динамическое inventory (Dynamic Inventory)

Когда инфраструктура живёт в облаке, Docker или Kubernetes — IP-адреса постоянно меняются.
Для этого есть **динамические inventory** — скрипты или плагины, которые возвращают список хостов в формате JSON.

---

### 🔹 Пример: Python dynamic inventory

`scripts/docker_inventory.py`

```python
#!/usr/bin/env python3
import json
import subprocess

# Получаем список контейнеров и IP
output = subprocess.check_output(
    ["docker", "ps", "--format", "{{.Names}} {{.ID}}"], text=True
).strip().split("\n")

hosts = {}
for line in output:
    name, cid = line.split()
    ip = subprocess.check_output(
        ["docker", "inspect", "-f", "{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}", cid],
        text=True
    ).strip()
    hosts[name] = {"ansible_host": ip, "ansible_connection": "ssh"}

print(json.dumps({"all": {"hosts": list(hosts.keys()), "_meta": {"hostvars": hosts}}}))
```

Запуск:

```bash
ansible all -i scripts/docker_inventory.py -m ping
```

> 🔧 Ansible просто вызывает скрипт и получает JSON с хостами.

---

## ☁️ 7. Dynamic inventory через плагины

Ansible уже включает готовые плагины для AWS, GCP, Azure, OpenStack и Docker.

Пример AWS:

```yaml
plugin: amazon.aws.aws_ec2
regions:
  - eu-central-1
filters:
  tag:Environment: "prod"
keyed_groups:
  - key: tags.Name
```

Запуск:

```bash
ansible-inventory -i aws_ec2.yml --graph
```

→ Ansible автоматически подтянет список EC2-инстансов.

---

## 🧠 8. Генерация inventory из Terraform

Terraform может выдавать JSON, который Ansible легко читает.

`terraform output -json > inventory.json`

Или прямо в Ansible:

```bash
ansible -i "$(terraform output -raw inventory_file)" all -m ping
```

> Отличная связка: Terraform создаёт — Ansible настраивает.

---

## 🧩 9. Динамические группы внутри playbook’а

Можно добавлять хосты “на лету”:

```yaml
- name: Добавить динамический хост
  add_host:
    name: newserver
    ansible_host: 192.168.50.10
    groups: dynamic
```

Позже в том же playbook:

```yaml
- hosts: dynamic
  tasks:
    - debug:
        msg: "Этот хост добавлен во время выполнения"
```

---

## ⚙️ 10. Использование фильтров и `hostvars`

Ansible позволяет обращаться к переменным других хостов:

```yaml
- name: Показать IP базы данных
  debug:
    msg: "{{ hostvars['db01']['ansible_host'] }}"
```

Это полезно для динамической конфигурации, например, чтобы web-сервер автоматически подставил IP базы данных.

---

## 🔍 11. Проверка доступности хостов

```bash
ansible web -m ping
ansible db -m shell -a "df -h"
ansible -i inventory.yml all -m setup | grep memory
```

---

## 🧱 12. Host patterns

Ansible поддерживает мощные выражения выбора хостов:

| Пример      | Описание               |
| ----------- | ---------------------- |
| `web`       | только web-группа      |
| `web:db`    | web **и** db           |
| `web:&prod` | пересечение web и prod |
| `web:!old`  | все web, кроме old     |
| `*`         | все хосты              |

---

## 🧩 13. Dynamic inventory cache

Чтобы не опрашивать API при каждом запуске, можно включить кэширование.

`ansible.cfg`

```ini
[inventory]
enable_plugins = yaml, aws_ec2
cache = True
cache_plugin = jsonfile
cache_timeout = 3600
```

→ Ansible будет хранить список хостов в `.ansible/cache`.

---

## 🔧 Практические задания

### 🧩 Задание 1. YAML inventory

1. Создай `inventory.yml` с группами web, db.
2. Проверь `ansible-inventory --list`.
3. Добавь в `group_vars` параметры для каждой группы.

---

### 🧩 Задание 2. Dynamic inventory

1. Напиши Python-скрипт, возвращающий JSON с двумя хостами.
2. Проверь, что `ansible -i script.py all -m ping` работает.

---

### 🧩 Задание 3. Terraform + Ansible

1. Создай `terraform output` с IP-адресами.
2. Преобразуй JSON в инвентори.
3. Прогони playbook с использованием Terraform-инвентори.

---

### 🧩 Задание 4. Группы и фильтры

1. Добавь вложенные группы stage и prod.
2. Проверь фильтры `-l stage`, `-l prod:web`.

---

## 📊 Тест для самопроверки

1. Что делает `ansible-inventory --list`?
2. Где Ansible хранит переменные по группам?
3. В чём разница между INI и YAML inventory?
4. Как получить хосты из AWS?
5. Что делает модуль `add_host`?
6. Как ограничить выполнение до одной группы?

---

## 🧠 Best Practices

✅ Храни inventory в YAML — легче читать и масштабировать.
✅ Используй `group_vars` и `host_vars`, а не `vars` внутри playbook.
✅ Для облаков и контейнеров — динамические inventory-плагины.
✅ Не хардкодь IP — всегда теги, DNS или Terraform output.
✅ Включай кэширование dynamic inventory.
✅ Придерживайся иерархии окружений (dev, stage, prod).

---

## 🏁 После этого модуля ты умеешь:

* Строить статические и динамические inventory
* Работать с `group_vars` и `host_vars`
* Подключать AWS, Docker, Terraform
* Создавать динамические группы прямо в playbook’ах
* Применять кэш и фильтры для масштабных окружений

---

# ⚙️ **МОДУЛЬ 6. TESTING, MOLECULE И CI/CD ДЛЯ ANSIBLE**

---

## 🎯 Цель

Освоить подход **“Tested Infrastructure as Code”**:
проверка ролей локально и в CI, автоматический линтинг и запуск тестов при каждом коммите.
Ты научишься использовать **Molecule**, **Ansible-lint**, **Yamllint**, **GitHub Actions / GitLab CI**.

---

## 🧩 1. Почему нужно тестировать инфраструктурный код

Когда playbook изменяется, ты можешь сломать прод, даже не заметив.
Без тестов:

* playbook может упасть на разных дистрибутивах;
* handler может не сработать;
* роли перестанут быть идемпотентными.

Тестирование даёт уверенность: **каждое изменение проверено до деплоя.**

---

## 🧱 2. Molecule — инструмент тестирования ролей

**Molecule** позволяет запускать роль в контейнере (или VM), проверять, что она:

* выполняется без ошибок,
* идемпотентна (второй запуск ничего не меняет),
* оставляет систему в ожидаемом состоянии.

---

## ⚙️ 3. Установка Molecule

### На Ubuntu/Debian:

```bash
sudo apt install python3-pip docker.io -y
pip install "molecule[docker]" ansible-lint yamllint
```

Проверим:

```bash
molecule --version
```

---

## 🧩 4. Инициализация роли с Molecule

Создаём роль:

```bash
ansible-galaxy init roles/nginx
cd roles/nginx
molecule init scenario default -d docker
```

Molecule создаст структуру:

```
roles/nginx/
├── molecule/
│   └── default/
│       ├── converge.yml   # playbook для теста роли
│       ├── molecule.yml   # конфиг окружения
│       ├── verify.yml     # проверки
│       └── prepare.yml    # pre-tasks
```

---

## 🧠 5. molecule.yml — описание окружения

`molecule/default/molecule.yml`

```yaml
driver:
  name: docker

platforms:
  - name: instance
    image: geerlingguy/docker-ubuntu2204-ansible:latest
    privileged: true

provisioner:
  name: ansible
  playbooks:
    converge: converge.yml

verifier:
  name: ansible
```

> 🔹 Используется docker-образ с предустановленным Python.
> 🔹 `converge.yml` — playbook, который вызывает тестируемую роль.

---

## 🧩 6. Пример converge.yml

```yaml
---
- name: Проверка роли nginx
  hosts: all
  become: yes
  roles:
    - role: nginx
```

---

## ⚙️ 7. Запуск теста

```bash
molecule test
```

Molecule выполнит шаги:

1. `create` — создаёт контейнер.
2. `converge` — применяет роль.
3. `idempotence` — проверяет, что второй запуск ничего не меняет.
4. `verify` — выполняет проверки.
5. `destroy` — удаляет окружение.

---

## 🔍 8. Проверка идемпотентности

Molecule автоматически анализирует второй запуск.
Если хотя бы одна task помечена как “changed”, тест провален.

> 💡 Это гарантирует, что роль можно безопасно применять много раз — главный принцип DevOps.

---

## 🧠 9. verify.yml — проверки результатов

Можно добавить post-checks:

```yaml
---
- name: Проверить, что nginx работает
  hosts: all
  tasks:
    - name: Проверка HTTP
      uri:
        url: http://localhost
        status_code: 200
```

> Molecule может использовать **Testinfra (pytest)**, если нужны проверки на Python.

---

## ⚙️ 10. Линтинг: ansible-lint и yamllint

### 🔹 ansible-lint

Проверяет роли на ошибки, нарушение best practices и устаревшие конструкции.

```bash
ansible-lint roles/nginx
```

Типичные ошибки:

* “tasks: [WARNING] Missing name”
* “Use FQCN (fully qualified collection name)”
* “No handler for changed file”

### 🔹 yamllint

Проверяет синтаксис YAML, отступы и пробелы:

```bash
yamllint roles/nginx/tasks/main.yml
```

> В CI лучше запускать их автоматически.

---

## 🧩 11. Интеграция Molecule с GitHub Actions

`.github/workflows/molecule.yml`

```yaml
name: Test Ansible Roles

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Установить зависимости
        run: |
          pip install "molecule[docker]" ansible-lint yamllint

      - name: Проверка синтаксиса
        run: ansible-lint roles/

      - name: Запуск molecule тестов
        run: |
          cd roles/nginx
          molecule test
```

> После каждого коммита роль проверяется автоматически.
> Ошибся в YAML — CI не даст вмержить код.

---

## 🧠 12. Интеграция с GitLab CI

`.gitlab-ci.yml`

```yaml
stages:
  - lint
  - test

lint:
  stage: lint
  image: python:3.12
  script:
    - pip install ansible-lint yamllint
    - ansible-lint roles/

test:
  stage: test
  image: docker:latest
  services:
    - docker:dind
  script:
    - pip install "molecule[docker]"
    - cd roles/nginx && molecule test
```

---

## 🧩 13. Пример комплексной проверки

Добавим оба линтера и тест:

```bash
ansible-lint .
yamllint .
molecule test
```

---

## 🧱 14. Проверка фактов и окружения (pre-tasks)

`prepare.yml`

```yaml
---
- name: Установить зависимости
  hosts: all
  tasks:
    - name: Установить Python
      raw: apt update && apt install -y python3
```

→ Molecule выполнит это перед применением роли.

---

## 🧠 15. Как Molecule облегчает жизнь

| Проблема                                    | Решение Molecule                 |
| ------------------------------------------- | -------------------------------- |
| “Роль не работает на CentOS”                | запускаем роль на разных образах |
| “Я случайно удалил nginx.conf на проде”     | тестируем конфиг локально        |
| “Забыл handler”                             | lint и verify это поймают        |
| “Непредсказуемый результат второго запуска” | idempotence test                 |

---

## 🔧 Практические задания

### 🧩 Задание 1. Molecule init

1. Сгенерируй роль `roles/nginx`.
2. Добавь `molecule init scenario default -d docker`.
3. Прогони `molecule test`.
4. Убедись, что все шаги зелёные.

---

### 🧩 Задание 2. Ansible-lint

1. Запусти `ansible-lint` на своей роли.
2. Исправь предупреждения:

   * отсутствующие `name:`
   * хардкод `become_user=root`
   * неиспользуемые переменные.

---

### 🧩 Задание 3. GitHub Actions

1. Создай `.github/workflows/molecule.yml`.
2. Добавь линтеры и Molecule тест.
3. Сделай коммит и проверь выполнение pipeline.

---

### 🧩 Задание 4. Проверка идемпотентности

1. Измени task роли так, чтобы она выполнялась дважды.
2. Проверь, что Molecule “ругается” — и исправь.
3. Повтори тест, убедись, что второй запуск даёт “0 changed”.

---

## 📊 Тест для самопроверки

1. Что делает Molecule?
2. Зачем нужен ansible-lint?
3. Что проверяет testinfra / verify.yml?
4. Как проверить идемпотентность роли?
5. Что делает `molecule test` по шагам?
6. Как добавить автоматический тест в GitHub Actions?

---

## 🧠 Best Practices

✅ Всегда добавляй Molecule в роли, даже простые.
✅ Настрой линтинг до CI — экономь время review.
✅ Используй образы `geerlingguy/*` для стабильных тестов.
✅ Проверяй роли на нескольких дистрибутивах.
✅ Храни тестовые конфиги отдельно от production-шаблонов.
✅ Автоматизируй проверку `idempotence`.

---

## 🏁 После этого модуля ты умеешь:

* Настраивать Molecule и проверять роли
* Использовать линтеры (ansible-lint, yamllint)
* Встраивать тесты в CI/CD
* Понимать и обеспечивать идемпотентность ролей
* Гарантировать, что playbook безопасен и воспроизводим

---

# ☁️ **МОДУЛЬ 7. ИНТЕГРАЦИЯ С TERRAFORM И KUBERNETES**

---

## 🎯 Цель

Понять, как использовать Ansible в составе инфраструктурного пайплайна:

* Terraform создаёт ресурсы,
* Ansible настраивает их,
* Kubernetes деплоит контейнеры,
* всё это управляется из единого сценария.

---

## 🧩 1. Зачем связывать Terraform и Ansible

Terraform и Ansible — это не конкуренты, а **два уровня управления инфраструктурой**.

| Инструмент    | Задача                                                                 |
| ------------- | ---------------------------------------------------------------------- |
| **Terraform** | Создаёт ресурсы (VM, сети, балансировщики, S3, EKS)                    |
| **Ansible**   | Настраивает уже созданные ресурсы (пакеты, сервисы, деплой приложений) |

→ Terraform строит “физику”, Ansible задаёт “поведение”.

---

## 🧱 2. Поток работы (workflow)

```
[Terraform] —> создает ВМ и выдает IP
     ↓
[Ansible] —> получает output и конфигурирует ВМ
     ↓
[Kubernetes] —> управляет контейнерами внутри этих ВМ
```

---

## ⚙️ 3. Интеграция с Terraform

Terraform может передать IP-адреса и имена машин в виде JSON.
Ansible может использовать этот output как dynamic inventory.

---

### Пример Terraform-конфига

`main.tf`

```hcl
provider "aws" {
  region = "eu-central-1"
}

resource "aws_instance" "web" {
  count         = 2
  ami           = "ami-0a1b2c3d4e5f6g7h8"
  instance_type = "t3.micro"

  tags = {
    Name = "web-${count.index}"
    Environment = "stage"
  }
}

output "web_ips" {
  value = aws_instance.web[*].public_ip
}
```

---

### Получаем output:

```bash
terraform apply -auto-approve
terraform output -json web_ips > inventory.json
```

Пример результата:

```json
{
  "value": ["18.157.22.11", "18.158.44.63"]
}
```

---

## 🧩 4. Использование Terraform output как inventory

`inventory_terraform.py`

```python
#!/usr/bin/env python3
import json

with open('inventory.json') as f:
    data = json.load(f)

hosts = data['value']
inventory = {
    "all": {
        "hosts": {ip: {"ansible_user": "ubuntu"} for ip in hosts}
    }
}
print(json.dumps(inventory))
```

Теперь можно использовать:

```bash
ansible -i inventory_terraform.py all -m ping
```

---

## 🧱 5. Обратная интеграция (Ansible → Terraform)

Иногда Ansible должен вызывать Terraform для создания ресурсов.

```yaml
- name: Применить Terraform конфигурацию
  hosts: localhost
  tasks:
    - name: Инициализация Terraform
      command: terraform init chdir=infra/

    - name: Применить изменения
      command: terraform apply -auto-approve chdir=infra/
```

> ⚙️ Так можно запускать полный цикл деплоя через один playbook.

---

## ☸️ 6. Ansible и Kubernetes

Ansible умеет работать с Kubernetes напрямую — без `kubectl`.

Для этого используется модуль **k8s**.

---

### Установка коллекции:

```bash
ansible-galaxy collection install community.kubernetes
pip install openshift
```

---

## 🧠 7. Пример деплоя в Kubernetes

`deploy_k8s.yml`

```yaml
---
- name: Деплой приложения в Kubernetes
  hosts: localhost
  collections:
    - community.kubernetes
  tasks:
    - name: Создать namespace
      k8s:
        state: present
        definition:
          apiVersion: v1
          kind: Namespace
          metadata:
            name: demo

    - name: Применить Deployment
      k8s:
        state: present
        definition:
          apiVersion: apps/v1
          kind: Deployment
          metadata:
            name: nginx-demo
            namespace: demo
          spec:
            replicas: 2
            selector:
              matchLabels:
                app: nginx
            template:
              metadata:
                labels:
                  app: nginx
              spec:
                containers:
                  - name: nginx
                    image: nginx:1.25
                    ports:
                      - containerPort: 80

    - name: Применить Service
      k8s:
        state: present
        definition:
          apiVersion: v1
          kind: Service
          metadata:
            name: nginx-service
            namespace: demo
          spec:
            type: ClusterIP
            selector:
              app: nginx
            ports:
              - port: 80
                targetPort: 80
```

> 💡 Ansible применяет YAML прямо через API Kubernetes, без `kubectl apply`.

---

## ⚙️ 8. Работа с Helm

Модуль `community.kubernetes.helm` позволяет ставить чарты.

```yaml
- name: Установить Prometheus через Helm
  hosts: localhost
  collections:
    - community.kubernetes
  tasks:
    - name: Установить чарт
      helm:
        name: prometheus
        chart_ref: prometheus-community/prometheus
        release_namespace: monitoring
        create_namespace: true
```

> Можно управлять версиями чартов, включать values-файлы и rollback.

---

## 🧩 9. Dynamic inventory для Kubernetes

Ansible может автоматически подхватывать поды и ноды из кластера.

`k8s_inventory.yml`

```yaml
plugin: community.kubernetes.k8s
connections:
  - kubeconfig: ~/.kube/config
    namespaces:
      - default
      - monitoring
```

Проверяем:

```bash
ansible-inventory -i k8s_inventory.yml --graph
```

---

## 🧠 10. GitOps и CI/CD с Terraform + Ansible + K8s

Типовая архитектура DevOps-конвейера:

```
Git Push →
  Terraform Plan/Apply →
    Ansible Configure Nodes →
      Ansible k8s Deploy App →
        Monitoring & Alerting
```

Всё это можно запускать автоматически через GitHub Actions или GitLab CI.

---

### Пример пайплайна (GitLab CI)

`.gitlab-ci.yml`

```yaml
stages:
  - terraform
  - ansible
  - deploy

terraform:
  stage: terraform
  script:
    - cd infra && terraform init && terraform apply -auto-approve
  artifacts:
    paths:
      - infra/inventory.json

ansible:
  stage: ansible
  script:
    - pip install ansible
    - ansible-playbook -i inventory_terraform.py setup.yml

deploy:
  stage: deploy
  script:
    - pip install ansible openshift
    - ansible-playbook deploy_k8s.yml
```

---

## ⚙️ 11. Реальный пример пайплайна

**use case:**

1. Terraform создаёт 3 ВМ (web, db, monitoring).
2. Ansible:

   * подключается к каждой,
   * ставит nginx, postgres, prometheus.
3. В Kubernetes:

   * деплоит фронтенд.

> Это типичная модель **“hybrid IaC pipeline”**.

---

## 🔧 Практические задания

### 🧩 Задание 1. Terraform → Ansible

1. Создай Terraform-конфиг с двумя EC2 или Docker-контейнерами.
2. Экспортируй output в JSON.
3. Используй Ansible для установки nginx на этих нодах.

---

### 🧩 Задание 2. Ansible → Terraform

1. Напиши playbook, который выполняет `terraform init` и `apply`.
2. Добавь handler для очистки (`terraform destroy` при ошибке).

---

### 🧩 Задание 3. Kubernetes Deploy

1. Установи `community.kubernetes`.
2. Создай playbook, который деплоит приложение nginx в namespace `demo`.
3. Проверь, что pod’ы в статусе `Running`.

---

### 🧩 Задание 4. Helm

1. Установи Helm-чарт Prometheus.
2. Добавь переменные: версия чарта, namespace, values-файл.
3. Проверь командой:

   ```bash
   kubectl get pods -n monitoring
   ```

---

## 📊 Тест для самопроверки

1. Чем Terraform отличается от Ansible?
2. Как использовать Terraform output как inventory?
3. Что делает модуль `k8s`?
4. Как задеплоить Helm chart через Ansible?
5. Можно ли использовать kubeconfig напрямую в Ansible?
6. Как объединить Terraform и Ansible в одном пайплайне?

---

## 🧠 Best Practices

✅ Terraform управляет инфраструктурой, Ansible — конфигурацией.
✅ Используй `terraform output -json` как dynamic inventory.
✅ Не смешивай provisioning и configuration в одном инструменте.
✅ Для Kubernetes — всегда отдельный namespace под каждый проект.
✅ Храни `.tfstate` и `.kube/config` зашифрованно.
✅ Интегрируй всё в CI/CD для полной автоматизации.

---

## 🏁 После этого модуля ты умеешь:

* Подключать Terraform и Ansible в единую цепочку
* Использовать output Terraform как dynamic inventory
* Управлять Kubernetes и Helm через Ansible
* Строить гибридные пайплайны IaC + K8s
* Делать GitOps-деплой без ручного `kubectl`

---

# 🥋 **МОДУЛЬ 8. ЧЁРНЫЙ ПОЯС ANSIBLE**

---

## 🎯 Цель

Научиться:

* масштабировать Ansible под сотни узлов,
* писать асинхронные и условные задачи,
* управлять rolling-деплоями,
* подключать callback и lookup плагины,
* оптимизировать производительность и отладку.

После этого ты сможешь проектировать **production-grade инфраструктуру**, готовую к непрерывным релизам.

---

## 🧩 1. Async и poll — асинхронное выполнение задач

По умолчанию Ansible ждёт завершения каждой задачи.
Если задача долгая (например, `apt upgrade` или деплой WAR-файла), можно выполнить её **асинхронно**.

---

### Пример:

```yaml
- name: Установить обновления в фоне
  apt:
    upgrade: dist
  async: 600   # максимум 10 минут
  poll: 0      # не ждать завершения
```

→ Ansible запускает задачу и сразу идёт дальше.
Можно позже проверить статус:

```yaml
- name: Проверить состояние
  async_status:
    jid: "{{ item.ansible_job_id }}"
  register: job_result
  until: job_result.finished
  retries: 30
  delay: 10
```

> ⚙️ Это удобно для параллельных задач — например, обновления десятков серверов.

---

## ⚙️ 2. Параллелизм и control over forks

По умолчанию Ansible запускает **5 параллельных процессов**.
В продакшне это часто узкое место.

Измени параметр в `ansible.cfg`:

```ini
[defaults]
forks = 20
```

→ Теперь 20 хостов обрабатываются одновременно.

Также можно задать параметром:

```bash
ansible-playbook site.yml -f 20
```

> ⚙️ Оптимум — 10–30 для CPU-bound задач и 50+ для сетевых.

---

## 🧠 3. Rolling updates — поэтапный деплой

Часто нельзя перезапускать все сервисы сразу (например, прод-фронт).
Решение: **serial** в playbook.

```yaml
- name: Rolling update Nginx
  hosts: web
  serial: 2
  tasks:
    - name: Обновить пакет nginx
      apt:
        name: nginx
        state: latest
    - name: Перезапустить nginx
      service:
        name: nginx
        state: restarted
```

> Ansible будет обновлять **по 2 сервера за раз**, дожидаясь успеха каждого блока.
> Можно добавить healthcheck перед переходом к следующей паре.

---

## 🧩 4. Conditional execution (условия)

Ansible поддерживает `when` и логические выражения.

```yaml
- name: Установить SELinux только на CentOS
  yum:
    name: policycoreutils
    state: present
  when: ansible_facts['os_family'] == 'RedHat'
```

Можно комбинировать условия:

```yaml
when:
  - ansible_memtotal_mb > 2048
  - "'prod' in group_names"
```

> ⚙️ Условия помогают избегать “ветвлений” по окружениям — всё в одном playbook.

---

## 🧱 5. Delegate_to и run_once

Иногда задачу нужно выполнить **только один раз**, например, на управляющем сервере.

```yaml
- name: Создать базу данных
  mysql_db:
    name: app
    state: present
  delegate_to: db01
  run_once: true
```

> Даже если у тебя 10 web-серверов, команда выполнится один раз на `db01`.

---

## ⚙️ 6. Tags и selective execution

Добавь теги к задачам, чтобы запускать только часть playbook’а.

```yaml
tasks:
  - name: Установить пакеты
    apt:
      name: nginx
      state: present
    tags: [setup, nginx]

  - name: Перезапустить nginx
    service:
      name: nginx
      state: restarted
    tags: [restart]
```

Запуск:

```bash
ansible-playbook site.yml --tags restart
```

> ⚙️ Используй теги для ускорения деплоя — не нужно перезапускать всё.

---

## 🧠 7. Lookup плагины

Позволяют получать данные из внешних источников — файлов, команд, API.

```yaml
- name: Получить токен из файла
  set_fact:
    api_token: "{{ lookup('file', '/etc/app/token.txt') }}"
```

Или из окружения:

```yaml
- name: Подставить переменную окружения
  debug:
    msg: "{{ lookup('env', 'HOME') }}"
```

> Lookup-плагины бывают для AWS Secrets Manager, Vault, Redis, Consul и т.д.

---

## 🧩 8. Callback плагины

Callback-плагины позволяют менять вывод Ansible и интегрировать его с внешними системами (Slack, Datadog, Prometheus, Grafana).

---

### Пример: Slack-уведомления

`ansible.cfg`

```ini
[defaults]
callback_plugins = /usr/lib/python3/dist-packages/ansible/plugins/callback
callbacks_enabled = timer, profile_tasks, slack
```

И добавляем `slack.yml` с токеном:

```yaml
slack_token: xoxb-123456
slack_channel: "#deployments"
```

> После каждого play Ansible отправит результат в Slack.

---

## 🧱 9. Ansible Vault — безопасное хранение секретов

Ansible Vault шифрует пароли, ключи и конфиги.

Создание зашифрованного файла:

```bash
ansible-vault create secrets.yml
```

Использование:

```yaml
vars_files:
  - secrets.yml
```

Запуск с вводом пароля:

```bash
ansible-playbook deploy.yml --ask-vault-pass
```

> 💡 Для CI/CD можно хранить пароль в ENV-переменной: `ANSIBLE_VAULT_PASSWORD_FILE=./.vault_pass`.

---

## ⚙️ 10. Performance tuning (ускорение Ansible)

| Приём                             | Эффект                         |
| --------------------------------- | ------------------------------ |
| `pipelining = True` в ansible.cfg | уменьшает SSH overhead         |
| `gather_facts: False`             | ускоряет запуск                |
| `forks = 20–50`                   | больше параллелизма            |
| `async + poll=0`                  | фоновые задачи                 |
| `serial`                          | пошаговый rollout              |
| `mitogen` (опционально)           | ускоряет выполнение в 2–3 раза |

### Пример ansible.cfg

```ini
[defaults]
forks = 25
pipelining = True
timeout = 30
strategy = free
```

> `strategy = free` позволяет хостам выполняться независимо, без ожидания других.

---

## 🧠 11. Error handling и rescue

Ansible позволяет перехватывать ошибки, как try/except в Python.

```yaml
- block:
    - name: Установить пакет
      apt:
        name: nginx
        state: present
  rescue:
    - debug:
        msg: "Ошибка установки. Пробуем альтернативный пакет."
    - apt:
        name: nginx-core
        state: present
  always:
    - debug:
        msg: "Блок завершён"
```

> ⚙️ Это особенно полезно для автолечения CI/CD пайплайнов.

---

## 🧩 12. Custom facts

Можно добавить свои факты в `/etc/ansible/facts.d/*.fact`.

Например, `/etc/ansible/facts.d/custom.fact`:

```
[local]
env=prod
role=web
```

→ Теперь доступно:

```yaml
{{ ansible_local.local.env }}
```

> 💡 Так можно хранить уникальные параметры окружения вне playbook.

---

## ⚙️ 13. Callback “profile_tasks” — анализ времени

Включи плагин:

```ini
[defaults]
callbacks_enabled = profile_tasks
```

→ После выполнения увидишь, какие таски занимают больше всего времени.

---

## 🧠 14. Ansible Config и стратегическое управление

Ansible можно “настроить на себя”:

```bash
ansible-config view
ansible-config dump | grep forks
ansible-config list
```

> Используй `ansible-config init --disabled > ansible.cfg` — чтобы создать шаблон всех параметров (700+).

---

## 🧩 15. Integration Hooks (внешние API)

Ansible может напрямую дергать API, Slack, Jira, Prometheus и т.д.

```yaml
- name: Уведомить Slack о деплое
  uri:
    url: https://hooks.slack.com/services/TOKEN
    method: POST
    body_format: json
    body:
      text: "✅ Деплой успешно завершён"
```

---

## 🔧 Практические задания

### 🧩 Задание 1. Асинхронность

Создай задачу, которая обновляет пакеты асинхронно (async/poll=0).
Проверь статус через `async_status`.

---

### 🧩 Задание 2. Rolling deploy

Добавь `serial: 2` в деплой веб-серверов и сделай healthcheck перед переходом к следующей группе.

---

### 🧩 Задание 3. Callback-плагин

Включи `timer` и `profile_tasks`, посмотри статистику выполнения.

---

### 🧩 Задание 4. Vault

Создай `secrets.yml`, зашифруй пароль от БД, подставь его в шаблон через `{{ db_pass }}`.

---

### 🧩 Задание 5. CI-интеграция

Добавь в GitHub Actions шаги:

* ansible-lint
* ansible-playbook --check
* ansible-playbook deploy.yml

---

## 📊 Тест для самопроверки

1. Что делает `async` и `poll`?
2. Как включить параллельное выполнение задач?
3. Зачем нужен `serial`?
4. Как проверить идемпотентность при параллельных задачах?
5. Что делает `delegate_to`?
6. Как зашифровать переменные в Ansible?
7. Какие плагины ускоряют выполнение?
8. Как отследить самые медленные таски?

---

## 🧠 Best Practices (уровень “Black Belt”)

✅ Всегда проектируй playbook’и с учётом идемпотентности и rollback.
✅ Используй `tags` и `serial` — никогда не перезапускай всё сразу.
✅ Ускоряй SSH-потоки `pipelining` и `forks`.
✅ Все секреты — только через Vault.
✅ Для CI — обязательно линт, dry-run и molecule.
✅ Для prod — только `serial + healthcheck`.
✅ Используй callback “profile_tasks” для оптимизации.
✅ Документируй роли и handlers в README каждой роли.

---

## 🏁 После этого модуля ты умеешь:

* Делать асинхронные и параллельные деплои
* Реализовывать rolling updates
* Использовать callback и lookup плагины
* Подключать Slack, Vault и внешние API
* Настраивать Ansible под масштабные production-среды
* Писать безопасный и оптимизированный код инфраструктуры

---

