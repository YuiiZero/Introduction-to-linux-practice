# Отчёт по практической работе 3 "Введение в Linux"

## Титульный лист

<div align="center">

# Национальный исследовательский университет ИТМО

## Факультет прикладной информатики

### Образовательная программа

### 45.03.04 «Интеллектуальные системы в гуманитарной сфере»

<br><br>

# ПРАКТИЧЕСКАЯ РАБОТА №3

## Подсистема безопасности Linux: пользователи, права, SSH, процессы

</div>

<br><br>

**Дисциплина:** Введение в ОС Linux

**Выполнил:** студент группы К3161, Стяжкин Р. А.

**Преподаватель:** Корчагина Д. А.

**Дата:** 04.12.2026

<br><br><br>

<div align="center">

**Санкт-Петербург**  
**2026**

</div>

## Декларация использования ИИ

В процессе работы над проектом был использован ИИ в целях:

- Помощи разъяснения информации
- Помощи с примерами
- Помощи в самопроверке

## Артефакты

### Часть 1: вывод sshd -T (фрагмент с изменёнными параметрами), вывод who и ss, команды scp.

![Вывод sshd -T](./assets/sshd_output_1.png)

![Вывод who](./assets/ssh_sessions.png)

![Вывод ss](./assets/ss_out.png)

![scp in](./assets/scp_1.png)

![scp in result](./assets/scp_2.png)

![scp out](./assets/scp_3.png)

![scp out result](./assets/scp_4.png)

### Часть 2: скрипт script31, вывод id, фрагменты /etc/passwd и /etc/group.

**script31 listing:**

```bash
#!/bin/bash

if [ "$EUID" -ne 0 ]; then
    echo "Ошибка: скрипт должен быть запущен от имени root (используйте sudo)." >&2
    exit 1
fi

if [ "$#" -ne 2 ]; then
    echo "Использование: $0 <количество_пользователей> <начальный_номер>" >&2
    echo "Пример: $0 5 1" >&2
    exit 1
fi

COUNT=$1
START=$2

if ! [[ "$COUNT" =~ ^[1-9][0-9]*$ ]] || ! [[ "$START" =~ ^[0-9]+$ ]]; then
    echo "Ошибка: оба параметра должны быть целыми числами (количество >= 1)." >&2
    exit 1
fi

END=$((START + COUNT - 1))

for (( i=START; i<=END; i++ )); do
    USERNAME="u${i}"
    PASSWORD="DerParol${i}"

    if id "$USERNAME" &>/dev/null; then
        echo "Пользователь $USERNAME уже существует. Пропуск."
    else
        useradd -m -s /bin/bash "$USERNAME"

        if [ $? -eq 0 ]; then
            echo "${USERNAME}:${PASSWORD}" | chpasswd
            echo "Создан пользователь $USERNAME с паролем $PASSWORD"
        else
            echo "Ошибка при создании пользователя $USERNAME" >&2
        fi
    fi
done
```

Результат выполнения скрипта:

![Вывод и результат script31](./assets/users.png)

![id output](./assets/id_output.png)

![passwd](./assets/passwd.png)

![group](./assets/groups.png)

### Часть 3: вывод прав всех созданных каталогов и файлов (п. 6).

![ls](./assets/ls.png)

### Часть 4: изменённые параметры sshd, команды ssh и scp с ключом.

![Вывод sshd -T](./assets/sshd_output.png)

![Загрузка скрипта с явным указанием ключа](./assets/scp_pubkey.png)

![Подключение по ssh](./assets/ssh_connect.png)

### Часть 5: файл /etc/sudoers.d/u1, вывод проверок ограничений, цепочка PID–PPID, скрипт script32, результаты эксперимента с SIGHUP (с nohup и без).

`/etc/sudoers.d/u1`

![Файл /etc/sudoers.d/u1](./assets/u1_sudoers_file.png)

**Вывод проверок ограничений**

![Вывод проверок ограничений](./assets/sudo_check.png)

Как можно заметить, команда `sudo passwd -d root` успешно отработала, поэтому нужно добавить отдельную проверку в файл `/etc/sudoers.d/u1`, чтобы закрыть эту уязвимость.

