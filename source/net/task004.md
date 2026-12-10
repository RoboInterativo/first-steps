# Лабы по ModBus

## Задание 1  
Производитель комплексного прибора, измеряющего параметры окружающей среды
— температуру воздуха, атмосферное давление, относительную влажность, скорость
ветра, — предоставил данные для связи с этим устройством по Modbus TCP:  


|  |             |
|-------------|-------------|
|температура | 30005 |
|давление | 30006 |  
|влажность | 30007 |  
|скорость ветра | 30008 |  

Инженеру АСУ ТП в программе **MasterOPC Universal Modbus Server** необходимо
создать новый рабочий проект с конфигурацией, позволяющей установить связь с
двумя экземплярами виртуальной модели этого прибора с указанными ниже параметрами.
Получите данные о температуре, давлении и проч. с каждого из приборов:  


| Экземпляр 1 |             |
|-------------|-------------|
|Протокол     |  Modbus TCP |  
|Slave ID     |  7          |
|Port         |504          |


| Экземпляр 2 |          |
|------------|-------------|
|Протокол | Modbus TCP |
|Slave ID | 8 |
|Port |505 |

Для проверки работоспособности этой конфигурации необходимо запустить два экземпляра программы Modbus Slave, в каждом из которых необходимо создать виртуальное устройство с указанными выше параметрами. Присвойте им следующие значения (единицы измерения не вносятся в конфигурацию, они даны для пояснения):


| Экземпляр 1 |             |
|-------------|-------------|
|температура | 18 (градусов)|
|давление |99 (кПа) |
|влажность | 60 (%) |
|скорость ветра | 2 (м/с)|  

| Экземпляр 2 |             |
|-------------|-------------|  
|температура | 22 (градуса) |  
|давление | 101 (кПа) |  
|влажность | 80 (%) |  
|скорость ветра | 4 (м/с) |

Убедитесь в работоспособности схемы «Сервер OPC — два экземпляра виртуальных приборов», произведя их соединение (для сервера — выбором команды «Старт», для каждого из экземпляров Modbus Slave — переводом в статус Connected) и проверив идентичность отправляемых и получаемых данных.  
### Настраивам MasterOPC Universal Modbus Server
Чтобы создать подключение к стороннему устройству, добавим новый коммуникационный узел:
Обращаю внимание на то что для нас потребуется 2 узла, указываем порт который указан в условии.

Добавим устройство MODBUS. В качестве устройста будет программ ModBus Slave. Но программа может взаимодействовать и с реальным устройством.

Для устройства адрес 07 и 08 Это номер slave_id, На реальной шине можно держать несколько усройств. У нас 2 устройста на разных портах в силу ограничений симуляции на одном ПК


![Топология GNS3](images/task4/fig00.png)
Посмотрим на рисунки настроек
![Топология GNS3](images/task4/fig01.png)
![Топология GNS3](images/task4/fig04.png)
![Топология GNS3](images/task4/fig02.png)
![Топология GNS3](images/task4/fig04.png)

Настройка тегов

![Топология GNS3](images/task4/fig05.png)

Адреса у нас относительные 04 , это адрес смещения
А реальный адрес для InputRegisters 30000 + смещение +1 и соответствует заданию 30005
### Настройка ModBus Slave

![Топология GNS3](images/task4/fig06.png)

Для наших устройств насройки будут идентичны но отличается номером SlaveId

### Запуск Симуляции

Вначале в ModBus Slave установим соединение на портах 504 и 505

![Топология GNS3](images/task4/fig09.png)

Затем запустить ModOps Server

![Топология GNS3](images/task4/fig08.png)

На этой картинке видно как идет обмен данными и установлено соединение

![Топология GNS3](images/task4/fig07.png)


## Задание 2
Внесите изменения в рабочий проект **MasterOPC Universal Modbus Server** из задания 1, сделав теги температуры каждого из приборов архивируемыми.  

При помощи программы **Matrikon OPC Explorer** произведите подключение к доступному серверу **OPC DA**, выведя значения всех тегов.  

**Matrikon OPC Explorer ** Может подключатся к OPS server


