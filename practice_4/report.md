# Отчёт по практической работе 4 "Введение в Linux"

## Титульный лист

<div align="center">

# Национальный исследовательский университет ИТМО

## Факультет прикладной информатики

### Образовательная программа

### 45.03.04 «Интеллектуальные системы в гуманитарной сфере»

<br><br>

# ПРАКТИЧЕСКАЯ РАБОТА №4

## Подсистема хранения Linux: диски, файловые системы, LVM

</div>

<br><br>

**Дисциплина:** Введение в ОС Linux

**Выполнил:** студент группы К3161, Стяжкин Р. А.

**Преподаватель:** Корчагина Д. А.

**Дата:** 07.12.2026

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

### Часть 1: вывод lsblk, blockdev и df -h.

**вывод lsblk**

![вывод lsblk](./assets/1_lsblk.png)

**blockdev**

![blockdev](./assets/1_blockdev.png)

**df -h**

![dfh](./assets/1_df.png)

### Часть 2: вывод tune2fs (корневая ФС, значения до и после изменения резерва), вывод df -i.

**tune2fs (до изменения резерва)**

![](./assets/2_tune2fs_before.png)

**tune2fs (после изменения резерва)**

![tune2fs (после изменения резерва)](./assets/2_tune2fs_after.png)

**вывод df -i**

![dfi](./assets/2_dfi.png)

### Часть 3: fdisk -l до и после, команды resize2fs.

**fdisk -l (до)**

![fdisk -l (до)](./assets/3_fdisk_before.png)

**fdisk -l (после)**

![fdisk -l (после)](./assets/3_fdisk_after.png)

**команды resize2fs**

![resize2fs](./assets/3_resize2fs.png)

Размер файловой системы увеличился до размера раздела `sdb1`, то есть до `2GB`.

![dfh_after](./assets/3_dfh_after.png)

### Часть 4. Логические тома LVM

**выводы lsblk**

До создания томов:

![lsblk before](./assets/4_lsblk.png)

После создания томов (до расширения `lv_linear`):

![lsblk each](./assets/4_lsblk_each_v.png)

После создания томов (после расширения `lv_linear`)

![lsblk after](./assets/4_lsblk_after.png)

**vgs/vgdisplay**

![vgdisplay_gr01](./assets/4_vgdisplay_gr01.png)

![vgdisplay_gr02](./assets/4_vgdisplay_gr02.png)

![vgdisplay_gr03](./assets/4_vgdisplay_gr03.png)

**lvs/lvdisplay**

![lvdisplay_linear](./assets/4_lvdisplay_linear.png)

![lvdisplay_stripe](./assets/4_lvdisplay_stripe.png)

![lvdisplay_mirror](./assets/4_lvdisplay_mirror.png)

Списки групп и логических томов:

![pvs_lvs](./assets/4_vgs_lvs.png)

**df -hT для каждого тома**

До расширения `lv_linear`:

![df -hT](./assets/4_df_before.png)

После расширения `lv_linear`:

![df -hT](./assets/4_df_after.png)

### Часть 5: текст /etc/fstab, вывод findmnt после перезагрузки.

**текст /etc/fstab**

![текст /etc/fstab](./assets/5_etc_fstab.png)

**вывод findmnt после перезагрузки**

![вывод findmnt после перезагрузки](./assets/5_findmnt_after_reboot.png)

### Часть 6: последовательность команд сценария А, команды сценария Б и результат сравнения файлов.

**последовательность команд сценария А**

1. Посмотреть, смотрировался ли `/mnt/vol3`:

![шаг 1](./assets/5_step1_findmnt.png)

2. Посмотреть ошибку в журнале:

![шаг 2](./assets/5_step2_journalctl.png)

3. Вывести все PV, VG и LV:

![шаг 3](./assets/5_seqA_v_lists.png)

4. В выводе видим предупреждение о отсутствующем PV из `gr03`.

![шаг 3 продолжение](./assets/5_seqA_lvs_wflags.png)

Также видим, что зеркало в `gr03` не определено и отмечено как `[unknown]`.

5. Запускаем том `lv_mirror` в аварийном режиме, монтируем и смотрим, сохранились ли данные:

![шаг 5](./assets/5_seqA_emergency_mount.png)