![Новый файл /etc/sudoers.d/u1](./assets/new_sudoers.png)

Теперь пользователь u1 не может удалить пароль root:

![Проверка исправленного правила sudo](./assets/fix.png)

**Вывод процесса sshd пользователя sra-1**

![sra-1 ssh process](./assets/htop_sshd.png)

**Цепочка процессов от сессии bash sra-1 в ssh до systemd**

![pid ppid chain](./assets/chain.png)

**script32 listing**

```bash
#!/bin/bash

LOG_FILE="$HOME/script32.log"

while true; do
    echo "$(date '+%Y-%m-%d %H:%M:%S') | PID: $$ | PPID: $PPID" >> "$LOG_FILE"
    sleep 2
done
```

**Результаты экспериментов с SIGHUP (с nohup и без)**

С nohup: при завершении родительского процесса, PPID дочернего становится 1, т.е. его "усыновляет" systemd.

![Эксперимент с SIGHUP с nohup](./assets/nohup.png)

Без nohup:

![Эксперимент с SIGHUP без nohup](./assets/no_nohup.png)

Поведение аналогичное.

### Часть 7: script_passport_v3.sh и сгенерированный им отчёт, содержимое лога.

**script_passport_v3.sh**

```sh
#!/bin/bash

VERSION="v3"
START_DIR="$(pwd)"
BASE_DIR="$START_DIR/PASSPORT"
TMP_DIR="$BASE_DIR/tmp"
LOG_DIR="$BASE_DIR/log"
DEFAULT_REPORT="$BASE_DIR/inventory.txt"
REPORT_FILE=""
SUDO=""

die() {
    echo "Error: $1" >&2
    exit "${2:-1}"
}

cleanup() {
    if [ -d "$TMP_DIR" ]; then
        rm -rf "$TMP_DIR"
    fi
}

usage() {
    cat << EOF
Usage: $0 [-h] [report_file]

Collects system passport and security audit data into a single report (format $VERSION).

Options:
  -h            Show this help message and exit
  report_file   Path to the output report file (default: PASSPORT/inventory.txt)
EOF
    exit 0
}

check_privileges() {
    if [ "$EUID" -eq 0 ]; then
        SUDO=""
        return 0
    fi

    if ! command -v sudo >/dev/null 2>&1; then
        die "sudo utility not found, and script is not run as root." 1
    fi

    if ! id -nG | grep -qwE "sudo|wheel"; then
        die "User $(whoami) is not in the sudo/wheel group. Run as root or a sudo-enabled user." 1
    fi

    if ! sudo -n true 2>/dev/null && ! sudo -v 2>/dev/null; then
        die "Failed to verify sudo privileges for user $(whoami)." 1
    fi

    SUDO="sudo"
}

check_tool() {
    local tool="$1"
    local pkg="$2"
    local required="${3:-required}"

    if ! command -v "$tool" >/dev/null 2>&1; then
        if [ "$required" = "required" ]; then
            die "Required utility '$tool' not found. Please install package: $pkg" 1
        else
            echo "Warning: utility '$tool' not found (recommended package: $pkg)." >&2
            return 1
        fi
    fi
    return 0
}

write_section() {
    local title="$1"
    local src_file="$2"

    {
        echo "=== ${title} ==="
        cat "$src_file"
        echo ""
    } >> "$REPORT_FILE"
}

log_run() {
    mkdir -p "$LOG_DIR"
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] Format: $VERSION | Report: $REPORT_FILE | Executed by: $(whoami)" >> "$LOG_DIR/report.log"
}

while getopts ":h" opt; do
    case "$opt" in
        h) usage ;;
        \?) die "Unknown option: -$OPTARG. Use -h for help." 1 ;;
    esac
done
shift $((OPTIND - 1))

if [ $# -gt 1 ]; then
    die "Too many arguments provided. Use -h for help." 1
elif [ $# -eq 1 ]; then
    if [[ "$1" = /* ]]; then
        REPORT_FILE="$1"
    else
        REPORT_FILE="$START_DIR/$1"
    fi
else
    REPORT_FILE="$DEFAULT_REPORT"
fi

check_privileges

check_tool "lspci" "pciutils" "optional"
check_tool "lsmem" "util-linux" "optional"
check_tool "sshd" "openssh-server" "required"
check_tool "chage" "passwd" "required"

trap cleanup EXIT

mkdir -p "$TMP_DIR" "$LOG_DIR" "$(dirname "$REPORT_FILE")"

cat > "$TMP_DIR/datehost.tmp" << EOF
DATE: $(date)
HOST: $(hostname)
EOF

cat > "$TMP_DIR/user.tmp" << EOF
CURRENT USER: $(whoami)

USERS:
$(who)
EOF

cat > "$TMP_DIR/files.tmp" << EOF
WORKING DIRECTORY: $BASE_DIR

FILES:
$(ls -la "$BASE_DIR")

HIERARCHY:
$(find "$BASE_DIR" -maxdepth 3)
EOF

cat > "$TMP_DIR/system.tmp" << EOF
KERNEL: $(uname -s) $(uname -r) $(uname -m)
OS_VERSION: $(grep "^VERSION=" /etc/os-release | cut -d'"' -f2)
CPU: $(grep -m1 "model name" /proc/cpuinfo | cut -d':' -f2 | xargs) ($(grep -m1 "MHz" /proc/cpuinfo | cut -d':' -f2 | xargs) MHz)
LOGICAL_CORES_NUMBER: $(nproc)

L1d CACHE: $(lscpu | grep "L1d" | cut -d':' -f2 | xargs)
L1i CACHE: $(lscpu | grep "L1i" | cut -d':' -f2 | xargs)
L2  CACHE: $(lscpu | grep "L2" | cut -d':' -f2 | xargs)
L3  CACHE: $(lscpu | grep "L3" | cut -d':' -f2 | xargs)

TOTAL_PHYSICAL_MEMORY: $(lsmem 2>/dev/null | grep "Total online memory" | cut -d':' -f2 | xargs)

MOTHERBOARD_NAME: $(cat /sys/class/dmi/id/board_name 2>/dev/null || echo "N/A")
BIOS_VERSION: $($SUDO cat /sys/class/dmi/id/bios_version 2>/dev/null || echo "N/A")
BIOS_RELEASE_DATE: $($SUDO cat /sys/class/dmi/id/bios_date 2>/dev/null || echo "N/A")

--- PCI_DEVICES ---
$(lspci 2>/dev/null || echo "lspci unavailable")
EOF

: > "$TMP_DIR/users_sec.tmp"
while IFS=: read -r uname _ uid _ _ _ _; do
    if [ "$uid" -eq 0 ] || { [ "$uid" -ge 1000 ] && [ "$uid" -lt 65534 ]; }; then
        groups_list=$(id -nG "$uname" 2>/dev/null | tr ' ' ',')

        if command -v lslogins >/dev/null 2>&1; then
            last_login=$(lslogins --noheadings -o LAST-LOGIN -l "$uname" 2>/dev/null | xargs)
        elif command -v lastlog2 >/dev/null 2>&1; then
            last_login=$(lastlog2 -u "$uname" 2>/dev/null | tail -n +2 | awk '{$1=""; print $0}' | xargs)
        else
            last_login="lslogins/lastlog2 not found"
        fi
        [ -z "$last_login" ] && last_login="Never"

        pass_change=$(LC_ALL=C $SUDO chage -l "$uname" 2>/dev/null | awk -F': ' '/Last password change/ {print $2}')
        [ -z "$pass_change" ] && pass_change="Unknown"

        printf "User: %-12s | UID: %-5s | Groups: %-25s | Last login: %-22s | Password changed: %s\n" \
            "$uname" "$uid" "$groups_list" "$last_login" "$pass_change" >> "$TMP_DIR/users_sec.tmp"
    fi
done < <(getent passwd)

SSHD_EFFECTIVE=$($SUDO sshd -T 2>/dev/null)
: > "$TMP_DIR/sshd_sec.tmp"
for param in permitrootlogin port logingracetime maxauthtries passwordauthentication pubkeyauthentication; do
    eff_val=$(echo "$SSHD_EFFECTIVE" | awk -v p="$param" '$1 == p {print $2; exit}')
    explicit_line=$(grep -rhiE "^[[:space:]]*${param}[[:space:]]+" /etc/ssh/sshd_config /etc/ssh/sshd_config.d/*.conf 2>/dev/null | head -n 1 | xargs)

    if [ -n "$explicit_line" ]; then
        source_info="explicitly set in config ($explicit_line)"
    else
        source_info="default"
    fi

    printf "%-24s = %-22s [%s]\n" "$param" "$eff_val" "$source_info" >> "$TMP_DIR/sshd_sec.tmp"
done

ps -eo pid,ppid,user,%mem,cmd --sort=-%mem | head -n 6 > "$TMP_DIR/top5_proc.tmp"

EMPTY_PASS=$($SUDO awk -F: '($2 == "") {print $1}' /etc/shadow)
EXTRA_UID0=$(awk -F: '($3 == 0 && $1 != "root") {print $1}' /etc/passwd)

cat > "$TMP_DIR/suspicious.tmp" << EOF
Users with empty password (/etc/shadow): ${EMPTY_PASS:-none found}
Users with UID 0 (excluding root): ${EXTRA_UID0:-none found}
EOF

find /usr/bin /usr/sbin -type f -perm -4000 2>/dev/null | sort > "$TMP_DIR/suid_files.tmp"

: > "$REPORT_FILE"

write_section "DATE_AND_HOST" "$TMP_DIR/datehost.tmp"
write_section "USER_INFORMATION" "$TMP_DIR/user.tmp"
write_section "FILES_INFORMATION" "$TMP_DIR/files.tmp"
write_section "SYSTEM_INFO" "$TMP_DIR/system.tmp"
write_section "USERS_SECURITY" "$TMP_DIR/users_sec.tmp"
write_section "SSHD_PARAMETERS" "$TMP_DIR/sshd_sec.tmp"
write_section "TOP_5_PROCESSES" "$TMP_DIR/top5_proc.tmp"
write_section "SUSPICIOUS_ACCOUNTS" "$TMP_DIR/suspicious.tmp"
write_section "SUID_FILES" "$TMP_DIR/suid_files.tmp"

log_run
cleanup

echo "Report ($VERSION) successfully generated: $REPORT_FILE"
```

