# Отчёт по практической работе 5 "Введение в Linux"

## Титульный лист

<div align="center">

# Национальный исследовательский университет ИТМО

## Факультет прикладной информатики

### Образовательная программа

### 45.03.04 «Интеллектуальные системы в гуманитарной сфере»

<br><br>

# ПРАКТИЧЕСКАЯ РАБОТА №5

## Основы контейнеризации в Linux: Docker

</div>

<br><br>

**Дисциплина:** Введение в ОС Linux

**Выполнил:** студент группы К3161, Стяжкин Р. А.

**Преподаватель:** Корчагина Д. А.

**Дата:** 22.12.2026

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

### Часть 1: Установка и проверка Docker

**docker system info**

![sysinfo](./assets/1-sys-info.png)

**docker version**

![version](./assets/1-version.png)

### Часть 2: Первые контейнеры

**Однострочник для очистки контейнеров**

```bash
printf "Type 'I AM SURE' to delete all containers: " && read ans && [ "$ans" = "I AM SURE" ] && docker ps -aq | xargs -r docker rm -f || echo "CANCELED"
```

### Часть 3: Образ и контейнер: commit и Dockerfile

**Первые 20 строк вывода `docker diff base`:**

```
sra-1@debian:~$ sudo docker diff base | head -c 20
C /etc
A /etc/nanorcsra-1@debian:~$ sudo docker diff base | head -n 20
C /root
A /root/.bash_history
C /etc
C /etc/alternatives
A /etc/alternatives/pico
A /etc/alternatives/editor
A /etc/nanorc
C /usr
C /usr/share
C /usr/share/info
A /usr/share/info/nano.info.gz
C /usr/share/lintian
C /usr/share/lintian/overrides
A /usr/share/lintian/overrides/nano
C /usr/share/doc
A /usr/share/doc/nano
A /usr/share/doc/nano/examples
A /usr/share/doc/nano/changelog.Debian.gz
A /usr/share/doc/nano/copyright
A /usr/share/nano
```

Различия между `A`, `C` и `D` в выводе `docker diff`:

- `A` - файл создан (Added)
- `C` - файл изменён (Changed)
- `D` - файл удалён (Deleted)

**Сравнение контейнера, созданного с помощью commit и Dockerfile**

```
sra-1@debian:~/docker$ sudo docker images
                                                                                    i Info →   U  In Use
IMAGE                   ID             DISK USAGE   CONTENT SIZE   EXTRA
hello-world:latest      8c1bdbe92e92       25.9kB         9.49kB
my-ubuntu:1.0           4deb60a27c79        119MB         30.1MB
my_ubuntu_nano:latest   f3533d926c6c        242MB         76.4MB
nginx:latest            d7651a0bea49        244MB         66.9MB
ubuntu:latest           a8417def3fc3        163MB         45.9MB
sra-1@debian:~/docker$ sudo docker image history my-ubuntu:1.0
IMAGE          CREATED         CREATED BY                                      SIZE      COMMENT
4deb60a27c79   4 minutes ago   CMD ["/bin/bash"]                               0B        buildkit.dockerfile.v0
<missing>      4 minutes ago   RUN /bin/sh -c apt-get update && apt-get ins…   1.33MB    buildkit.dockerfile.v0
<missing>      8 days ago      /bin/sh -c #(nop)  CMD ["/bin/bash"]            0B
<missing>      8 days ago      /bin/sh -c #(nop) ADD file:386e8095830c34a79…   87.7MB
<missing>      8 days ago      /bin/sh -c #(nop)  LABEL org.opencontainers.…   0B
<missing>      8 days ago      /bin/sh -c #(nop)  ARG LAUNCHPAD_BUILD_ARCH     0B
<missing>      8 days ago      /bin/sh -c #(nop)  ARG RELEASE                  0B
sra-1@debian:~/docker$ sudo docker image history my_ubuntu_nano:latest
IMAGE          CREATED          CREATED BY                                      SIZE      COMMENT
f3533d926c6c   11 minutes ago   /bin/bash                                       48.9MB
a8417def3fc3   4 weeks ago      umoci raw add-layer --image /home/buildd/roc…   12.3kB    Add rock control metadata
<missing>      4 weeks ago      umoci config --image /home/buildd/rockcraft-…   0B        Set annotations
<missing>      4 weeks ago      umoci config --image /home/buildd/rockcraft-…   0B        Set labels
<missing>      4 weeks ago      umoci config --image /home/buildd/rockcraft-…   0B        Set default PATH for bare-based rock
<missing>      4 weeks ago      umoci config --image /home/buildd/rockcraft-…   0B        Set default commands
<missing>      4 weeks ago      umoci config --image /home/buildd/rockcraft-…   0B        Set entrypoint
<missing>      4 weeks ago      umoci raw add-layer --image /home/buildd/roc…   117MB
sra-1@debian:~/docker$
```