Данные сохранились, файл `mirror_file.txt` содержит нужный текст.

6. Находим новый носитель, создаём раздел.

![шаг6_1](./assets/5_seqA_lsblk.png)

![шаг6_2](./assets/5_seqA_fdisk.png)

![шаг6_3](./assets/5_seqA_partition.png)

7. Добавляем его в группу `gr03`, восстанавливаем зеркало, удаляем отсутствующий PV.

![шаг7_1](./assets/5_seqA_vgextend.png)

![шаг7_2](./assets/5_seqA_repair_mirror.png)

8. Убеждаемся, что том снова избыточен.

![шаг 8](./assets/5_seqA_ensure.png)

**последовательность команд сценария Б**

1. Создаём файл `live.txt` в `/mnt/vol1`

```sh
cd /mnt/vol1
touch live.txt
```

2. Пишем скрипт `live_write.sh`

```sh
#!/bin/bash

while true; do
  date >> /mnt/vol1/live.txt
  sleep 3
done

```

Делаем исполняемым `chmod 774 /mnt/vol1/live_write.sh` и запускаем в фоне `/mnt/vol1/live_write.sh &`.

Проверка работы:

![шаг 1](./assets/5_seqB_tail.png)

В результате видим, как в реальном времени файл заполняется датой раз в 3 секунды.

3. Создаём снапшот и монтируем только для чтения в `/mnt/snap`

![шаг 2](./assets/5_seqB_snap.png)

4. Немного ждём и останавливаем процесс записи в файл.

![шаг 3](./assets/5_seqB_term.png)

5. Смотрим разницу между `live.txt` в снапшоте и `live.txt` в `mnt/vol1`.

![шаг 4](./assets/5_seqB_diff.png)

Как видно, снапшот не копирует полностью том, как это делает зеркало. Он только лишь сохраняет разницу между состояниями.

6. Отмонтируем и удалим снапшот.

![шаг 5](./assets/5_seqB_lvremove.png)

### Часть 7: script_passport_v4.sh, сгенерированный им отчёт (для ВМ с LVM и без LVM), содержимое лога.

**листинг script_passport_v4.sh**

