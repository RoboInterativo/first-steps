# Урок 4. Docker
## Перед заданием
В этом задание мы научимся работать с контейнерами и для начала проделаем это локально на своей машине
Потом мы поговорим как Установить приложение python в контейнере

Для Django Есть [зеркало документации](https://django.readthedocs.su/) , официальная страница не доступна из РФ

## Установка docker
### Установка Linux
Докер был придуман для Линукс установить просто

[Ссылка на инструкцию](https://docs.docker.com/engine/install/ubuntu/)

Создаем файл установки install.sh

```bash
nano install.sh
```
Вставляем следующие комманды


```bash
#install.sh
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Для сохранения в nano Нажимаем `CTRL+O` , `ENTER`, `CTRL+X`

Запускаем

```
bash install.sh
```

Проверка
```
docker ps
```


### Windows 10,11
Что делать если у вас **Windows**

Для вас единственный способ это установить **WSL** . Начиная с  windows 10 появилась **Windows Subsystem for Linux**, которая позволяет запустить на **windows** любую **linux** программу.'

Что из себя представляет эта возможность. По сути это виртуализация, используется гипервизор. Но **Microsoft** приводит аргументы то что **WSL** требует значительно меньще ресурсов, чем тот же *8VirtualBox.**

Что нужно сделать. По сути подойдут все те же рекомендации что и для установки **VirtualBox**. Желательно поддержка аппаратной виртуализации. Нужно включить ее в **BIOS**

1. - Проверьте включена ли виртуализации используя
    ```PowerShell
      Systeminfo.exe
    ```
    ![параметры гипервизора](images/task3/ansible-win10-007.png)
1. (Обычно не требуется) - Убедитесь что у вас не тормозит дисковая подсистема
  Если загрузка на нее 100% и не снижается. То значит вам нужно сменить стандартные *драйвера SATA AHCI* на родные. Без этого я не смог даже запустить установку **WSL**.
1. включить подсистему Windows для Linux
    Если все нормально то идем дальше. Необходимо запустить **PowerShell** c правами администратора. И включим подсистему Windows для Linux
    ```PowerShell
    dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
    ```
    ![параметры](images/task3/ansible-win10-008.png)
    Далее перезагрузим систему для того чтобы обновление установилось.
1. Скачивание пакета обновления ядра Linux
  Скачайте пакет последней версии:
  [Пакет обновления ядра Linux в WSL 2 для 64-разрядных компьютеров](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)
  Запустите пакет обновления, скачанный на предыдущем этапе. (Для запуска щелкните дважды. Появится запрос на повышение уровня разрешений. Нажмите кнопку "Да", чтобы утвердить эту установку.)
1. Выбор WSL 2 в качестве версии по умолчанию
    Запустите в PowerShell c справами админа
    ```PowerShell
    wsl --set-default-version 2
    ```
1. Установка в качестве репозитария  Ubuntu 22.04
    ```PowerShell
    wsl --install -d Ubuntu-22.04
    ```
    ![параметры](images/task3/ansible-win10-010.png)
    При установке понадобится указать логин для linux и пароль
    ![параметры](images/task3/ansible-win10-013.png)
1. Установка пакетов в wsl
    Далее в power shell можно набирать
    ```
     wsl
     ```
     и будет открываться командная строка линукс.
     В принципе далее можно воспользоваться  командами для Ubuntu из этой инструкции [Установка в Линукс](#linux)

## Основы docker
### Запуск простого контейнера
Давайте запустим простой контейнер nginx

```bash
sudo docker run --name nginx --rm -p 80:80 -itd nginx
```
Пройдемся по ключам

* --rm означает удалить контейер после остановки
* --name nginx назначить контейнеру имя, по умолчанию имя случайное
* --p 80:80 Прокнить порт 80 наружу, внутрь контейенера  порт 80


Проверка контейнера
```
sudo docker ps
```
Получим такую строку
```bash
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS         PORTS                                 NAMES
99be17ae1d3d   nginx     "/docker-entrypoint.…"   11 seconds ago   Up 9 seconds   0.0.0.0:80->80/tcp, [::]:80->80/tcp   nginx
```
Как видно 0.0.0.0:80->80 вебсервер доступен во внешнюю сеть
Если мы запускаем локально, то можно в браузере открыть http://localhost

```bash
docker inspect nginx |jq .[0].NetworkSettings
```

Весь вывод не буду приводить если интнересно []
но тут можем увидеть
```json
{
  "Bridge": "",
  "SandboxID": "6117be19e11dbd509948b078ccd1217b8d0a8c30655671c9f89cc4ef1c69ac63",
  "SandboxKey": "/var/run/docker/netns/6117be19e11d",
  "Ports": {
    "80/tcp": [
      {
        "HostIp": "0.0.0.0",
        "HostPort": "80"
      },
      {
        "HostIp": "::",
        "HostPort": "80"
      }
    ]
  },
  "HairpinMode": false,
  "LinkLocalIPv6Address": "",
  "LinkLocalIPv6PrefixLen": 0,
  "SecondaryIPAddresses": null,
  "SecondaryIPv6Addresses": null,
  "EndpointID": "a39b1d9eab88eda5d744d44670513f5476650fe51489f21b72e4f77247b2ef1d",
  "Gateway": "172.17.0.1",
  "GlobalIPv6Address": "",
  "GlobalIPv6PrefixLen": 0,
  "IPAddress": "172.17.0.2",
  "IPPrefixLen": 16,
  "IPv6Gateway": "",
  "MacAddress": "7a:c4:67:88:33:4c",
  "Networks": {
    "bridge": {
      "IPAMConfig": null,
      "Links": null,
      "Aliases": null,
      "MacAddress": "7a:c4:67:88:33:4c",
      "DriverOpts": null,
      "GwPriority": 0,
      "NetworkID": "ae5956b60c698eb118142ab48c6483603dcfd8904078373583c19eab8273be90",
      "EndpointID": "a39b1d9eab88eda5d744d44670513f5476650fe51489f21b72e4f77247b2ef1d",
      "Gateway": "172.17.0.1",
      "IPAddress": "172.17.0.2",
      "IPPrefixLen": 16,
      "IPv6Gateway": "",
      "GlobalIPv6Address": "",
      "GlobalIPv6PrefixLen": 0,
      "DNSNames": null
    }
  }
}

```
Реальный адрес контейнера "172.17.0.2" и шлюз "172.17.0.1"

Что дает нам понимание о том что docker создает изолированную сеть.



Давайте теперь попробуем остановить контейнер

```bash
sudo docker stop nginx
```

### Запуск  контейнера c томом
Давайте создадим файл docker-compose.yml

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:18-alpine
    restart: always
    environment:
      POSTGRES_USER: student
      POSTGRES_PASSWORD: student123
      POSTGRES_DB: ggsel
    volumes:
      - pgdatanew2:/var/lib/postgresql
      - ./sql_scripts:/docker-entrypoint-initdb.d
    ports:
      - "5432:5432"
volumes:
  pgdatanew2:
```
Для создания контейнера из этого файла наберем

```bash
sudo docker compose up -d
```
Восстановим базу данных
```bash
git clone https://github.com/pthom/northwind_psql.git nw
sudo docker exec -i app-postgres-1  psql -U student -d ggsel < ./nw/northwind.sql
```
Скрипты есть в папке docker https://github.com/RoboInterativo/first-steps

Для работы с базой данных можно установить dbeaver http://wiki.robointerativo.org/dbeaver.zip

Настроить на нашу базу

![Рисунок 1](images/task4/fig1.png)

[Примеры запросов к базе есть тут](dataanalyst.theory.md)


## Приложения
### Весь вывод docker inspect
```json
[
    {
        "Id": "1b87185327d212bc984ef914cab7a7089680166f1f5b15cb8d76552f693fee89",
        "Created": "2026-11-30T00:42:13.021227121Z",
        "Path": "/docker-entrypoint.sh",
        "Args": [
            "nginx",
            "-g",
            "daemon off;"
        ],
        "State": {
            "Status": "running",
            "Running": true,
            "Paused": false,
            "Restarting": false,
            "OOMKilled": false,
            "Dead": false,
            "Pid": 110834,
            "ExitCode": 0,
            "Error": "",
            "StartedAt": "2026-11-30T00:42:14.309778954Z",
            "FinishedAt": "0001-01-01T00:00:00Z"
        },
        "Image": "sha256:14fb90841494b84ec6f9ea2de7562ae28ccdb6e74c660d48f7b565c389ffe590",
        "ResolvConfPath": "/var/lib/docker/containers/1b87185327d212bc984ef914cab7a7089680166f1f5b15cb8d76552f693fee89/resolv.conf",
        "HostnamePath": "/var/lib/docker/containers/1b87185327d212bc984ef914cab7a7089680166f1f5b15cb8d76552f693fee89/hostname",
        "HostsPath": "/var/lib/docker/containers/1b87185327d212bc984ef914cab7a7089680166f1f5b15cb8d76552f693fee89/hosts",
        "LogPath": "/var/lib/docker/containers/1b87185327d212bc984ef914cab7a7089680166f1f5b15cb8d76552f693fee89/1b87185327d212bc984ef914cab7a7089680166f1f5b15cb8d76552f693fee89-json.log",
        "Name": "/nginx",
        "RestartCount": 0,
        "Driver": "overlay2",
        "Platform": "linux",
        "MountLabel": "",
        "ProcessLabel": "",
        "AppArmo"172.17.0.1",rProfile": "docker-default",
        "ExecIDs": null,
        "HostConfig": {
            "Binds": null,
            "ContainerIDFile": "",
            "LogConfig": {
                "Type": "json-file",
                "Config": {}
            },
            "NetworkMode": "bridge",
            "PortBindings": {
                "80/tcp": [
                    {
                        "HostIp": "",
                        "HostPort": "80"
                    }
                ]
            },
            "RestartPolicy": {
                "Name": "no",
                "MaximumRetryCount": 0
            },
            "AutoRemove": true,
            "VolumeDriver": "",
            "VolumesFrom": null,
            "ConsoleSize": [
                24,
                166
            ],
            "CapAdd": null,
            "CapDrop": null,
            "CgroupnsMode": "host",
            "Dns": [],
            "DnsOptions": [],
            "DnsSearch": [],
            "ExtraHosts": null,
            "GroupAdd": null,
            "IpcMode": "private",
            "Cgroup": "",
            "Links": null,
            "OomScoreAdj": 0,
            "PidMode": "",
            "Privileged": false,
            "PublishAllPorts": false,
            "ReadonlyRootfs": false,
            "SecurityOpt": null,
            "UTSMode": "",
            "UsernsMode": "",
            "ShmSize": 67108864,
            "Runtime": "runc",
            "Isolation": "",
            "CpuShares": 0,
            "Memory": 0,
            "NanoCpus": 0,
            "CgroupParent": "",
            "BlkioWeight": 0,
            "BlkioWeightDevice": [],
            "BlkioDeviceReadBps": [],
            "BlkioDeviceWriteBps": [],
            "BlkioDeviceReadIOps": [],
            "BlkioDeviceWriteIOps": [],
            "CpuPeriod": 0,
            "CpuQuota": 0,
            "CpuRealtimePeriod": 0,
            "CpuRealtimeRuntime": 0,
            "CpusetCpus": "",
            "CpusetMems": "",
            "Devices": [],
            "DeviceCgroupRules": null,
            "DeviceRequests": null,
            "MemoryReservation": 0,
            "MemorySwap": 0,
            "MemorySwappiness": null,
            "OomKillDisable": false,
            "PidsLimit": null,
            "Ulimits": [],
            "CpuCount": 0,
            "CpuPercent": 0,
            "IOMaximumIOps": 0,
            "IOMaximumBandwidth": 0,
            "MaskedPaths": [
                "/proc/asound",
                "/proc/acpi",
                "/proc/interrupts",
                "/proc/kcore",
                "/proc/keys",
                "/proc/latency_stats",
                "/proc/timer_list",
                "/proc/timer_stats",
                "/proc/sched_debug",
                "/proc/scsi",
                "/sys/firmware",
                "/sys/devices/virtual/powercap",
                "/sys/devices/system/cpu/cpu0/thermal_throttle",
                "/sys/devices/system/cpu/cpu1/thermal_throttle",
                "/sys/devices/system/cpu/cpu2/thermal_throttle",
                "/sys/devices/system/cpu/cpu3/thermal_throttle"
            ],
            "ReadonlyPaths": [
                "/proc/bus",
                "/proc/fs",
                "/proc/irq",
                "/proc/sys",
                "/proc/sysrq-trigger"
            ]
        },
        "GraphDriver": {
            "Data": {
                "ID": "1b87185327d212bc984ef914cab7a7089680166f1f5b15cb8d76552f693fee89",
                "LowerDir": "/var/lib/docker/overlay2/55b8be420b2421d555abf34fdadf0009905f41cb34b11f4200647b82992a43fe-init/diff:/var/lib/docker/overlay2/9c84aa726eee87bfe66447a532dc98ae46a624767ec3cefac541e1fc460478a0/diff:/var/lib/docker/overlay2/45c12f5197a1888d26cf7335acfb8bb48967f2dd086f8fbca19c5d5c7d039cd4/diff:/var/lib/docker/overlay2/6ed25a5afd4b9b23675341394e64f018fd8fe062ecb0b5c1794798eacde13543/diff:/var/lib/docker/overlay2/55978922d5282ab48e81b8f615fcca05e526164c36dbfeaf074f8cbd60f36fbc/diff:/var/lib/docker/overlay2/f0f857264e51d4b3b65114693d3e27844e0a35e0228e053c54c262f444839c6a/diff:/var/lib/docker/overlay2/8921c0b0382bf58d0e8fccf19b2e7d1bde0b81cc5ad3f03a22987d7276e42237/diff:/var/lib/docker/overlay2/90bb2b9d1fdd4cc2638d1a12102c71bc428223d7a21416b52f3353ac23b7943a/diff",
                "MergedDir": "/var/lib/docker/overlay2/55b8be420b2421d555abf34fdadf0009905f41cb34b11f4200647b82992a43fe/merged",
                "UpperDir": "/var/lib/docker/overlay2/55b8be420b2421d555abf34fdadf0009905f41cb34b11f4200647b82992a43fe/diff",
                "WorkDir": "/var/lib/docker/overlay2/55b8be420b2421d555abf34fdadf0009905f41cb34b11f4200647b82992a43fe/work"
            },
            "Name": "overlay2"
        },
        "Mounts": [],
        "Config": {
            "Hostname": "1b87185327d2",
            "Domainname": "",
            "User": "",
            "AttachStdin": false,
            "AttachStdout": false,
            "AttachStderr": false,
            "ExposedPorts": {
                "80/tcp": {}
            },
            "Tty": true,
            "OpenStdin": true,
            "StdinOnce": false,
            "Env": [
                "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                "NGINX_VERSION=1.31.9",
                "NJS_VERSION=1.0.2",
                "NJS_RELEASE=1~trixie",
                "ACME_VERSION=0.4.2",
                "PKG_RELEASE=1~trixie",
                "DYNPKG_RELEASE=1~trixie"
            ],
            "Cmd": [
                "nginx",
                "-g",
                "daemon off;"
            ],
            "Image": "nginx",
            "Volumes": null,
            "WorkingDir": "",
            "Entrypoint": [
                "/docker-entrypoint.sh"
            ],
            "OnBuild": null,
            "Labels": {
                "maintainer": "NGINX Docker Maintainers <docker-maint@nginx.com>"
            },
            "StopSignal": "SIGQUIT"
        },
        "NetworkSettings": {
            "Bridge": "",
            "SandboxID": "6117be19e11dbd509948b078ccd1217b8d0a8c30655671c9f89cc4ef1c69ac63",
            "SandboxKey": "/var/run/docker/netns/6117be19e11d",
            "Ports": {
                "80/tcp": [
                    {
                        "HostIp": "0.0.0.0",
                        "HostPort": "80"
                    },
                    {
                        "HostIp": "::",
                        "HostPort": "80"
                    }
                ]
            },
            "HairpinMode": false,
            "LinkLocalIPv6Address": "",
            "LinkLocalIPv6PrefixLen": 0,
            "SecondaryIPAddresses": null,
            "SecondaryIPv6Addresses": null,
            "EndpointID": "a39b1d9eab88eda5d744d44670513f5476650fe51489f21b72e4f77247b2ef1d",
            "Gateway": "172.17.0.1",
            "GlobalIPv6Address": "",
            "GlobalIPv6PrefixLen": 0,
            "IPAddress": "172.17.0.2",
            "IPPrefixLen": 16,
            "IPv6Gateway": "",
            "MacAddress": "7a:c4:67:88:33:4c",
            "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "MacAddress": "7a:c4:67:88:33:4c",
                    "DriverOpts": null,
                    "GwPriority": 0,
                    "NetworkID": "ae5956b60c698eb118142ab48c6483603dcfd8904078373583c19eab8273be90",
                    "EndpointID": "a39b1d9eab88eda5d744d44670513f5476650fe51489f21b72e4f77247b2ef1d",
                    "Gateway": "172.17.0.1",
                    "IPAddress": "172.17.0.2",
                    "IPPrefixLen": 16,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "DNSNames": null
                }
            }
        }
    }
]
```