_Чем различаются образы:_

- Из вывода `docker images` видно, что контейнер, созданный с помощью Dockerfile занимает приблизительно в два раза меньше памяти, несмотря на меньшее число утилит (только `nano`, в отличии от `nano` и `ping` у образа из Dockerfile)
- Команда `docker image history` выводит более подробную информацию с заполненными комментариями слоёв для образа, созданного через Dockerfile
- Образ, описанный в Dockerfile воспроизводим - есть чёткие последовательные инструкции, описанные в файле

Разница в размере обусловена тем, что флаг `--no-install-recommends`, указанный в `RUN` удаляет кэши списков устанавливаемых пакетов.

_Как сразу понять как был создан образ_

В комментариях указан сборщик `buildkit.dockerfile.v0` у образов, созданных через Dockerfile.

### Часть 4: Данные и сеть

**Bind mount**

`sudo docker run -d --name d2_new -v /tmp/realdir:/app ubuntu sleep infinity`

![](./assets/4-bindmount.png)

В режиме bind mount данные синхронизированы между конкретной директорией на хосте и на контейнере

**Создание и использование томов**

Создание тома: `docker volume create my_data`
Подключение к контейнеру: `sudo docker run -d --name d2_new -v my_data:/data ubuntu sleep infinity`

Флаг `-v` позволяет указать том или bind mount. Левая часть отвечает за название тома или директории bind mount внутри хоста, правая за директорию, где будут храниться данные в контейнере.

**Копирование с хоста в контейнер**

```
sra-1@debian:~/docker$ sudo docker cp from_host d2_new:/tmp/
Successfully copied 0B (transferred 1.54kB) to d2_new:/tmp/
```

Результат

```
sra-1@debian:~/docker$ sudo docker exec d2_new ls /tmp
from_host
```

**Копирование из контейнера на хост**

```
sra-1@debian:~/docker$ sudo docker exec d2_new touch /tmp/from_container
sra-1@debian:~/docker$ sudo docker cp d2_new:/tmp/from_container .
Successfully copied 0B (transferred 1.54kB) to /home/sra-1/docker/.
```

Результат

```
sra-1@debian:~/docker$ ls
Dockerfile  from_container  from_host
```

**Публикация порта**

```
sra-1@debian:~/docker$ sudo docker run -d --name web -p 8080:80 nginx
2321a79969b6b272a920f9cf788d54e76b827bd7f70f6710e1d196372c71698a
sra-1@debian:~/docker$ curl http://localhost:8080

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, nginx is successfully installed and working.
Further configuration is required for the web server, reverse proxy,
API gateway, load balancer, content cache, or other features.</p>

<p>For online documentation and support please refer to
<a href="https://nginx.org/">nginx.org</a>.<br/>
To engage with the community please visit
<a href="https://community.nginx.org/">community.nginx.org</a>.<br/>
For enterprise grade support, professional services, additional
security features and capabilities please refer to
<a href="https://f5.com/nginx">f5.com/nginx</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
sra-1@debian:~/docker$ ss -ltnp | grep 8080
LISTEN 0      4096         0.0.0.0:8080      0.0.0.0:*
LISTEN 0      4096            [::]:8080         [::]:*
```

**Создание сети и пинг подключённого контейнера**