```sh
#!/bin/bash

VERSION="v4"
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

Collects system passport, security audit, and storage/LVM data into a single report (format $VERSION).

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

print_disks() {
    local tmp_file="$TMP_DIR/disks.tmp"
    : > "$tmp_file"

    for name in $(lsblk -dn -e7 -o NAME,TYPE | awk '$2 == "disk" {print $1}'); do
        local d="/dev/${name}"
        local size=$(lsblk -dn -o SIZE "$d" | xargs)
        local sector_size=$($SUDO blockdev --getss "$d" 2>/dev/null)
        local sector_count=$($SUDO blockdev --getsz "$d" 2>/dev/null)
        local model=$(lsblk -dn -o MODEL "$d" | xargs)

        cat >> "$tmp_file" << EOF
DISK NAME: /dev/${name}
DISK SIZE: ${size:-N/A}
SECTOR SIZE: ${sector_size:-N/A} bytes
SECTOR COUNT: ${sector_count:-N/A}
MODEL: ${model:-N/A}

EOF
    done
}

print_partitions() {
    local tmp_file="$TMP_DIR/partitions.tmp"
    : > "$tmp_file"

    for name in $(lsblk -ln -e7 -o NAME,TYPE | awk '$2 == "part" {print $1}'); do
        local p="/dev/${name}"
        local parent=$(lsblk -no PKNAME "$p" | xargs)
        local size=$(lsblk -no SIZE "$p" | xargs)
        local table_type=$(lsblk -no PTTYPE "$p" | xargs)
        local puuid=$(lsblk -no PARTUUID "$p" | xargs)

        cat >> "$tmp_file" << EOF
PARTITION NAME: $name
PARTITION PARENT DISK: ${parent:-N/A}
PARTITION SIZE: ${size:-N/A}
PARTITION TABLE TYPE: ${table_type:-N/A}
PARTITION UUID: ${puuid:-N/A}

EOF
    done
}

print_filesystems() {
    local tmp_file="$TMP_DIR/filesystems.tmp"
    : > "$tmp_file"

    while read -r dev fstype; do
        [ -z "$fstype" ] && continue
        [ "$fstype" = "LVM2_member" ] && continue

        local uuid=$(lsblk -no UUID "$dev" 2>/dev/null | head -n1 | xargs)
        local label=$(lsblk -no LABEL "$dev" 2>/dev/null | head -n1 | xargs)
        local df_line=$(df -hT "$dev" 2>/dev/null | awk 'NR==2')

        local size used pcent
        if [ -n "$df_line" ] && echo "$df_line" | awk '{print $1}' | grep -qE "^/dev/"; then
            size=$(echo "$df_line" | awk '{print $3}')
            used=$(echo "$df_line" | awk '{print $4}')
            pcent=$(echo "$df_line" | awk '{print $6}')
        else
            size=$(lsblk -no SIZE "$dev" 2>/dev/null | head -n1 | xargs)
            used="not mounted"
            pcent="N/A"
        fi

        cat >> "$tmp_file" << EOF
DEVICE: $dev
FSTYPE: $fstype
UUID: ${uuid:-N/A}
LABEL: ${label:-N/A}
SIZE: ${size:-N/A}
USED: $used
USE%: $pcent

EOF
    done < <(lsblk -lnp -e7 -o NAME,FSTYPE)
}

print_mounts() {
    local tmp_file="$TMP_DIR/mounts.tmp"
    : > "$tmp_file"

    echo "--- ACTIVE DISK MOUNTS (findmnt) ---" >> "$tmp_file"
    findmnt -rn -t ext2,ext3,ext4,xfs,btrfs,vfat,ntfs,ntfs3,exfat,f2fs -o SOURCE,TARGET,FSTYPE,OPTIONS | \
    while read -r src target fstype opts; do
        printf "SOURCE: %-28s | TARGET: %-18s | TYPE: %-6s | OPTIONS: %s\n" \
            "$src" "$target" "$fstype" "$opts" >> "$tmp_file"
    done

    echo "" >> "$tmp_file"
    echo "--- /etc/fstab VERIFICATION ---" >> "$tmp_file"
    local missing_found=0

    while IFS= read -r line; do
        line=$(echo "$line" | sed 's/#.*//' | xargs)
        [ -z "$line" ] && continue

        local spec=$(echo "$line" | awk '{print $1}')
        local mpoint=$(echo "$line" | awk '{print $2}')
        local fstype=$(echo "$line" | awk '{print $3}')

        [ "$fstype" = "swap" ] || [ "$mpoint" = "none" ] || [ "$mpoint" = "swap" ] && continue

        if ! findmnt -rn "$mpoint" >/dev/null 2>&1; then
            echo "[NOT MOUNTED] $spec -> $mpoint ($fstype)" >> "$tmp_file"
            missing_found=1
        fi
    done < /etc/fstab

    if [ "$missing_found" -eq 0 ]; then
        echo "All non-swap entries in /etc/fstab are currently mounted." >> "$tmp_file"
    fi
}

print_lvm() {
    local tmp_file="$TMP_DIR/lvm.tmp"
    : > "$tmp_file"

    if ! command -v pvs >/dev/null 2>&1 || ! command -v vgs >/dev/null 2>&1 || ! command -v lvs >/dev/null 2>&1; then
        echo "LVM не используется" > "$tmp_file"
        return 0
    fi

    local pvs_out=$($SUDO pvs --separator ' | ' -o pv_name,vg_name,pv_fmt,pv_attr,pv_size,pv_free 2>/dev/null)
    local vgs_out=$($SUDO vgs --separator ' | ' -o vg_name,pv_count,lv_count,vg_attr,vg_size,vg_free 2>/dev/null)
    local lvs_out=$($SUDO lvs --separator ' | ' -o lv_name,vg_name,lv_attr,lv_size,segtype,copy_percent 2>/dev/null)

    if [ -z "$pvs_out" ] && [ -z "$vgs_out" ] && [ -z "$lvs_out" ]; then
        echo "LVM не используется" > "$tmp_file"
        return 0
    fi

    {
        echo "--- PHYSICAL VOLUMES (pvs) ---"
        echo "${pvs_out:-none}"
        echo ""
        echo "--- VOLUME GROUPS (vgs) ---"
        echo "${vgs_out:-none}"
        echo ""
        echo "--- LOGICAL VOLUMES (lvs) ---"
        echo "${lvs_out:-none}"
        echo ""
        echo "--- LV LAYOUT & DEVICES (lvs -a -o+devices) ---"
        $SUDO lvs -a --separator ' | ' -o lv_name,vg_name,segtype,lv_size,devices 2>/dev/null
    } >> "$tmp_file"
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
check_tool "lsblk" "util-linux" "required"
check_tool "blockdev" "util-linux" "required"
check_tool "blkid" "util-linux" "required"
check_tool "findmnt" "util-linux" "required"
check_tool "pvs" "lvm2" "optional"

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
WORKING DIRECTORY: $START_DIR

FILES:
$(ls -la "$START_DIR")

HIERARCHY:
$(find "$START_DIR" -maxdepth 3)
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

print_disks
print_partitions
print_filesystems
print_mounts
print_lvm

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
write_section "DISKS" "$TMP_DIR/disks.tmp"
write_section "PARTITIONS" "$TMP_DIR/partitions.tmp"
write_section "FILESYSTEMS" "$TMP_DIR/filesystems.tmp"
write_section "MOUNT_POINTS" "$TMP_DIR/mounts.tmp"
write_section "LVM" "$TMP_DIR/lvm.tmp"

log_run
cleanup

echo "Report ($VERSION) successfully generated: $REPORT_FILE"

```

