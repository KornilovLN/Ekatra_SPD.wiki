__## Установка и настройка open-iSCSI

- [Инструкция по установке](instruction_setup)
- [Назад к оглавлению](Home)

iSCSI (Internet Small Computer System Interface, малый компьютерный системный интернет интерфейс) – это протокол, который разрешает передавать SCSI команды по сети.
<br>Обычно iSCSI реализуется для сетевых дисковых массивов (Storage Area Network – SAN), чтобы позволять серверам иметь доступ к большим объемам дискового пространства.

Протокол iSCSI считает клиентов инициаторами, а iSCSI сервера – целью.
Сервер Debian может быть настроен как в качестве iSCSI инициатора, так и в качестве целевого объекта (сервером).

Это руководство описывает команды и опции настройки по установке iSCSI инициатора.
В данном случае iSCSI сервером является дисковый массив.
Для установки пакета open-iscsi необходимы root-права.

В строке терминала ввести следующее:
```
>su –
>[ввести пароль пользователя root]
>apt install iscsi
>[подтвердить установку нажав “Y”]
```

Для автоматического подключения к дисковому массиву во время рестарта системы в последующем необходимо отредактировать файл /etc/iscsi/iscsid.conf.

В строке терминала ввести следующее:
```
>su –
>[ввести пароль пользователя root]
>nano /etc/iscsi/iscsid.conf
```

Необходимо убрать решетку в начале следующих строк:
<br>#node.startup = automatic

Во время первого подключения дискового массива необходимо выполнить обзор устройств, которые могут быть присоединены к системе.

Такая команда имеет вид:
```
>sudo iscsiadm –m discovery –t st –p 10.0.0.74
```
Ответ от целевого объекта имеет вид:

<br> 10.0.0.73:3260,1 iqn.1986-03.com.hp:storage.p2000g3.1251193bd1
<br> 10.0.0.77:3260,2 iqn.1986-03.com.hp:storage.p2000g3.1251193bd1
<br> 10.0.0.74:3260,3 iqn.1986-03.com.hp:storage.p2000g3.1251193bd1
<br> 10.0.0.78:3260,4 iqn.1986-03.com.hp:storage.p2000g3.1251193bd1
<br> 10.0.0.75:3260,5 iqn.1986-03.com.hp:storage.p2000g3.1251193bd1
<br> 10.0.0.79:3260,6 iqn.1986-03.com.hp:storage.p2000g3.1251193bd1
<br> 10.0.0.76:3260,7 iqn.1986-03.com.hp:storage.p2000g3.1251193bd1
<br> 10.0.0.80:3260,8 iqn.1986-03.com.hp:storage.p2000g3.1251193bd1

Далее необходимо выполнить соединение с iSCSI сервером.
<br>В строке терминала ввести следующее:
```
>iscsiadm -m node -l -T iqn.1986-03.com.hp:storage.p2000g3.1251193bd
```
Ответ от целевого объекта имеет вид:
<br>Logging in to [iface: default, target: iqn.1986-03.com.hp:storage.p2000g3.1251193bd1, portal:10.0.0.80,3260] (multiple)
<br>Logging in to [iface: default, target: iqn.1986-03.com.hp:storage.p2000g3.1251193bd1, portal: 10.0.0.73,3260] (multiple)
<br>Logging in to [iface: default, target: iqn.1986-03.com.hp:storage.p2000g3.1251193bd1, portal: 10.0.0.77,3260] (multiple)
<br>Logging in to [iface: default, target: iqn.1986-03.com.hp:storage.p2000g3.1251193bd1, portal: 10.0.0.75,3260] (multiple)
<br>Logging in to [iface: default, target: iqn.1986-03.com.hp:storage.p2000g3.1251193bd1, portal: 10.0.0.78,3260] (multiple)
<br>Logging in to [iface: default, target: iqn.1986-03.com.hp:storage.p2000g3.1251193bd1, portal: 10.0.0.79,3260] (multiple)
<br>Logging in to [iface: default, target: iqn.1986-03.com.hp:storage.p2000g3.1251193bd1, portal: 10.0.0.76,3260] (multiple)








- [Инструкция по установке](instruction_setup)
- [Назад к оглавлению](Home)