# Linux по тихоньку



## LiFe Commands
>>>pwd, ls -la, cd -, nano, rm -r, find, tree, locate, grep, man, less, tail, journalctl, df, du, free, ps aux, htop, 

| Осмотреться | |
|---|---|
| ★ `pwd, ls -lah, cd, cd -`             | где я, что лежит (-права, -скрытые, -в мегабайтах), перейти, вернуться (-где был до этого)
| ★ `mkdir -p a/b, touch, cp -r, mv`             | создать папку (-с вложенными), пустой файл, копировать папку, переместить/переименовать
| `rm -rf`             | удалить (-с вложенными файлами, -принудительно(warning))
| `ln -s цель ссылка`             | символическая ссылка (хз)
| ★ `find /var/log -type f -name "*.log" -size +1M`             | найти -файл -*.log -более 1Мбайт
| `stat, file`             | подробности о файле (в stat есть inode)
| ★ `tree` или `tree /etc`             | показать папку деревом
| ★ `updatedb` `locate nftables.conf`             | собрать список и найти файл
| ★ `grep -r "name"`             | найти текст в папке -курсивно
| `man`             | узнать команду


| Читать файлы | |
|---|---|
| ★ `cat, less (поиск /слово)`             | показать файл целиком или постранично
| `tail -f файл`             | следить за новыми строками
| `journalctl -u notes -n 30`             | лог (-службы, -послед.30)
| ★ `journalctl -u notes -f`             | лог службы в real time
| `journalctl -u nginx --since "10 min ago"`             | лог за последние минуты
| `head -n 20 ..py, tail -n 100`             | первые и последние строки


| Диск, память, процессы | |
|---|---|
| ★ `df -h, free -h`             | место на диске, память
| ★ `du -sh /var/* \| sort -rh \| head -3`             | сколько весят папки /var/ , сортировать (-вобратномпорядке -сортировкапоразмеру, -первые 3)
| ★ `ps aux \| grep app.py` `htop -F app.py`             | найти процесс
| `kill PID, kill -9 PID`             | вежливо завершить, убить принудительно
| `ls /proc/PID, cat /proc/PID/status`             | всё о процессе


| Права и доступ | |
|---|---|
| ★ `chmod`             | права доступа к файлам и каталогам
| `chmod два режима: символьный (wrx) и числовой(421). -rwxr-xr-- , где первый символ — тип (- файл, d каталог, l ссылка). Дальше три тройки: владелец (u), группа (g), остальные (o).`             | 
| `chown user:group файл`             | сменить владельца
| `ssh-keygen -t ed25519, ssh-copy-id user@IP`             | создать ключ и положить на сервер
| `scp файл user@IP:/путь/`             | скопировать на сервер


| systemd |  |
|---|---|
| ★ `systemctl status notes` | состояние службы |
| `systemctl start / stop / restart notes` | запустить, остановить, перезапустить |
| ★ `systemctl enable --now notes` | автозапуск и запуск сразу |
| `systemctl daemon-reload` | перечитать unit-файлы после правки |
| `systemctl list-timers` | таймеры по расписанию |


| Сеть -- Файервол |  |
|---|---|
| `ip -br a` | мои IP-адреса |
| `ip -c a` | мои интерфейсы |
| ★ `ss -tulpn` | какие порты слушают и какие программы |
| `nc -vz``nc -vzu ip port`             | проверить, открыт ли порт (TCP/UDP)
| `tcpdump -i ens33 port 5000`             | слушать пакеты на интерфейсе
| `ping IP`, `curl URL` | достаёт ли до хоста, ответ веб-сервера |
| ★ `nft list ruleset` | показать правила |
| `nft -c -f файл`, `nft -f файл` | проверить и применить конфиг |


| PostgreSQL|  |
|---|---|
| `psql "postgresql://user:pass@127.0.0.1/db"` | зайти в базу |
| `\l`, `\dt`, `\d таблица`, `\q` | базы, таблицы, устройство таблицы, выход |
| `SELECT`, `INSERT`, `UPDATE`, `DELETE` | читать, добавить, изменить, удалить |
| ★ `pg_dump "..." > backup.sql` | копия базы (не меняет базу) |
| ★ `pg_dump --clean --if-exists "..." > backup.sql` | копия базы (чистит перед восстановлением) |
| `psql "..." -f backup.sql` | восстановить |