**сгенерированный отчёт**

```txt
=== DATE_AND_HOST ===
DATE: Wed Dec  9 05:37:59 AM MSK 2026
HOST: debian

=== USER_INFORMATION ===
CURRENT USER: root

USERS:
user     seat0        2026-12-08 15:52
user     tty2         2026-12-08 15:52

=== FILES_INFORMATION ===
WORKING DIRECTORY: /home/user/lab4

FILES:
total 28
drwxrwxr-x  3 user user  4096 Dec  9 05:37 .
drwx------ 21 user user  4096 Dec  9 05:32 ..
drwxr-xr-x  4 root root  4096 Dec  9 05:37 PASSPORT
-rwxrwxr--  1 user user 12069 Dec  9 05:31 script_passport_v4.sh
-rw-rw-r--  1 user user  1024 Dec  9 05:25 .script_passport_v4.sh.swp

HIERARCHY:
/home/user/lab4
/home/user/lab4/.script_passport_v4.sh.swp
/home/user/lab4/PASSPORT
/home/user/lab4/PASSPORT/tmp
/home/user/lab4/PASSPORT/tmp/user.tmp
/home/user/lab4/PASSPORT/tmp/datehost.tmp
/home/user/lab4/PASSPORT/tmp/files.tmp
/home/user/lab4/PASSPORT/inventory.txt
/home/user/lab4/PASSPORT/log
/home/user/lab4/PASSPORT/log/report.log
/home/user/lab4/script_passport_v4.sh

=== SYSTEM_INFO ===
KERNEL: Linux 6.12.121+deb13-amd64 x86_64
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
User: user         | UID: 1000  | Groups: user,sudo,users           | Last login: Dec08/15:52            | Password changed: Sep 13, 2026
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
   1561    1494 user      7.3 /usr/bin/enlightenment
   1584    1560 user      4.1 /usr/libexec/ibus-extension-gtk3
   1575    1560 user      4.0 /usr/libexec/ibus-ui-gtk3
   1480    1474 user      4.0 /usr/lib/xorg/Xorg vt2 -displayfd 3 -auth /run/user/1000/gdm/Xauthority -nolisten tcp -background none -noreset -keeptty -novtswitch -verbose 3
   1587       1 user      3.2 /usr/libexec/ibus-x11 --kill-daemon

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

=== DISKS ===
DISK NAME: /dev/sda
DISK SIZE: 10G
SECTOR SIZE: 512 bytes
SECTOR COUNT: 20971520
MODEL: VBOX HARDDISK

DISK NAME: /dev/sdb
DISK SIZE: 2G
SECTOR SIZE: 512 bytes
SECTOR COUNT: 4194304
MODEL: VBOX HARDDISK

DISK NAME: /dev/sdc
DISK SIZE: 2G
SECTOR SIZE: 512 bytes
SECTOR COUNT: 4194304
MODEL: VBOX HARDDISK

DISK NAME: /dev/sdd
DISK SIZE: 2G
SECTOR SIZE: 512 bytes
SECTOR COUNT: 4194304
MODEL: VBOX HARDDISK

DISK NAME: /dev/sde
DISK SIZE: 2G
SECTOR SIZE: 512 bytes
SECTOR COUNT: 4194304
MODEL: VBOX HARDDISK

DISK NAME: /dev/sdf
DISK SIZE: 2G
SECTOR SIZE: 512 bytes
SECTOR COUNT: 4194304
MODEL: VBOX HARDDISK

DISK NAME: /dev/sdg
DISK SIZE: 2G
SECTOR SIZE: 512 bytes
SECTOR COUNT: 4194304
MODEL: VBOX HARDDISK

DISK NAME: /dev/sdh
DISK SIZE: 2G
SECTOR SIZE: 512 bytes
SECTOR COUNT: 4194304
MODEL: VBOX HARDDISK

DISK NAME: /dev/sdi
DISK SIZE: 2G
SECTOR SIZE: 512 bytes
SECTOR COUNT: 4194304
MODEL: VBOX HARDDISK


=== PARTITIONS ===
PARTITION NAME: sda1
PARTITION PARENT DISK: sda
PARTITION SIZE: 9.4G
PARTITION TABLE TYPE: dos
PARTITION UUID: 14de1553-01

PARTITION NAME: sda2
PARTITION PARENT DISK: sda
PARTITION SIZE: 1K
PARTITION TABLE TYPE: dos
PARTITION UUID: 14de1553-02

PARTITION NAME: sda5
PARTITION PARENT DISK: sda
PARTITION SIZE: 583M
PARTITION TABLE TYPE: dos
PARTITION UUID: 14de1553-05

PARTITION NAME: sdb1
PARTITION PARENT DISK: sdb
PARTITION SIZE: 2G
PARTITION TABLE TYPE: gpt
PARTITION UUID: aa344224-2675-4655-9eb8-f4833720f26c

PARTITION NAME: sdc1
PARTITION PARENT DISK: sdc sdc1
PARTITION SIZE: 2G 4G
PARTITION TABLE TYPE: gpt
PARTITION UUID: 86e3604f-193a-4606-9dc9-dbb90fcd733f

PARTITION NAME: sdd1
PARTITION PARENT DISK: sdd sdd1
PARTITION SIZE: 2G 4G
PARTITION TABLE TYPE: gpt
PARTITION UUID: 4c98a494-ddc6-498b-91c8-338c44f19864

PARTITION NAME: sde1
PARTITION PARENT DISK: sde sde1
PARTITION SIZE: 2G 4G
PARTITION TABLE TYPE: gpt
PARTITION UUID: d7e115dc-4dbe-4a86-ae83-36d168babf35

PARTITION NAME: sdf1
PARTITION PARENT DISK: sdf sdf1
PARTITION SIZE: 2G 4G
PARTITION TABLE TYPE: gpt
PARTITION UUID: 7c8aa362-c271-493c-bc13-9d405c22d634

PARTITION NAME: sdg1
PARTITION PARENT DISK: sdg sdg1 sdg1 dm-2 dm-3
PARTITION SIZE: 2G 4M 1G 1G 1G
PARTITION TABLE TYPE: gpt
PARTITION UUID: 858f9679-5d77-4bd9-b0ca-220584eec4e5

PARTITION NAME: sdh1
PARTITION PARENT DISK: sdh dm-10 dm-9 sdh1 sdh1
PARTITION SIZE: 2G 1G 1G 4M 1G
PARTITION TABLE TYPE: gpt
PARTITION UUID: 077263a4-1852-4497-b4a0-77d44d19462e

PARTITION NAME: sdi1
PARTITION PARENT DISK: sdi sdi1
PARTITION SIZE: 2G 4G
PARTITION TABLE TYPE: gpt
PARTITION UUID: add80faf-2f78-420b-a06d-4c17404cedb9


=== FILESYSTEMS ===
DEVICE: /dev/sda1
FSTYPE: ext4
UUID: ae710e26-036a-433d-8082-41fba14b2079
LABEL: N/A
SIZE: 9.2G
USED: 6.5G
USE%: 75%

DEVICE: /dev/sda5
FSTYPE: swap
UUID: 3f744ddf-1a6b-4756-99e6-cc209374f163
LABEL: N/A
SIZE: 583M
USED: not mounted
USE%: N/A

DEVICE: /dev/sdb1
FSTYPE: ext4
UUID: a36fc565-0a4f-47ef-9044-387511ff81cd
LABEL: N/A
SIZE: 2G
USED: not mounted
USE%: N/A

DEVICE: /dev/mapper/gr02-lv_stripe
FSTYPE: ext4
UUID: 22402d4c-bceb-4a2d-9875-97993e31c2c0
LABEL: N/A
SIZE: 3.9G
USED: 1.1M
USE%: 1%

DEVICE: /dev/mapper/gr01-lv_linear
FSTYPE: ext4
UUID: bd8238fe-9450-4b32-a550-038e99e549f1
LABEL: N/A
SIZE: 3.9G
USED: 812K
USE%: 1%

DEVICE: /dev/mapper/gr03-lv_mirror
FSTYPE: ext4
UUID: a105bf84-f7b8-45cf-b2e1-fa2496244a9f
LABEL: N/A
SIZE: 974M
USED: 284K
USE%: 1%


=== MOUNT_POINTS ===
--- ACTIVE DISK MOUNTS (findmnt) ---
SOURCE: /dev/sda1                    | TARGET: /                  | TYPE: ext4   | OPTIONS: rw,relatime,errors=remount-ro
SOURCE: /dev/mapper/gr01-lv_linear   | TARGET: /mnt/vol1          | TYPE: ext4   | OPTIONS: rw,relatime
SOURCE: /dev/mapper/gr02-lv_stripe   | TARGET: /mnt/vol2          | TYPE: ext4   | OPTIONS: rw,relatime,stripe=32
SOURCE: /dev/mapper/gr03-lv_mirror   | TARGET: /mnt/vol3          | TYPE: ext4   | OPTIONS: rw,relatime

--- /etc/fstab VERIFICATION ---
[NOT MOUNTED] /dev/sr0 -> /media/cdrom0 (udf,iso9660)

=== LVM ===
--- PHYSICAL VOLUMES (pvs) ---
  PV | VG | Fmt | Attr | PSize | PFree
  /dev/sdc1 | gr01 | lvm2 | a-- | <2.00g | <1.99g
  /dev/sdd1 | gr01 | lvm2 | a-- | <2.00g | 0
  /dev/sde1 | gr02 | lvm2 | a-- | <2.00g | 0
  /dev/sdf1 | gr02 | lvm2 | a-- | <2.00g | 0
  /dev/sdg1 | gr03 | lvm2 | a-- | <2.00g | 1016.00m
  /dev/sdh1 | gr03 | lvm2 | a-- | <2.00g | 1016.00m
  /dev/sdi1 | gr01 | lvm2 | a-- | <2.00g | 0

--- VOLUME GROUPS (vgs) ---
  VG | #PV | #LV | Attr | VSize | VFree
  gr01 | 3 | 1 | wz--n- | <5.99g | <1.99g
  gr02 | 2 | 1 | wz--n- | 3.99g | 0
  gr03 | 2 | 1 | wz--n- | 3.99g | 1.98g

--- LOGICAL VOLUMES (lvs) ---
  LV | VG | Attr | LSize | Type | Cpy%Sync
  lv_linear | gr01 | -wi-ao---- | 4.00g | linear |
  lv_linear | gr01 | -wi-ao---- | 4.00g | linear |
  lv_linear | gr01 | -wi-ao---- | 4.00g | linear |
  lv_stripe | gr02 | -wi-ao---- | 3.99g | striped |
  lv_mirror | gr03 | rwi-aor--- | 1.00g | raid1 | 100.00

--- LV LAYOUT & DEVICES (lvs -a -o+devices) ---
  LV | VG | Type | LSize | Devices
  lv_linear | gr01 | linear | 4.00g | /dev/sdd1(0)
  lv_linear | gr01 | linear | 4.00g | /dev/sdi1(0)
  lv_linear | gr01 | linear | 4.00g | /dev/sdc1(0)
  lv_stripe | gr02 | striped | 3.99g | /dev/sde1(0),/dev/sdf1(0)
  lv_mirror | gr03 | raid1 | 1.00g | lv_mirror_rimage_0(0),lv_mirror_rimage_1(0)
  [lv_mirror_rimage_0] | gr03 | linear | 1.00g | /dev/sdg1(1)
  [lv_mirror_rimage_1] | gr03 | linear | 1.00g | /dev/sdh1(1)
  [lv_mirror_rmeta_0] | gr03 | linear | 4.00m | /dev/sdg1(0)
  [lv_mirror_rmeta_1] | gr03 | linear | 4.00m | /dev/sdh1(0)

```