```
sra-1@debian:~/docker$ sudo docker network create my_network
4ab60ecb20572bd47f921bd3316b697c830c81f14b6c14edbed13a3e5337324b
sra-1@debian:~/docker$ sudo docker network ls
NETWORK ID     NAME         DRIVER    SCOPE
dd15e151ecd0   bridge       bridge    local
47d20e7b10f4   host         host      local
4ab60ecb2057   my_network   bridge    local
442a23a7c012   none         null      local
sra-1@debian:~/docker$ sudo docker ps
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS                                     NAMES
2321a79969b6   nginx     "/docker-entrypoint.…"   10 minutes ago   Up 10 minutes   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   web
aedaf3a195f8   ubuntu    "sleep infinity"         23 minutes ago   Up 23 minutes                                             d2_new
43d9282adbae   ubuntu    "sleep infinity"         39 minutes ago   Up 39 minutes                                             d1
sra-1@debian:~/docker$ sudo docker run -dit --name u1 --network my_network my-ubuntu:1.0
72a73f56911197f37d6c201bb75a57fd05ee547242cb12b47692475495b77fb0
sra-1@debian:~/docker$ sudo docker run -dit --name u2 --network my_network my-ubuntu:1.0
8d7cd7d7fdbe3d1867b6bd59833e257ac136fe6d90bb1b67dec08c21842518af
sra-1@debian:~/docker$ sudo docker exec u1 ping -c 2 u2
PING u2 (172.18.0.3) 56(84) bytes of data.
64 bytes from u2.my_network (172.18.0.3): icmp_seq=1 ttl=64 time=0.139 ms
64 bytes from u2.my_network (172.18.0.3): icmp_seq=2 ttl=64 time=0.051 ms

--- u2 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 0.051/0.095/0.139/0.044 ms
```

**Вывод `docker network ls` и `docker inspect network`**

```
sra-1@debian:~/docker$ sudo docker network ls
NETWORK ID     NAME         DRIVER    SCOPE
dd15e151ecd0   bridge       bridge    local
47d20e7b10f4   host         host      local
4ab60ecb2057   my_network   bridge    local
442a23a7c012   none         null      local
sra-1@debian:~/docker$ sudo docker inspect my_network
[
    {
        "Name": "my_network",
        "Id": "4ab60ecb20572bd47f921bd3316b697c830c81f14b6c14edbed13a3e5337324b",
        "Created": "2026-12-23T09:05:01.535190198+03:00",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv4": true,
        "EnableIPv6": false,
        ...
    }
]
```

### Часть 5

**Создание и запуск контейнера базы данных**

```bash
sudo docker run -d \
  --name wp_db \
  --network wp_net \
  -v /wp/db_data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=rootpass \
  -e MYSQL_DATABASE=wordpress \
  -e MYSQL_USER=wpuser \
  -e MYSQL_PASSWORD=wppass \
  mysql:8.0

```

**Создание и запуск контейнера сайта**

```bash
sudo docker run -d \
  --name wp_web \
  --network wp_net \
  -p 8080:80 \
  -v /wp/wp_data:/var/www/html/wp-content \
  -e WORDPRESS_DB_HOST=wp_db \
  -e WORDPRESS_DB_NAME=wordpress \
  -e WORDPRESS_DB_USER=wpuser \
  -e WORDPRESS_DB_PASSWORD=wppass \
  wordpress

```

**Запущенные контейнеры и статистика логов**

```
sra-1@debian:~$ sudo docker ps
CONTAINER ID   IMAGE                         COMMAND                  CREATED          STATUS          PORTS                                     NAMES
df9cdbff47b6   wordpress:6.8-php8.3-apache   "docker-entrypoint.s…"   13 seconds ago   Up 12 seconds   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   wp_web
7e2377add8c1   mysql:8.0                     "docker-entrypoint.s…"   4 minutes ago    Up 4 minutes    3306/tcp, 33060/tcp                       wp_db
sra-1@debian:~$ sudo docker stats --no-stream
CONTAINER ID   NAME      CPU %     MEM USAGE / LIMIT     MEM %     NET I/O         BLOCK I/O        PIDS
df9cdbff47b6   wp_web    0.00%     79.75MiB / 1.928GiB   4.04%     2.93kB / 126B   138MB / 150MB    6
7e2377add8c1   wp_db     1.00%     410.6MiB / 1.928GiB   20.80%    7.77kB / 126B   71.3MB / 266MB   37
```

**Запущенный Wordpress**

![](./assets/5-wp.png)

**Запись**

![](./assets/5-record.png)

## Вопросы и задания

### 1. Чем контейнер отличается от виртуальной машины? Какие механизмы ядра Linux обеспечивают изоляцию контейнера?