**inventory.txt**

```txt
=== DATE_AND_HOST ===
DATE: Sun Dec  6 03:02:45 PM MSK 2026
HOST: debian

=== USER_INFORMATION ===
CURRENT USER: root

USERS:
user     seat0        2026-12-06 14:32
user     tty2         2026-12-06 14:32

=== FILES_INFORMATION ===
WORKING DIRECTORY: /home/user/lab3/PASSPORT

FILES:
total 24
drwxr-xr-x 4 root root 4096 Dec  6 15:02 .
drwxrwxr-x 4 user user 4096 Dec  6 15:02 ..
-rw-r--r-- 1 root root 6332 Dec  6 14:45 inventory.txt
drwxr-xr-x 2 root root 4096 Dec  6 14:45 log
drwxr-xr-x 2 root root 4096 Dec  6 15:02 tmp

HIERARCHY:
/home/user/lab3/PASSPORT
/home/user/lab3/PASSPORT/tmp
/home/user/lab3/PASSPORT/tmp/user.tmp
/home/user/lab3/PASSPORT/tmp/datehost.tmp
/home/user/lab3/PASSPORT/tmp/files.tmp
/home/user/lab3/PASSPORT/inventory.txt
/home/user/lab3/PASSPORT/log
/home/user/lab3/PASSPORT/log/report.log

=== SYSTEM_INFO ===
KERNEL: Linux 6.12.118+deb13-amd64 x86_64
OS_VERSION: 13 (trixie)
CPU: 12th Gen Intel(R) Core(TM) i7-1260P (2496.008 MHz)
LOGICAL_CORES_NUMBER: 1

L1d CACHE: 48 KiB (1 instance)
L1i CACHE: 32 KiB (1 instance)
L2  CACHE: 1.3 MiB (1 instance)
L3  CACHE: 18 MiB (1 instance)

TOTAL_PHYSICAL_MEMORY: 2G

MOTHERBOARD_NAME: VirtualBox
BIOS_VERSION: VirtualBox
BIOS_RELEASE_DATE: 12/01/2006

--- PCI_DEVICES ---
00:00.0 Host bridge: Intel Corporation 440FX - 82441FX PMC [Natoma] (rev 02)
00:01.0 ISA bridge: Intel Corporation 82371SB PIIX3 ISA [Natoma/Triton II]
00:01.1 IDE interface: Intel Corporation 82371AB/EB/MB PIIX4 IDE (rev 01)
00:02.0 VGA compatible controller: VMware SVGA II Adapter
00:03.0 Ethernet controller: Intel Corporation 82540EM Gigabit Ethernet Controller (rev 02)
00:04.0 System peripheral: InnoTek Systemberatung GmbH VirtualBox Guest Service
00:05.0 Multimedia audio controller: Intel Corporation 82801AA AC'97 Audio Controller (rev 01)
00:06.0 USB controller: Apple Inc. KeyLargo/Intrepid USB
00:07.0 Bridge: Intel Corporation 82371AB/EB/MB PIIX4 ACPI (rev 08)
00:0b.0 USB controller: Intel Corporation 82801FB/FBM/FR/FW/FRW (ICH6 Family) USB2 EHCI Controller
00:0d.0 SATA controller: Intel Corporation 82801HM/HEM (ICH8M/ICH8M-E) SATA Controller [AHCI mode] (rev 02)

=== USERS_SECURITY ===
User: root         | UID: 0     | Groups: root                      | Last login: Dec04/11:45            | Password changed: Dec 04, 2026
User: user         | UID: 1000  | Groups: user,sudo,users           | Last login: 14:32                  | Password changed: Sep 13, 2026
User: sra-1        | UID: 1001  | Groups: sra-1,sudo,users          | Last login: Dec05/16:28            | Password changed: Dec 03, 2026
User: u1           | UID: 1002  | Groups: u1,project                | Last login: Never                  | Password changed: Dec 04, 2026
User: u2           | UID: 1003  | Groups: u2,sudo,project           | Last login: Never                  | Password changed: Dec 04, 2026
User: u3           | UID: 1004  | Groups: u3,project                | Last login: Never                  | Password changed: Dec 04, 2026
User: u4           | UID: 1005  | Groups: u4,sec2_viewer            | Last login: Never                  | Password changed: Dec 03, 2026
User: u5           | UID: 1006  | Groups: u5,sec2_viewer            | Last login: Never                  | Password changed: Dec 03, 2026

=== SSHD_PARAMETERS ===
permitrootlogin          = no                     [explicitly set in config (PermitRootLogin no)]
port                     = 22                     [default]
logingracetime           = 30                     [explicitly set in config (LoginGraceTime 30)]
maxauthtries             = 2                      [explicitly set in config (MaxAuthTries 2)]
passwordauthentication   = no                     [explicitly set in config (PasswordAuthentication no)]
pubkeyauthentication     = yes                    [explicitly set in config (PubkeyAuthentication yes)]

=== TOP_5_PROCESSES ===
    PID    PPID USER     %MEM CMD
   3733    1471 user     12.6 gnome-text-editor file:///home/user/lab3/PASSPORT/inventory.txt
   1471    1404 user      7.2 /usr/bin/enlightenment
   1379    1371 user      4.2 /usr/lib/xorg/Xorg vt2 -displayfd 3 -auth /run/user/1000/gdm/Xauthority -nolisten tcp -background none -noreset -keeptty -novtswitch -verbose 3
   1495    1470 user      4.1 /usr/libexec/ibus-extension-gtk3
   1487    1470 user      4.1 /usr/libexec/ibus-ui-gtk3

=== SUSPICIOUS_ACCOUNTS ===
Users with empty password (/etc/shadow): none found
Users with UID 0 (excluding root): none found

=== SUID_FILES ===
/usr/bin/chfn
/usr/bin/chsh
/usr/bin/fusermount3
/usr/bin/gpasswd
/usr/bin/mount
/usr/bin/newgrp
/usr/bin/ntfs-3g
/usr/bin/passwd
/usr/bin/pkexec
/usr/bin/su
/usr/bin/sudo
/usr/bin/umount
/usr/sbin/pppd
```