**содержимое лога**

```log
[2026-12-09 05:33:27] Format: v4 | Report: /home/user/lab4/PASSPORT/inventory.txt | Executed by: root
[2026-12-09 05:37:55] Format: v4 | Report: /home/user/lab4/PASSPORT/inventory.txt | Executed by: root
[2026-12-09 05:37:58] Format: v4 | Report: /home/user/lab4/PASSPORT/inventory.txt | Executed by: root
[2026-12-09 05:38:00] Format: v4 | Report: /home/user/lab4/PASSPORT/inventory.txt | Executed by: root

```

## Вопросы и задания

1. Что такое inode? Какие поля он содержит в ext4?

inode - структура данных в `ext4`, которая содержит метаданные файла или каталога, за исключением имени и содержимого.

Поля inode:

- тип объекта
- права доступа
- UID и GID владельцев
- размер файла в байтах
- временные метки (последний доступ, изменение данных и метаданных)
- счётчик жёстких ссылок и указатели на блоки данных на диске (ссылки на сами файлы)

2. В Части 2 вы определили число блоков. Что такое блок в этом случае и чем он отличается от сектора диска?

Блок - это единица выделения места на уровне файловой системы (4096 байт), минимальный объём пространства, выделяемого под хранение файла.

Сектор - минимальный участок накопителя на уровне контроллера и ядра (обычно 512 или 4096 байт). Один сектор ФС объединяет в себе несколько секторов диска.

