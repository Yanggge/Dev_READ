# Инструкция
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
### Обозначения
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

### Service
`echo "hello" | sudo tee /srv/demo/index.html`  
`nano /etc/systemd/system/demo-http.service`
```
[Unit]
Description=Demo HTTP server

[Service]
# что запускать
ExecStart=/usr/bin/python3 -m http.server 8000 --directory /srv/demo
# не от root
DynamicUser=yes
# поднимать при падении, через 2 секунды
Restart=always
RestartSec=2
# лимит памяти (это и есть cgroups)
MemoryMax=100M

[Install]
# нужно для автозапуска
WantedBy=multi-user.target
```
|  |  |
|---|---|
| `systemctl daemon-reload`             | перечитать файлы
| `systemctl enable --now demo-http`    | запустить + автозапуск
| `journalctl -u demo-http`             | логи по данному сервису
| `htop`                                | процессы
| `kill -9 X`                           | убить процес принудительно