**report.log**

```log
[2026-12-06 14:45:20] Format: v3 | Report: /home/user/lab3/PASSPORT/inventory.txt | Executed by: root
[2026-12-06 15:02:45] Format: v3 | Report: /home/user/lab3/PASSPORT/inventory.txt | Executed by: root
```

## Вопросы и задания

1. Зачем при создании SSH-ключа предлагается задать парольную фразу и от какой угрозы она защищает?

Парольная фраза — это второй фактор для аутентификации пользователя по SSH. Она предоставляет дополнительную защиту: помимо того, что у пользователя есть ключ, он ещё и знает фразу, а следовательно, шанс того, что учётная запись будет скомпрометирована, уменьшается. Она защищает от ситуаций, когда система пользователя заражена или злоумышленник получил доступ к файлу закрытого ключа — в такой ситуации он не сможет подключиться к серверу, потому что не знает парольной фразы для расшифровки ключа.

2. Зачем при первом подключении по SSH клиент показывает отпечаток ключа сервера и просит подтвердить его? Что произойдёт, если отпечаток изменится?

Защита TOFU (Trust On First Use). Это нужно для защиты от подмены хоста. У каждого сервера уникальный отпечаток; если он изменился — значит, изменился и хост. Это защищает от атак типа MITM и перехвата трафика. При первом подключении открытый ключ сервера сохраняется в `known_hosts` в системе клиента. При смене открытого ключа при попытке подключения к серверу у клиента появится предупреждение, что отпечаток изменился, и подключение прервётся, пока администратор вручную не проверит причину и не удалит старую запись из `known_hosts`.