3. Как вы увеличили раздел в Части 3? Какие команды использовали? В чём состояла суть выполненных действий и почему порядок действий важен?

1. Размонтировали ФС (umount /mnt/disk1).
1. Утилитой fdisk /dev/sdb удалили старую запись о разделе (d) и создали новую (n) с тем же начальным сектором до конца диска, отказавшись от стирания сигнатуры ext4 (N), и сохранили (w).
1. Проверили целостность ФС (e2fsck -f /dev/sdb1).
1. Растянули ФС на весь новый объём раздела (resize2fs /dev/sdb1) и смонтировали обратно (mount).

Суть и важность порядка:

Таблица разделов лишь задаёт границы (начальный и конечный секторы), не трогая сами данные на диске. Сначала нужно расширить «контейнер» (границы раздела с сохранением стартового сектора, иначе потеряется суперблок ФС), затем убедиться в отсутствии ошибок (e2fsck), и только потом растягивать внутреннюю структуру файловой системы (resize2fs) на освободившееся место.

4. Почему лучше указывать в fstab UUID или имя LVM-тома, а не /dev/sdX? Для чего нужна опция nofail?

UUID / имя LVM вместо /dev/sdX: имена устройств /dev/sda, /dev/sdb присваиваются ядром динамически в порядке обнаружения дисков. При добавлении нового диска или смене порта буквы могут сместиться, и система смонтирует не тот раздел. UUID (уникальный идентификатор ФС) и путь /dev/mapper/VG-LV привязаны к метаданным самого тома и остаются неизменными.

