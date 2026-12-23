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