- **Отличие от ВМ:** Виртуальная машина (ВМ) эмулирует аппаратное обеспечение и запускает полноценную гостевую операционную систему со своим собственным ядром поверх гипервизора. Контейнер не содержит отдельного ядра ОС — он запускается как изолированный процесс (или группа процессов) и напрямую использует ядро хостовой ОС, за счёт чего занимает меньше места и стартует за доли секунды.
- **Механизмы ядра Linux:**
  - **Namespaces (пространства имён)** — обеспечивают изоляцию видимости ресурсов: процессов (`PID`), сетевых интерфейсов (`NET`), точек монтирования (`MNT`), пользователей (`USER`), межпроцессного взаимодействия (`IPC`) и имени хоста (`UTS`).
  - **cgroups (Control Groups)** — ограничивают и учитывают потребление аппаратных ресурсов (процессорного времени CPU, оперативной памяти RAM, дискового ввода-вывода I/O) для группы процессов контейнера.
  - **UnionFS / OverlayFS** — обеспечивает многослойную файловую систему с механизмом Copy-on-Write (копирование при записи).

---

### 2. Чем образ отличается от контейнера? Что происходит с данными в контейнере при его удалении? Почему `nano` не появился в исходном образе `ubuntu`, когда вы установили его в контейнере?

- **Образ и контейнер:** Образ (Image) — это неизменяемый (read-only) шаблон, состоящий из слоёв файловой системы и метаданных для запуска приложения. Контейнер (Container) — это запущенный экземпляр образа, поверх слоёв которого добавлен тонкий верхний слой, доступный для записи (read-write).
- **Судьба данных при удалении:** Все изменения, сделанные внутри верхнего слоя контейнера, безвозвратно удаляются вместе с контейнером (`docker rm`), если они не были вынесены в тома (`volumes`) или примонтированные каталоги хоста (`bind mounts`).
- **Почему `nano` не появился в `ubuntu`:** Базовые слои образа доступны только для чтения. При установке `nano` внутри контейнера все новые файлы записались исключительно в верхний RW-слой этого конкретного контейнера, не затрагивая исходный образ `ubuntu`.

---

### 3. Что делает `docker commit` и что показывает `docker diff`? Какой слой контейнера попадает в новый образ, а что в образ не попадает?

- **`docker diff`** — показывает список всех изменённых файлов и каталогов в верхнем слое контейнера относительно исходного образа (`A` — добавлен, `C` — изменён, `D` — удалён).
- **`docker commit`** — фиксирует текущее состояние файловой системы контейнера и сохраняет его в виде нового локального образа.
- **Что попадает в образ, а что нет:** В новый образ попадает **верхний слой чтения-записи (RW-слой)** контейнера вместе со всеми нижележащими слоями исходного образа. В образ **не попадают** данные, хранящиеся в примонтированных томах (`volumes`) и каталогах хоста (`bind mounts`), а также содержимое виртуальных файловых систем (`/proc`, `/sys`, `/dev`) и запущенные в оперативной памяти процессы.

---

### 4. Чем образ, созданный через `commit`, хуже образа из `Dockerfile`? Назовите не менее трёх причин и скажите, в каких случаях `commit` всё же уместен.

**Почему `commit` хуже `Dockerfile`:**

1. **Отсутствие воспроизводимости и прозрачности:** Невозможно увидеть историю выполненных команд (`docker image history` покажет только точку входа, например `/bin/bash`), поэтому образ превращается в «чёрный ящик», который нельзя автоматически пересобрать на новой версии базового образа.
2. **Избыточный размер:** В слой попадает весь «мусор» от ручной работы (кэш пакетного менеджера `apt`, временные файлы, история команд оболочки), так как не выполняется очистка в рамках единой инструкции.
3. **Невозможность версионирования в Git:** Бинарный образ нельзя хранить в системе контроля версий и ревьюить, в отличие от текстового `Dockerfile`.

**Когда `commit` уместен:**

- Для экстренного сохранения состояния «сломанного» контейнера с целью последующей отладки и расследования инцидентов (форензики).
- Для быстрого одноразового прототипирования в локальной тестовой среде, перед тем как перенести удачные команды в `Dockerfile`.

---

### 5. Был ли контейнер MySQL доступен из внешней сети? Почему?

**Нет, не был.**

- **Причина:** Контейнер базы данных `wp_db` был подключён только к внутренней пользовательской bridge-сети `wp_net` и запускался **без публикации портов** на хост (без флага `-p 3306:3306`). Внутри сети `wp_net` к нему мог обращаться только контейнер `wp_web`, а с хостовой машины и из внешней сети порт 3306 был закрыт.

---

### 6. Почему сайт после пересоздания контейнеров в Блоке Б остался доступным и с теми же данными?

Потому что все постоянные данные были вынесены за пределы эфемерного слоя контейнеров на файловую систему хоста с помощью **bind mounts** (`-v`):