3. Если у двух пользователей одинаковые пароли, можно ли понять это по /etc/shadow? Почему?

Это невозможно понять, потому что пароли хешируются с применением соли. Соль — это случайная строка, которая дополнительно добавляется к паролю перед хешированием. Это защищает от подбора паролей радужными таблицами и делает хеши даже одинаковых паролей уникальными.

4. Заполните таблицу: атрибут (r, w, x, suid, sgid, sticky bit), сокращённое название, значение для файла, значение для каталога. В таблице должно быть 6 строк.

| Атрибут      | Сокращённое название | Значение для файла               | Значение для каталога                           |
| ------------ | -------------------- | -------------------------------- | ----------------------------------------------- |
| `r`          | read                 | чтение файла                     | просмотр содержимого                            |
| `w`          | write                | запись в файл                    | создание, удаление, изменение файлов            |
| `x`          | execute              | запуск исполняемого файла        | вход в каталог и доступ к метаданным            |
| `suid`       | Set User ID          | запуск файла с правами владельца | -                                               |
| `sgid`       | Set Group ID         | запуск файла с правами группы    | новые файлы наследуют группу каталога           |
| `sticky bit` | Sticky Bit           | -                                | удалять файлы может только их владелец или root |

5. Почему для удаления файла нужны права на каталог, а не на файл? Какие изменения вносит установка sticky bit на каталог?