| Потоки и связки | |
|---|---|
| ★ `>` и `>>` | записать в файл (стирает) и дописать в конец |
| `2>` и `2>&1` | только ошибки, и вывод вместе с ошибками |
| `> /dev/null` | выбросить вывод |
| ★ `a \| b` | вывод `a` идёт на вход `b` |
| ★ `echo $?` | код возврата: 0 значит успех |
| `a && b`, `a \|\| b`, `a ; b` | если `a` успешна, если упала, в любом случае |



## Git
| Команда | Значение |
|---|---|
| `git status` | Текущее состояние: изменения, конфликты, расхождение веток |
| `git log --oneline` | Короткая история коммитов с хешами |
| `git branch -a` | Все ветки, локальные и удалённые |
| `git reflog` | Журнал всех перемещений HEAD (помогает восстановить потерянное) |
|---|---|
| `git clone <url>` | Скачать репозиторий с GitHub |
| `git add <файл>` | Подготовить файл к коммиту |
| `git commit -m "текст"` | Создать коммит |
| `git push` | Отправить коммиты на GitHub |
| `git fetch` | Скачать изменения с GitHub, не применяя их |
| `git pull --rebase` | Скачать и перенести свои коммиты поверх чужих |
|---|---|
| `git revert <хеш>` | Новый коммит, отменяющий старый (безопасно) |
| `git reset --soft HEAD~1` | Убрать последний коммит, изменения оставить |
| `git reset --hard HEAD~1` | Убрать последний коммит вместе с изменениями |
| `git reset --hard origin/main` | Привести локальную ветку к версии с GitHub |
| `git reset --hard HEAD@{1}` | Вернуться к предыдущему состоянию из reflog |
| `git rebase -i <хеш>` | Интерактивная правка истории (`drop` удаляет коммит) |
| `git rm --cached <файл>` | Убрать файл из Git, оставив на диске |
| `git branch -D <ветка>` | Принудительно удалить локальную ветку |
|---|---|
| `git push --force-with-lease` | Перезаписать историю на GitHub, но с проверкой на чужие коммиты |
| `git push --force` | Перезаписать без проверок (опасно) |
|---|---|
| `git merge <ветка>` | Влить указанную ветку в текущую |
| `git merge --abort` | Отменить незавершённое слияние |
| `git rebase --abort` | Отменить незавершённый rebase |
| `git rebase --continue` | Продолжить rebase после решения конфликта |
| `git reset --merge` | Сбросить застрявшее слияние |
|---|---|
| `echo ".DS_Store" >> ~/.gitignore_global` | Добавить `.DS_Store` в глобальный список игнорируемого |
| `git config --global core.excludesfile ~/.gitignore_global` | Подключить этот глобальный файл |
#### Обозначения
- `HEAD~1` означает один коммит назад, `HEAD~3` три коммита назад.
- `origin/main` означает версию ветки `main` на GitHub.
- `<хеш>` означает идентификатор коммита из `git log`.



## Linux
* linux:  
apt-get install openssh 
nano /etc/ssh/sshd_config; PermitRoot yes
* laptop:  
ssh-keygen -C "my-laptop"  
ssh-copy-id root@192.168.2.125



### NFTables
* nano /etc/nftables.conf
``` 
table inet filter {
	chain input {
		type filter hook input priority filter; policy drop; //drop any
		ct state established,related accept // accept established connect
        iif "lo" accept
		tcp dport 22 accept // accept ssh port
        tcp dport {X, Y} accept
	}
```
|  |  |
|---|---|
| `sudo nft -c -f /etc/nftables.conf`   | проверка, молчит = ошибок нет
| `sudo nft -f /etc/nftables.conf`      | применить
| `sudo nft list ruleset`               | посмотреть, что загрузилось
| `sudo systemctl enable nftables`      |



### AI Application Note
*три файла: код, разметка, бд*