Опция nofail: указывает системе не прерывать загрузку ОС, если устройство отсутствует или повреждено. Без nofail при отключении диска загрузка зависнет на 90 секунд и перейдёт в аварийный режим.

5. Чем различаются линейный, чередующийся и зеркальный тома? Для каждого укажите, что произойдёт при отказе одного диска.

• Линейный (linear): записывает данные последовательно (сначала заполняет первый диск, затем переходит на второй); объёмы складываются. При отказе одного диска: том разрушается, данные на отказавшем диске теряются (с выжившего диска можно попытаться спасти лишь часть файлов, попавших в его экстенты).
• Чередующийся (striped, RAID 0): делит данные на полосы и пишет их параллельно на несколько дисков для высокой скорости. При отказе одного диска: том полностью разрушается, теряются все данные без возможности восстановления.
• Зеркальный (raid1): дублирует каждый блок данных одновременно на два диска. При отказе одного диска: том сохраняет работоспособность и все данные (переходит в деградированный режим degraded), его можно смонтировать и восстановить избыточность заменой диска.

6. Предположим, вы хотите расширить том lv_stripe из Части 4 ещё одним диском с единственным разделом. Получится ли это? Почему нет и что для этого нужно?

Нет, не получится. Том lv_stripe создан с числом полос -i 2 (чередование по 2 дискам), поэтому для сохранения параллельной записи экстенты должны распределяться парами. Чтобы расширить такой том, необходимо добавить в группу gr02 сразу два физических тома (PV), равных числу полос (-i 2), и только после этого выполнить lvextend.