Каталог в Linux — это таблица с inode — ссылками на файлы внутри каталога. При удалении файла удаляется запись об inode, то есть изменяется именно каталог, а не удаляемый файл, поэтому права на удаление предоставляет каталог, а не файл. Sticky Bit вводит ограничение на удаление файлов внутри директории: удалять или переименовывать файлы могут только их владельцы, владелец каталога и `root`.

6. Приведите команду setfacl, которая даёт конкретному пользователю все права на файл, не делая его владельцем и не добавляя в группы. Как решить с помощью ACL задание 3 из Части 3?

**Команда для выдачи всех прав на файл:**

```sh
setfacl -m u:имя_пользователя:rwx путь_к_файлу
```

**Решение задания 3 из Части 3 с помощью ACL:**

**1 — создать каталог**

```sh
sudo mkdir -p /DATA/sec2
sudo chmod 700 /DATA/sec2
```

**2 — настроить права ACL**

```sh
sudo setfacl -m u:u1:rwx,u:u4:rx,u:u5:rx /DATA/sec2
sudo setfacl -d -m u:u1:rwx,u:u4:rx,u:u5:rx /DATA/sec2
```

7. Чем различаются su, su - и sudo? Почему в Debian для повседневной работы рекомендуют sudo, а не пароль root?

