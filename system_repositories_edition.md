## Редактирование системных репозиториев

- [Инструкция по установке](instruction_setup)
- [Назад к оглавлению](Home)

Настройка системных репозиториев инструментария пакетов (APT) сохраняется в файле /etc/apt/sources.list.
Для редактирования файла необходимы root-права.

В строке терминала ввести следующее:
```
>su –
>[ввести пароль пользователя root]
>nano /etc/apt/sourses.list
```

В текстовом редакторе заменить источники на следующие:
```
deb [trusted=yes] ftp://172.22.20.227/debian-9.9-amd64/d01/ stretch main contrib
deb [trusted=yes] ftp://172.22.20.227/debian-9.9-amd64/d02/ stretch main contrib
deb [trusted=yes] ftp://172.22.20.227/debian-9.9-amd64/d03/ stretch main contrib
deb [trusted=yes] ftp://172.22.20.227/debian-9.9-amd64/d04/ stretch main contrib
deb [trusted=yes] ftp://172.22.20.227/debian-9.9-amd64/d05/ stretch main contrib
deb [trusted=yes] ftp://172.22.20.227/debian-9.9-amd64/d06/ stretch main contrib
deb [trusted=yes] ftp://172.22.20.227/debian-9.9-amd64/d07/ stretch main contrib
deb [trusted=yes] ftp://172.22.20.227/debian-9.9-amd64/d08/ stretch main contrib
deb [trusted=yes] ftp://172.22.20.227/debian-9.9-amd64/d09/ stretch main contrib
deb [trusted=yes] ftp://172.22.20.227/debian-9.9-amd64/d10/ stretch main contrib
deb [trusted=yes] ftp://172.22.20.227/debian-9.9-amd64/d11/ stretch main contrib
deb [trusted=yes] ftp://172.22.20.227/debian-9.9-amd64/d12/ stretch main contrib
deb [trusted=yes] ftp://172.22.20.227/debian-9.9-amd64/d13/ stretch main contrib
deb [trusted=yes] ftp://172.22.20.227/debian-9.9-amd64/d14/ stretch main contrib
```

Сохранить файл с изменениями, в терминале выполнить с следующие команды:
```
>apt update
>apt upgrade
```

Вышеописанные команды выполняют обновление имеющихся пакетов, обновления индекса списка пакетов с репозитория.
<br>В данном случае репозиторий расположен на удалённой машине и доступен по протоколу FTP.



- [Инструкция по установке](instruction_setup)
- [Назад к оглавлению](Home)