```
"app.py"

import os

import psycopg2
from flask import Flask, jsonify, request, send_from_directory

app = Flask(__name__)
BASE = os.path.dirname(os.path.abspath(__file__))
DB_URL = os.environ["DATABASE_URL"]


def query(sql, params=()):
    conn = psycopg2.connect(DB_URL)
    try:
        with conn, conn.cursor() as cur:
            cur.execute(sql, params)
            return cur.fetchall()
    finally:
        conn.close()


@app.get("/")
def index():
    return send_from_directory(BASE, "index.html")


@app.get("/api/notes")
def list_notes():
    rows = query("SELECT id, body FROM notes ORDER BY id DESC")
    return jsonify([{"id": r[0], "body": r[1]} for r in rows])


@app.post("/api/notes")
def add_note():
    data = request.get_json(silent=True) or {}
    body = str(data.get("body", "")).strip()
    if not body:
        return jsonify(error="empty note"), 400
    row = query("INSERT INTO notes (body) VALUES (%s) RETURNING id", (body,))[0]
    return jsonify(id=row[0], body=body), 201


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

``` inex.html code```

```
"note-bd.sql"

CREATE TABLE IF NOT EXISTS notes (        -- создать таблицу notes, если её нет
    id         SERIAL PRIMARY KEY,        -- номер, растёт сам, не повторяется
    body       TEXT NOT NULL,             -- текст, пустым (NULL) быть не может
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()  -- время, ставится само
);
```
#### DataBase

|  |  |
|---|---|
| `sudo -u postgres psql -c "SELECT version();"`             | sudo -u postgres значит «выполнить от имени пользователя postgres», это администратор базы. psql это консоль базы. -c выполняет одну команду и выходит.
| `sudo -u postgres psql -c "CREATE USER app WITH PASSWORD 'apppass';"`             | создать в базе пользователя app с паролем
| `sudo -u postgres createdb -O app appdb`    | создаёт базу appdb, -O app назначает его хозяином
| `psql "postgresql://app:apppass@127.0.0.1/appdb" -c "SELECT current_user;"`             | Зайти как app с паролем apppass на этот же сервер в базу appdb и спросить «кто я?».
| `psql "postgresql://app:apppass@127.0.0.1/appdb" -f note-db.sql`                                | -f выполняет команды из файла note-db.sql
| `export DATABASE_URL="postgresql://app:apppass@127.0.0.1/appdb"`                           | указать будь до бд

В app.py у нас строка `DB_URL = os.environ["DATABASE_URL"]` которая берет базу из окружения. командой `export DATABASE_URL="postgresql://app:apppass@127.0.0.1/appdb"` мы его задаем


| Резервирование |  |
|---|---|
| `pg_dump --clean --if-exists "postgresql://app:apppass@127.0.0.1/appdb" > backup.sql`             | сделать рез. копию базы данных
| `psql "postgresql://app:apppass@127.0.0.1/appdb" -f backup.sql`    | восстановить БД

`--clean --if-exists` нужно чтобы при восстановлении этой БД удалилась старая БД и не было дублирования ключей.

#### Service
`nano /etc/systemd/system/note.service`
```
[Unit]
Description=Demo HTTP server
# чтобы запускался после сети и базы
After=network.target postgresql.service

[Service]
# что запускать
ExecStart=/usr/bin/python3 /opt/notes/app.py
# путь до бд
Environment=DATABASE_URL=postgresql://app:apppass@127.0.0.1/appdb
# не от root
DynamicUser=yes
# поднимать при падении, через 5 секунд
Restart=always
RestartSec=5
# лимит памяти (это и есть cgroups)
MemoryMax=100M

[Install]
# нужно для автозапуска
WantedBy=multi-user.target
```
|  |  |
|---|---|
| `systemctl daemon-reload`             | перечитать файлы
| `systemctl enable --now note.service` | запустить + автозапуск
| `journalctl -u note.service`          | логи по данному сервису
| `htop`                                | процессы
| `htop -F app.py`                      | вывести процесс
| `kill -9 X`                           | убить процес принудительно
