- Файлы базы данных MySQL (записи, пользователи, настройки) хранились на хосте в каталоге `/wp/db_data` (примонтированном в `/var/lib/mysql`).
- Медиафайлы, темы и плагины WordPress хранились на хосте в `/wp/wp_data` (примонтированном в `/var/www/html/wp-content`).

При удалении старых контейнеров эти каталоги на хосте не удалились, а новые контейнеры подключились к ним заново.

---

### 7. Как в Docker автоматически запускать контейнеры при старте системы без `docker-compose`?

С помощью флага политик перезапуска **`--restart`** при создании контейнера (`docker run`) или обновлении существующего (`docker update`):

- `--restart always` — всегда перезапускать контейнер при его остановке или при запуске службы Docker (после перезагрузки ВМ).
- `--restart unless-stopped` — перезапускать контейнер всегда, за исключением случаев, когда он был остановлен администратором вручную (`docker stop`).

---

### 8. Как поставить конкретную версию образа и почему тег `latest` нежелателен в учебных и производственных конфигурациях?

- **Как указать версию:** Дописать конкретный тег через двоеточие после имени образа, например: `ubuntu:24.04`, `mysql:8.0.36`, `nginx:1.27-alpine`.
- **Почему тег `latest` нежелателен:** Тег `latest` является плавающим и указывает на последнюю собранную версию. При повторном скачивании или развёртывании на другой машине под этим тегом может загрузиться новая мажорная версия ПО с несовместимыми изменениями (breaking changes), что нарушит воспроизводимость стенда и может сломать работу приложения.

---

### 9. Как в Linux посмотреть строку запуска процесса (команду и её ключи), в том числе процесса контейнера?

- Через псевдофайловую систему `/proc`, зная PID процесса на хосте (найти PID контейнера можно через `docker inspect -f '{{.State.Pid}}' <имя>`):
  ```bash
  tr '\0' ' ' < /proc/<PID>/cmdline; echo
  ```
- Либо с помощью утилит просмотра процессов:
  ```bash
  ps -fp <PID>
  # или для всех процессов на хосте:
  ps -ef | grep <имя_процесса>
  ```

---

### 10. В чём преимущество передачи параметров через файл (`--env-file`) по сравнению с ключами `-e` в командной строке?

1. **Безопасность:** Аргументы командной строки (`-e MYSQL_PASSWORD=...`) сохраняются в истории оболочки (`~/.bash_history`) и видны всем пользователям системы в списке процессов (`ps aux` или `/proc/<PID>/cmdline`). Файл `.env` можно защитить правами доступа (`chmod 600`) и исключить из репозитория через `.gitignore`.
2. **Удобство и читаемость:** При большом количестве переменных команда `docker run` не превращается в громоздкую строку, а конфигурацию легко редактировать и переиспользовать между разными контейнерами.

---

### 11. Чем опасна команда `docker rm -f $(docker ps -aq)`? Зачем в однострочнике нужен запрос подтверждения и что происходит с данными в bind mount после такой очистки?

- **В чём опасность:** Команда без предупреждения принудительно (`-f`, сигналом `SIGKILL`) останавливает и удаляет **абсолютно все** контейнеры на хосте (как работающие, так и остановленные), включая чужие или важные сервисные контейнеры, что приводит к мгновенной потере всех данных в их внутренних RW-слоях.
- **Зачем нужен запрос подтверждения:** Защита от случайного запуска (например, по стрелке «вверх» в истории терминала) и выполнения команды не на том сервере.
- **Что происходит с данными в bind mount:** Данные в примонтированных каталогах хоста (`bind mount`) **полностью сохраняются**, так как они принадлежат файловой системе хоста и не удаляются при удалении контейнера.

---

### 12. Как ваш скрипт определяет, что Docker установлен и работает? Что покажет скрипт, если служба остановлена?

- **Как определяет:**
  1. Проверяет наличие исполняемого файла клиента Docker в системе с помощью `command -v docker` (или `which docker`).
  2. Проверяет доступность и активность фоновой службы (демона) с помощью `systemctl is-active docker` или тестового запроса к сокету демона (`docker info >/dev/null 2>&1`).
- **Что покажет при остановленной службе:** Команда `command -v docker` вернёт успех (пакет установлен), но проверка статуса службы (`systemctl is-active docker` вернёт `inactive`, а `docker info` завершится с ошибкой подключения к `unix:///var/run/docker.sock`), поэтому скрипт выведет сообщение о том, что **Docker установлен, но служба (демон) не запущена**.