7. Почему при расширении тома в Части 4 не потребовалось размонтировать ФС, а при изменении раздела в Части 3 потребовалось (для безопасной работы)?

• В Части 4 (LVM) сам логический том не удаляется и не пересоздаётся: ядро динамически добавляет новые экстенты в конец виртуального блочного устройства, а ext4 поддерживает онлайн-расширение «на лету» (добавление новых групп блоков в конец ФС без изменения начального адреса).
• В Части 3 (fdisk) для изменения размера обычного раздела в таблице разделов требуется удалить старую запись и создать новую, а затем запустить полную проверку e2fsck -f. Изменение таблицы разделов и проверка e2fsck на смонтированной, активно изменяемой ФС приводят к рассинхронизации кэша ядра с диском и разрушению данных.

8. Вы создали снапшот в 1 ГБ для тома большего объёма, и его хватило. Почему? Что произойдёт, если снапшот заполнится?

• Почему хватило 1 ГБ: снапшот LVM работает по технологии Copy-on-Write (копирование при записи). В момент создания он не копирует весь том, а сохраняет в себя только исходные версии тех блоков, которые были перезаписаны или удалены на основном томе после создания снимка. Поскольку за время теста изменилось меньше 1 ГБ данных, места хватило.
• Если снапшот заполнится (на 100%): LVM автоматически пометит его как недействительный (Invalid), принудительно отключит и удалит метаданные снимка — снапшот станет нечитаемым (основной том при этом продолжит работать штатно).

9. Отличались ли файлы в снапшоте и в оригинале в Части 6? Почему?

Да, отличались: в файле на оригинальном томе /mnt/vol1/live.txt оказалось больше строк с датами, чем в файле из снапшота /mnt/snap/live.txt. Снапшот зафиксировал состояние файловой системы ровно в момент выполнения команды lvcreate -s, а все последующие дозаписи цикла while происходили только на основном томе (старые блоки перезаписываемых участков при этом сохранялись в область Copy-on-Write снапшота).

10. Почему зеркало (raid1) не заменяет резервное копирование?

Зеркалирование синхронно дублирует все операции записи и удаления на оба диска. Если пользователь случайно удалит файл, программа перезапишет базу данных, вирус зашифрует диски или произойдёт логический сбой файловой системы — эти изменения мгновенно отразятся на обоих дисках зеркала. RAID 1 защищает только от физического выхода из строя одного накопителя, но не от ошибок человека, программных сбоев или вредоносного ПО.

11. Как ваш скрипт определяет, что в системе нет LVM? Как он поведёт себя без прав root?

• Проверка наличия LVM: функция print_lvm сначала проверяет наличие исполняемых утилит pvs, vgs, lvs в системе (command -v). Если утилит нет, либо если все три команды возвращают пустой вывод (в системе не создано ни одного PV, VG или LV), функция записывает в раздел строку LVM не используется и завершается без ошибки.
• Поведение без прав root: в самом начале выполнения вызывается функция check_privileges. Если скрипт запущен не от root (EUID != 0), она проверяет членство текущего пользователя в группе sudo/wheel и возможность подтвердить права через sudo. Если прав недостаточно, скрипт выводит сообщение об ошибке в stderr и завершает работу с ненулевым кодом (exit 1) через функцию die.