Спустя 5 минут при помощи программы **Matrikon OPC HDA Explorer** произведите подключение к доступному серверу OPC HDA, выведя значения тегов температуры с обоих приборов за последние 5 минут.  
### Необходимый софт
Ссылки на оригинальные сайты
[Modbus Slave Install 64bit](https://www.modbustools.com/download/ModbusSlaveSetup64Bit.exe),  
[Modbus Slave Install 32bit](https://www.modbustools.com/download/ModbusSlaveSetup32Bit.exe),  
[MasterOPC Universal Modbus Server](https://insat.ru/products/Universal_MasterOPC/MODBUS_OPC_SERVER_32TAGS.ZIP),  
[Matrikon OPC Explorer](https://www.matrikonopc.com/portal/downloads/product_software/MatrikonOPCExplorer.exe) (требуется предварительная регистрация),  
[Matrikon OPC HDA Explorer](https://www.matrikonopc.com/portal/downloads/product_software/MatrikonOPCHDAExplorer.exe) (требуется предварительная регистрация),  
[UaExpert](https://www.unified-automation.com/fileadmin/files/client/uaexpert-bin-win32-x86-vs2008sp1-v1.6.3-448.zip) (требуется предварительная регистрация).  
[Инструкция по работе с программами Modbus Slave, MasterOPC Universal Modbus Server, Matrikon OPC Explorer, UaExpert](https://u.netology.ru/backend/uploads/lms/content_assets/file/5630/%D0%98%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%86%D0%B8%D1%8F_%D0%BF%D0%BE_%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B5_%D1%81_%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B0%D0%BC%D0%B8_Modbus_Slave__MasterOPC___Matrikon_OPC__HDA__Explorer__UaExpert.pptx)[Как работать с файлом](https://l.netology.ru/instruktsiya-po-materialami-dlya-obucheniya).  

Альтернативные ссылки
[Modbus Slave Install 64bit](https://www.modbustools.com/download/ModbusSlaveSetup64Bit.exe),
[Modbus Slave Install 32bit](https://www.modbustools.com/download/ModbusSlaveSetup32Bit.exe),  
[MasterOPC Universal Modbus Server](https://insat.ru/products/Universal_MasterOPC/MODBUS_OPC_SERVER_32TAGS.ZIP),  
[Matrikon OPC Explorer](https://www.matrikonopc.com/portal/downloads/product_software/MatrikonOPCExplorer.exe) (требуется предварительная регистрация),  
[Matrikon OPC HDA Explorer](https://www.matrikonopc.com/portal/downloads/product_software/MatrikonOPCHDAExplorer.exe) (требуется предварительная регистрация),  
[UaExpert](https://www.unified-automation.com/fileadmin/files/client/uaexpert-bin-win32-x86-vs2008sp1-v1.6.3-448.zip) (требуется предварительная регистрация).


Все перечисленные программы — это инструменты для работы с промышленными протоколами и OPC-технологиями: **Modbus Slave** симулирует подчиненное устройство (сервер), позволяя создавать виртуальные регистры для проверки связи, MasterOPC Universal Modbus Server выступает в роли OPC-сервера, который опрашивает **Modbus-устройства** и преобразует их данные в теги для клиентов, **Matrikon OPC Explorer** и **OPC HDA Explorer** служат для просмотра и анализа текущих данных (**DA**) и исторических данных (**HDA**) с **OPC-серверов**, а **UaExpert** — это универсальный клиент для тестирования и навигации по адресному пространству **OPC UA серверов**, что делает этот набор типичным для лабораторных работ по *АСУ ТП* и промышленной автоматизации.

### Matrikon OPC Explorer
Произведём подключение **Matrikon OPC Explorer** к серверу **OPC DA**, выбрав опцию Connect:
![Топология GNS3](images/task4/fig10.png)
Добавим теги с узлов 1 и 2
![Топология GNS3](images/task4/fig11.png)
При запущеном соединении slave 1 и 2 видим какие данные в регистрах устройств
![Топология GNS3](images/task4/fig12.png)
![Топология GNS3](images/task4/fig13.png)
### Matrikon OPC HDA Explorer
Нужно сменить настройки OPC server и сделать данные историческими
![Топология GNS3](images/task4/fig15.png)

Выберем также все теги
![Топология GNS3](images/task4/fig16.png)

Вот запущенная симуляции и видны исторические значения все датчиков
![Топология GNS3](images/task4/fig17.png)
