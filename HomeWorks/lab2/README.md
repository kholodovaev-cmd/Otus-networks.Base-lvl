#  Просмотр таблицы MAC-адресов коммутатора 

### 	Таблица адресации

|   Устройство     |   Интерфейс    |         IP-адрес         |    Маска подсети    | 
|-----------------:|:---------------|-------------------------:|:--------------------|
| S1               | VLAN 1         | 192.168.1.11             | 255.255.255.0       | 
| S2               | VLAN 1         | 192.168.1.12             | 255.255.255.0       | 
| PC-A             | NIC            | 192.168.1.1              | 255.255.255.0       | 
| PC-B             | NIC            | 192.168.1.2              | 255.255.255.0       |

## 	Цели
### Часть 1. Создание и настройка сети
**Шаг 1. Подключите сеть в соответствии с топологией.**

![](lab2_1.png)

**Шаг 2. Настройте узлы ПК.**

**Шаг 3. Выполните инициализацию и перезагрузку коммутаторов.**

**Шаг 4. Настройте базовые параметры каждого коммутатора.**

a.	Настройте имена устройств в соответствии с топологией.

b.	Настройте IP-адреса, как указано в таблице адресации.

*Настройка ip адреса на коммутаторе S1:*

```
Switch> enable
Switch# configure terminal
Switch(config)# interface vlan 1
Switch(config-if)# ip address 192.168.1.11 255.255.255.0
Switch(config-if)# no shutdown
Switch(config-if)# exit
Switch(config)# end
Switch# copy running-config startup-config
```

*Настройка ip адреса на коммутаторе S2:*


![](lab2_2.png)

c.	Назначьте cisco в качестве паролей консоли и VTY.
```
Switch> enable
Switch# configure terminal

Switch(config)# line console 0
Switch(config-line)# password cisco
Switch(config-line)# login
Switch(config-line)# exit

Switch(config)# line vty 0 4
Switch(config-line)# password cisco
Switch(config-line)# login
Switch(config-line)# exit

Switch(config)# end
Switch# copy running-config startup-config
```

d.	Назначьте class в качестве пароля доступа к привилегированному режиму EXEC.
```
Switch> enable
Switch# configure terminal

Switch(config)# enable secret class

Switch(config)# end
Switch# copy running-config startup-config
```

### Часть 2. Изучение таблицы МАС-адресов коммутатора
**Шаг 1. Запишите МАС-адреса сетевых устройств.**

a.	Откройте командную строку на PC-A и PC-B и введите команду ipconfig /all.


**Вопрос:**

Назовите физические адреса адаптера Ethernet.

![](lab2_3.png)

MAC-адрес компьютера PC-A: 000D.BD8E.C647

![](lab2_4.png)

MAC-адрес компьютера PC-B: 000D.BD27.8466

b.	Подключитесь к коммутаторам S1 и S2 через консоль и введите команду show interface F0/1 на каждом коммутаторе.

**Вопросы:**

Назовите адреса оборудования во второй строке выходных данных команды (или зашитый адрес — bia).

![](lab2_5.png)

МАС-адрес коммутатора S1 Fast Ethernet 0/1: 000d.bdb4.c901

![](lab2_6.png)

МАС-адрес коммутатора S2 Fast Ethernet 0/1: 0060.703a.ec01

**Шаг 2. Просмотрите таблицу МАС-адресов коммутатора.**

*На этом моменте я углядела, что до сих пор не переименовала коммутаторы.*
```
Switch> enable
Switch# configure terminal
Switch(config)# hostname s1
s1(config)# end
s1# copy running-config startup-config
```

*C s2 было проделано то же самое*

a.	Подключитесь к коммутатору S2 через консоль и войдите в привилегированный режим EXEC.

b.	В привилегированном режиме EXEC введите команду show mac address-table и нажмите клавишу ввода.

S2# show mac address-table

![](lab2_7.png)

По данным из таблицы MAC-адресов коммутатора s2:

MAC-адрес в таблице: 000d.bdb4.c901
 (VLAN 1, тип DYNAMIC).

Сопоставленный порт: Fa0/1 (FastEthernet0/1) коммутатора s2.

Принадлежность устройства: этот MAC-адрес принадлежит интерфейсу FastEthernet0/1 коммутатора s1 (что понятно из наших предыдущих записей)

Используя только вывод show mac address-table, определить конкретное имя устройства (например, s1, PC1) или его тип напрямую невозможно. Эта команда показывает лишь соответствие MAC-адрес → VLAN → порт → тип записи (DYNAMIC/STATIC).

Нет, это решение не будет работать в любой ситуации.

**Шаг 3. Очистите таблицу МАС-адресов коммутатора S2 и снова отобразите таблицу МАС-адресов.**

a.	В привилегированном режиме EXEC введите команду clear mac address-table dynamic и нажмите клавишу Enter.

S2# clear mac address-table dynamic

b.	Снова быстро введите команду show mac address-table.

**Вопросы:**

Указаны ли в таблице МАС-адресов адреса для VLAN 1? Указаны ли другие МАС-адреса?

![](lab2_8.png)

*Таблица пустая*

Через 10 секунд введите команду show mac address-table и нажмите клавишу ввода. Появились ли в таблице МАС-адресов новые адреса?

![](lab2_9.png)

*Новые не появились, появился(вернулся) адрес коммутатора S1*

