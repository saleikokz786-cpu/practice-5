# Практика 5. .deb в CI → Nexus (APT) → установка через apt

Файлы: `syspulse/main.go`, `.github/workflows/publish-deb.yml` (ветка `release`).

## Nexus
```bash
docker run -d --name nexus -p 8081:8081 -v nexus-data:/nexus-data sonatype/nexus3:3
docker logs nexus 2>&1 | grep -A2 "Administrator password"   # либо cat /nexus-data/admin.password
```
UI → Repositories → Create → **apt (hosted)**, имя `syspulse`, distribution `stable`, Deploy policy `Allow`.
**Важно:** hosted APT в Nexus требует **GPG signing keypair** (поле Signing Key/Passphrase) — сгенерируйте:
`gpg --batch --gen-key ...; gpg --armor --export-secret-keys <id>` и вставьте в настройки репозитория.
Пользователь `deployer` с ролью `nx-repository-view-apt-syspulse-*`. Секреты GitHub: `NEXUS_HOST, NEXUS_USER, NEXUS_PASSWORD`.
На раннере нужны `dpkg-deb` (пакет dpkg) и Docker.

## Отличия от шаблона из задания (исправленные ошибки)
- В `control` не должно быть отступов в строках heredoc — иначе файл битый; используется `echo`-блок. Продолжение Description начинается с пробела. `Depends: libc6` убрано: бинарник статический.
- Загрузка в Nexus: `POST` multipart на корень репозитория `/repository/syspulse/` (а не по «debian-пути»).
- `docker run -it` убран — в CI нет TTY.
- Секреты передаются через `env:`, а не подстановкой в текст скрипта.

## Проверка
`git checkout -b release && git push origin release`. Затем на любой машине:
```bash
echo "deb [trusted=yes] http://<host>:8081/repository/syspulse/ stable main" | sudo tee /etc/apt/sources.list.d/syspulse.list
sudo apt update && sudo apt install syspulse && syspulse --version
```
Бонус: заменить `trusted=yes` на `signed-by=/etc/apt/keyrings/syspulse.gpg`.
