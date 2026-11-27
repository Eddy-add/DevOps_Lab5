# Отчёт по практической работе №5: Работа с переменными, циклами и регистрацией вывода в Ansible

**Дисциплина:** DevOps  
**Тема:** Ansible - advanced (Vars, loops, lookup, register, debug)  
**Выполнил:** Кобжасаров Дамир Маратович, ИТ-1 
 

---

## 1. Цель работы

Изучить расширенные возможности системы управления конфигурациями Ansible и разработать два варианта сценариев (playbook) для автоматизированного сетевого сканирования списка целевых узлов с помощью утилиты `nmap`:
1. Освоить передачу файлов со списком целей на управляемый узел (`ansible.builtin.copy`) и запуск сканирования из файла (`nmap -iL`).
2. Изучить работу с переменными, итераторами (`item`) и циклами (`loop`) при выполнении однотипных задач в Ansible.
3. Освоить механизм локального чтения файлов и разбиения содержимого на список строк с помощью плагина `lookup('file', ...).splitlines()`.
4. Освоить перехват и сохранение результатов выполнения модулей в переменные хоста (`register`) и вывод структурированных данных (`stdout_lines`) с помощью `ansible.builtin.debug`.

---

## 2. Схема стенда и используемые инструменты

* **Control-node (Управляющий узел):** ВМ-1 на базе Ubuntu 26.10 (`damir@Damir`, статический IP-адрес `10.0.2.15`, установлен пакет `ansible`, рабочая директория проекта `~/lab-ansible-5`).
* **Managed-node (Управляемый узел):** ВМ-2 на базе Ubuntu 26.10 (статический IP-адрес `10.0.2.16`, Python `3.14`, сервисный пользователь `runner` с правом беспарольного повышения привилегий `sudo` и аутентификацией по SSH-ключу).
* **Сетевая инфраструктура:** Общая сеть NAT (`NatNetwork`, подсеть `10.0.2.0/24`) в Oracle VM VirtualBox с пробросом портов для удалённого управления через SSH-клиент **Termius**.
* **Цели сканирования (`targets.txt`):** `moodle-epos.permkrai.ru`, `www.psu.ru`, `fast.com` (проверка доступности по `80/tcp` порту).

---

## 3. Ход выполнения работы

### 3.1. Подготовка рабочей директории, инвентаря и списка целей

На управляющем узле **ВМ-1 (`10.0.2.15`)** создана рабочая директория `~/lab-ansible-5` и сформированы два базовых файла:

1. **Инвентарный файл (`inventory.ini`)** - описывает группу целевых серверов `[webservers]`, на которых устанавливается сканер `nmap` и запускается проверка:

```ini
[webservers]
10.0.2.16
```

2. **Файл со списком целей сканирования (`targets.txt`)** - содержит перечень доменных имён для проверки состояния 80-го TCP-порта:

```text
moodle-epos.permkrai.ru
www.psu.ru
fast.com
```

![Создание рабочей директории, inventory.ini и targets.txt](<Снимок экрана 2026-11-26 233938.png>)

---

### 3.2. Вариант 1: Копирование списка целей файлом и сканирование через `-iL` (`playbook_v1.yml`)

В первом сценарии (`playbook_v1.yml`) реализована передача текстового файла `targets.txt` на управляемый сервер с последующим запуском `nmap` в пакетном режиме:
1. **`Install NMAP` (`ansible.builtin.apt`):** обновляет кэш пакетов (`update_cache: true`) и устанавливает пакет `nmap` на хост `10.0.2.16`.
2. **`Copy nmap targets list` (`ansible.builtin.copy`):** копирует локальный файл `./targets.txt` в домашний каталог целевого пользователя (`~/targets.txt`) с правами `0644`.
3. **`Run nmap` (`ansible.builtin.command`):** выполняет команду `nmap -iL ~/targets.txt -p 80 -oG -` (сканирование 80-го порта всех узлов из файла в greppable-формате с выводом в `stdout`) и сохраняет результат в переменную `nmap_result` (`register: nmap_result`).
4. **`Nmap output` (`ansible.builtin.debug`):** выводит построчный результат сканирования `{{ nmap_result.stdout_lines }}`.

Содержимое `playbook_v1.yml`:

```yaml
---
- name: NMAP hosts and report
  hosts: webservers
  remote_user: runner
  become: true
  gather_facts: false
  tasks:
    - name: Install NMAP
      ansible.builtin.apt:
        name: nmap
        state: present
        update_cache: true

    - name: Copy nmap targets list
      ansible.builtin.copy:
        src: ./targets.txt
        dest: ~/targets.txt
        force: true
        mode: "0644"

    - name: Run nmap
      ansible.builtin.command: "nmap -iL ~/targets.txt -p 80 -oG -"
      register: nmap_result

    - name: Nmap output
      ansible.builtin.debug:
        msg: "{{ nmap_result.stdout_lines }}"
```