- `su` — переключить пользователя с сохранением переменных окружения, запрашивая пароль переключаемого пользователя.
- `su -` — переключить пользователя и переменные окружения (полный вход), запрашивая пароль переключаемого пользователя.
- `sudo` — выполнить команду с правами администратора, запрашивая пароль текущего пользователя (согласно политике `/etc/sudoers`).

Для повседневной работы рекомендуется использовать `sudo`, потому что:

- Команды с вызовом `sudo` логируются.
- Соблюдается принцип минимальных привилегий.
- Не требуется сообщать общий пароль от `root` нескольким администраторам.
- При совместном администрировании `sudo` позволяет точечно определить, какие команды и с какими параметрами и ключами может выполнять пользователь. Это важно для безопасности.

8. Удалось ли вам обойти ограничение sudo из Части 5, Блок А? Почему правила с подстановочными знаками в sudoers считаются опасными?

Получилось обойти с помощью `sudo passwd -d root` и последующего `su` без пароля.

Подстановочные знаки `*` опасны, т.к. они соответствуют любому набору символов, включая пробелы и дефисы. Это позволяет передавать флаги типа `-d`, `-l`, `-u`, дополнительные аргументы или обходить пути, что приводит к эскалации привилегий.

9. Чем отличается SIGTERM от SIGKILL? Какой из них процесс может перехватить?

- `SIGTERM` (`kill -15`) — процесс может перехватить и обработать сигнал. Это позволяет процессам корректно завершать свою работу и работу дочерних процессов без потерь данных.
- `SIGKILL` (`kill -9`) — принудительный сигнал завершения без возможности перехвата. Есть риск потери данных.

10. Что происходит с процессом, запущенным через &, при закрытии SSH-сессии, и почему nohup меняет это поведение? Почему у процесса с nohup PPID после этого стал другим?

При закрытии SSH-сессии и разрыве псевдотерминала `pts` демон `sshd` отправляет группе процессов терминала сигнал `SIGHUP`, который завершает фоновый процесс.

`nohup` устанавливает для запускаемого процесса игнорирование сигнала `SIGHUP` и отвязывает его вывод от терминала, направляя его в `nohup.out`, поэтому процесс продолжает работать даже после завершения SSH-сессии.

После закрытия SSH-сессии родительский процесс `bash` завершается. Оставшийся фоновый процесс становится «сиротой», и ядро Linux автоматически передаёт его под управление `systemd`, поэтому его `PPID` становится равным `1`.

11. Что такое зомби-процесс? Можно ли его убить командой kill -9 и почему?

Зомби-процесс — это процесс, который уже завершил выполнение и освободил выделенную память, но его запись (PID и код выхода) сохраняется в таблице процессов ядра, т.к. родительский процесс ещё не считал код его завершения системным вызовом `wait()`.

Его невозможно убить с помощью `SIGKILL`, т.к. он уже завершён и не исполняется на процессоре. Чтобы убрать запись о зомби-процессе, необходимо завершить его родительский процесс (`PPID`) — тогда зомби перейдёт под опеку `systemd`, который сразу очистит таблицу.

12. Чем отличается вывод sshd -T от строк, найденных в sshd_config через grep? Приведите пример параметра, у которого они различаются.

`grep` выполняет простой текстовый поиск в файле `sshd_config`, подхватывая в т.ч. закомментированные строки и игнорируя подключаемые файлы (директива `Include`).

`sshd -T` парсит всю конфигурацию демона целиком, объединяя главный конфиг, вложенные файлы и встроенные значения по умолчанию, и выводит итоговые действующие параметры в нижнем регистре.

Пример:

![Сравнение sshd и grep](./assets/sshd_grep.png)

В этом примере видно, что `grep` ничего не вернул, т.к. строка с `Port` закомментирована в файле `/etc/ssh/sshd_config`.  
`sshd -T` вернул `port 22` (в нижнем регистре), т.к. прочитал значение по умолчанию.

13. Какой риск возникает, если владельцем исполняемого файла будет root и на этот файл будет установлен suid?

Возникает риск эскалации привилегий до прав суперпользователя. Если программа позволяет выполнять произвольные команды, открывать оболочку или читать и перезаписывать файлы, то обычный пользователь может изменять защищённые файлы, например `/etc/shadow` или `/etc/sudoers`.