![Подготовка сценария playbook_v1.yml](<Снимок экрана 2026-11-26 234104.png>)

![Содержимое файлов inventory.ini, targets.txt и playbook_v1.yml](<Снимок экрана 2026-11-26 234108.png>)

#### Запуск и результаты выполнения `playbook_v1.yml`

Запуск сценария выполнен командой:

```bash
ansible-playbook playbook_v1.yml -i inventory.ini
```

В результате выполнения:
* Пакет `nmap` (версия `7.99`) установлен на узел `10.0.2.16` (`changed: [10.0.2.16]`).
* Файл `targets.txt` скопирован в `/root/targets.txt` (так как плейбук выполняется с `become: true`).
* Утилита `nmap` за 0.77 секунды просканировала все три ресурса (`212.33.224.16`, `46.146.231.187`, `23.61.230.75`) и подтвердила, что все 3 хоста активны (`Status: Up`), а порт `80/tcp` открыт (`80/open/tcp//http///`).
* Итоговая статистика `PLAY RECAP`: `ok=4`, `changed=3`, `unreachable=0`, `failed=0`.

![Выполнение playbook_v1.yml и вывод результатов Nmap](<Снимок экрана 2026-11-26 235442.png>)

---

### 3.3. Вариант 2: Чтение файла локально через `lookup` и сканирование в цикле `loop` (`playbook_v2.yml`)

Во втором сценарии (`playbook_v2.yml`) файл `targets.txt` не копируется на удалённый сервер - вместо этого управляющая нода считывает его построчно с помощью функции `lookup('file', './targets.txt').splitlines()` и передаёт каждый домен как параметр `{{ item }}` в цикл `loop`:
1. **`Install NMAP` (`ansible.builtin.apt`):** проверяет наличие пакета `nmap` на целевом сервере (`state: present`).
2. **`Scan` (`ansible.builtin.command` + `loop`):** запускает `nmap {{ item }} -p 80 -oG -` по очереди для каждой строки из `targets.txt` и сохраняет массив результатов всех итераций в `scan_results`.
3. **`Scan results` (`ansible.builtin.debug` + `loop`):** обходит список `scan_results.results` и выводит для каждого элемента `{{ item.stdout_lines }}`.

Содержимое `playbook_v2.yml`:

```yaml
---
- name: Scan targets with loop and report
  hosts: webservers
  remote_user: runner
  become: true
  gather_facts: false
  tasks:
    - name: Install NMAP
      ansible.builtin.apt:
        name: nmap
        state: present
        update_cache: true

    - name: Scan
      ansible.builtin.command: "nmap {{ item }} -p 80 -oG -"
      loop: "{{ lookup('file', './targets.txt').splitlines() }}"
      register: scan_results

    - name: Scan results
      ansible.builtin.debug:
        msg: "{{ item.stdout_lines }}"
      loop: "{{ scan_results.results }}"
```

![Создание сценария playbook_v2.yml](<Снимок экрана 2026-11-26 235054.png>)

#### Запуск и результаты выполнения `playbook_v2.yml`

При запуске `ansible-playbook playbook_v2.yml -i inventory.ini`:
* Задача `Install NMAP` отработала идемпотентно со статусом `ok` (пакет уже был установлен на предыдущем этапе).
* Задача `Scan` выполнила 3 отдельных запуска `nmap` для каждого элемента списка (`moodle-epos.permkrai.ru`, `www.psu.ru`, `fast.com`) и вернула статус `changed=1`.
* Задача `Scan results` вывела структурированный отчёт по каждой итерации цикла (`item='www.psu.ru'`, `item='fast.com'` и т.д.) с полными метаданными выполнения (`rc: 0`, `cmd`, `delta`, `stdout_lines`).
* Итоговая статистика `PLAY RECAP`: `ok=3`, `changed=1`, `unreachable=0`, `failed=0`.

![Вывод результатов циклического сканирования playbook_v2.yml и PLAY RECAP](<Снимок экрана 2026-11-26 235505.png>)

---

## 4. Вывод

В ходе выполнения практической работы №5 были изучены и практически закреплены механизмы работы с переменными, циклами, плагинами поиска (`lookup`) и регистрацией результатов (`register`) в Ansible:
1. Реализованы и протестированы два подхода к передаче параметров в задачи: пакетное копирование файла конфигурации на целевой хост (`ansible.builtin.copy` + `nmap -iL`) и динамическая итерация по строкам локального файла (`loop` + `lookup('file', ...).splitlines()`).
2. На практике отработан перехват вывода команд в переменные (`register`) - как для одиночной задачи (`nmap_result.stdout_lines`), так и для задачи с циклом (`scan_results.results`), с последующим форматированным выводом через `ansible.builtin.debug`.
