# MakeDesk auf einem frischen Debian-Server – komplette Anleitung von A bis Z

Diese Anleitung geht davon aus, dass du einen **leeren Debian-12-Server (Bookworm)** hast, z. B. einen frisch gemieteten vServer, und sonst noch nichts eingerichtet ist. Am Ende läuft darauf: ein gehärtetes Basissystem, Apache, PHP, MariaDB, HTTPS und MakeDesk mit dauerhaftem Discord-Worker.

Ersetze überall:
- `moddesk.beispiel.de` durch deine eigene Domain (muss per DNS-A-Record auf die Server-IP zeigen)
- `deploy` durch deinen eigenen, neuen Linux-Benutzernamen
- Alle Platzhalter-Passwörter durch eigene, lange, zufällige Passwörter

Zu **Python**: MakeDesk selbst ist reines PHP und benötigt kein Python. Einzige Ausnahme ist `certbot` für HTTPS, das `python3` automatisch als Abhängigkeit mitinstalliert – das passiert unten in Schritt 10 von selbst, ohne eigenes Zutun.

---

## 0. Voraussetzungen

- Root-Zugang per SSH (IP-Adresse und root-Passwort oder SSH-Key vom Hoster)
- Eine Domain, deren A-Record (und ggf. AAAA-Record) auf die Server-IP zeigt
- Lokal ein Terminal mit SSH (Linux/macOS: integriert; Windows: PowerShell, PuTTY oder Windows Terminal)
- Das MakeDesk-ZIP lokal gespeichert, um es später hochzuladen

---

## 1. Erster Login und System-Update

Vom eigenen Rechner aus einloggen:

```bash
ssh root@DEINE-SERVER-IP
```

System vollständig aktualisieren:

```bash
apt update && apt full-upgrade -y
apt install -y curl wget nano sudo unzip rsync gnupg2 ca-certificates lsb-release
```

Hostname und Zeitzone setzen:

```bash
hostnamectl set-hostname moddesk
timedatectl set-timezone Europe/Berlin
```

Neustart, falls der Kernel aktualisiert wurde:

```bash
reboot
```

Kurz warten und erneut einloggen.

---

## 2. Separaten Benutzer anlegen (nicht dauerhaft als root arbeiten)

```bash
adduser deploy
usermod -aG sudo deploy
```

Passwort wie gewünscht vergeben, bei den weiteren Abfragen einfach Enter drücken.

**SSH-Key-Login einrichten** (deutlich sicherer als Passwort):

Auf dem **eigenen Rechner**, falls noch kein Schlüsselpaar existiert:

```bash
ssh-keygen -t ed25519 -C "moddesk-server"
```

Öffentlichen Schlüssel auf den Server kopieren:

```bash
ssh-copy-id deploy@DEINE-SERVER-IP
```

Falls `ssh-copy-id` nicht verfügbar ist (z. B. unter Windows), den Inhalt von `~/.ssh/id_ed25519.pub` manuell in `/home/deploy/.ssh/authorized_keys` auf dem Server einfügen (Verzeichnis und Datei ggf. mit `mkdir -p ~/.ssh && chmod 700 ~/.ssh` sowie `chmod 600 ~/.ssh/authorized_keys` anlegen).

Testen, **ohne die bisherige root-Sitzung zu schließen**:

```bash
ssh deploy@DEINE-SERVER-IP
```

Klappt der Login per Schlüssel ohne Passwortabfrage, weiter mit Schritt 3. Ab hier arbeiten wir ausschließlich als `deploy` mit `sudo`.

---

## 3. SSH absichern

```bash
sudo nano /etc/ssh/sshd_config
```

Folgende Werte setzen bzw. anpassen:

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
```

Speichern (`Strg+O`, Enter, `Strg+X`) und SSH neu starten:

```bash
sudo systemctl restart ssh
```

Die aktuelle Sitzung **nicht schließen**, bevor nicht in einem zweiten Terminal ein neuer Login als `deploy` mit Schlüssel erfolgreich getestet wurde – sonst droht der Ausschluss vom Server.

---

## 4. Firewall (UFW) und Brute-Force-Schutz (Fail2ban)

```bash
sudo apt install -y ufw fail2ban
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status
```

Fail2ban mit sinnvoller Grundeinstellung für SSH aktivieren:

```bash
sudo tee /etc/fail2ban/jail.local > /dev/null <<'EOF'
[sshd]
enabled = true
maxretry = 5
bantime = 1h
findtime = 10m
EOF
sudo systemctl enable --now fail2ban
```

---

## 5. Automatische Sicherheitsupdates

```bash
sudo apt install -y unattended-upgrades apt-listchanges
sudo dpkg-reconfigure -plow unattended-upgrades
```

Bei der Abfrage „Automatische Updates herunterladen und installieren?“ mit **Ja** bestätigen.

---

## 6. Apache installieren

```bash
sudo apt install -y apache2
sudo a2enmod rewrite headers
sudo systemctl enable --now apache2
```

Im Browser `http://DEINE-SERVER-IP` aufrufen – die Apache-Standardseite sollte erscheinen.

---

## 7. PHP installieren

Debian 12 liefert PHP 8.2 bereits in den eigenen Paketquellen, eine Fremdquelle ist nicht nötig:

```bash
sudo apt install -y php php-cli php-mysql php-curl php-mbstring php-xml php-zip php-gd php-intl libapache2-mod-php
```

`php-xml` liefert die von MakeDesk benötigte `dom`-Erweiterung mit. Prüfen, ob alles geladen ist:

```bash
php -v
php -m | grep -E 'pdo_mysql|curl|mbstring|openssl|dom|zip'
```

Alle fünf Erweiterungen sollten in der Ausgabe erscheinen. Falls PHP nicht per `mod_php`, sondern per `php-fpm` laufen soll (optional, etwas performanter):

```bash
sudo apt install -y php-fpm
sudo a2dismod php8.2 2>/dev/null
sudo a2enmod proxy_fcgi setenvif
sudo a2enconf php8.2-fpm
sudo systemctl enable --now php8.2-fpm
sudo systemctl restart apache2
```

Für MakeDesk reicht das einfache `mod_php` aus Schritt 7 völlig aus; `php-fpm` ist nur bei vielen gleichzeitigen Nutzern oder mehreren PHP-Versionen auf demselben Server sinnvoll.

---

## 8. MariaDB installieren und absichern

```bash
sudo apt install -y mariadb-server mariadb-client
sudo systemctl enable --now mariadb
sudo mysql_secure_installation
```

Bei `mysql_secure_installation`:
- Root-Passwort setzen: **Ja**
- Anonyme Benutzer entfernen: **Ja**
- Root-Login von außerhalb verbieten: **Ja**
- Testdatenbank entfernen: **Ja**
- Berechtigungstabellen neu laden: **Ja**

Datenbank und eigenen Benutzer für MakeDesk anlegen:

```bash
sudo mysql -u root -p
```

```sql
CREATE DATABASE twitch_moddesk CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'twitch_moddesk'@'localhost' IDENTIFIED BY 'eigenes-sicheres-datenbank-passwort';
GRANT ALL PRIVILEGES ON twitch_moddesk.* TO 'twitch_moddesk'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

## 9. (Optional) Python

MakeDesk selbst braucht kein Python. Falls du Python dennoch allgemein auf dem Server haben möchtest (z. B. für eigene Skripte):

```bash
sudo apt install -y python3 python3-pip python3-venv
python3 --version
```

Für MakeDesk selbst kannst du diesen Schritt überspringen – `certbot` in Schritt 13 installiert sich sein benötigtes Python automatisch mit.

---

## 10. MakeDesk-Projekt auf den Server bringen

ZIP vom eigenen Rechner aus hochladen (Befehl **lokal**, nicht auf dem Server ausführen):

```bash
scp twitch-moddesk-1_10_2.zip deploy@DEINE-SERVER-IP:/home/deploy/
```

Zurück auf dem Server entpacken und an den endgültigen Ort legen:

```bash
sudo mkdir -p /var/www/moddesk
unzip /home/deploy/twitch-moddesk-1_10_2.zip -d /home/deploy/moddesk-extract
sudo rsync -a /home/deploy/moddesk-extract/twitch-moddesk/ /var/www/moddesk/
rm -rf /home/deploy/moddesk-extract /home/deploy/twitch-moddesk-1_10_2.zip
```

---

## 11. `.env` einrichten

```bash
cd /var/www/moddesk
sudo cp .env.example .env
sudo nano .env
```

Mindestens diese Werte anpassen:

```text
APP_ENV=production
APP_DEBUG=false
APP_URL=https://moddesk.beispiel.de
APP_TIMEZONE=Europe/Berlin
SESSION_SECURE=true

DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=twitch_moddesk
DB_USERNAME=twitch_moddesk
DB_PASSWORD=eigenes-sicheres-datenbank-passwort
```

`APP_KEY` erzeugen:

```bash
php bin/generate-key.php
```

Den ausgegebenen Wert hinter `APP_KEY=` in die `.env` eintragen.

---

## 12. Dateirechte setzen

```bash
sudo chown -R www-data:www-data /var/www/moddesk
sudo find /var/www/moddesk -type d -exec chmod 755 {} \;
sudo find /var/www/moddesk -type f -exec chmod 644 {} \;
sudo chmod +x /var/www/moddesk/start-discord-worker.sh
sudo -u www-data mkdir -p /var/www/moddesk/storage/logs /var/www/moddesk/storage/update-backups
```

---

## 13. Apache-vHost einrichten

```bash
sudo nano /etc/apache2/sites-available/moddesk.conf
```

```apacheconf
<VirtualHost *:80>
    ServerName moddesk.beispiel.de
    DocumentRoot /var/www/moddesk/public

    <Directory /var/www/moddesk/public>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/moddesk-error.log
    CustomLog ${APACHE_LOG_DIR}/moddesk-access.log combined
</VirtualHost>
```

Document Root zeigt bewusst auf `public/` – das ist die sicherste Variante, MakeDesk läuft dort ohne `/public` in der sichtbaren Adresse.

```bash
sudo a2ensite moddesk.conf
sudo a2dissite 000-default.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

`apache2ctl configtest` sollte `Syntax OK` melden.

---

## 14. HTTPS mit Let's Encrypt

```bash
sudo apt install -y certbot python3-certbot-apache
sudo certbot --apache -d moddesk.beispiel.de
```

Bei der Abfrage zur automatischen HTTP→HTTPS-Weiterleitung **Ja/Redirect** wählen. Certbot richtet außerdem die automatische Zertifikatserneuerung ein; testen lässt sie sich mit:

```bash
sudo certbot renew --dry-run
```

---

## 15. MakeDesk-Installer ausführen

Im Browser öffnen:

```text
https://moddesk.beispiel.de/install.php
```

MySQL-Zugangsdaten aus Schritt 8 eintragen (Host `127.0.0.1`) und den ersten Owner-Zugang anlegen.

Alternativ auf der Konsole:

```bash
cd /var/www/moddesk
sudo -u www-data php bin/install.php
```

---

## 16. Stündliche Twitch-Token-Prüfung per Cron

```bash
sudo -u www-data crontab -e
```

Beim ersten Aufruf nach dem gewünschten Editor fragen, dann folgende Zeile einfügen:

```cron
0 * * * * cd /var/www/moddesk && /usr/bin/php bin/validate-twitch.php
```

---

## 17. Discord-Gateway-Worker als systemd-Dienst

```bash
sudo cp /var/www/moddesk/deploy/moddesk-discord-worker.service.example \
    /etc/systemd/system/moddesk-discord-worker.service
sudo systemctl daemon-reload
sudo systemctl enable --now moddesk-discord-worker
sudo systemctl status moddesk-discord-worker
```

Laufende Logs ansehen:

```bash
journalctl -u moddesk-discord-worker -f
```

---

## 18. Abschlusskontrolle

- `https://moddesk.beispiel.de` öffnen, Schloss-Symbol im Browser prüfen (gültiges Zertifikat)
- Mit dem angelegten Owner-Zugang einloggen
- Unter „Einstellungen“ Twitch, Discord und SMTP eintragen
- Unter „Einstellungen → Discord-Botstatus“ prüfen, ob der Worker als „online“ gemeldet wird
- `sudo ufw status` und `sudo systemctl status fail2ban` zeigen aktiven Schutz

---

## 19. Laufender Betrieb und Wartung

**System aktuell halten:**

```bash
sudo apt update && sudo apt full-upgrade -y
```

**MakeDesk aktualisieren:** ZIP-Updates im Panel unter „Einstellungen → Updates“ einspielen. MakeDesk legt vorher automatisch ein Backup an (`storage/update-backups`) und führt offene Datenbankmigrationen selbst aus. Nach einem Update, das laut Changelog den Worker betrifft:

```bash
sudo systemctl restart moddesk-discord-worker
```

**Backups zusätzlich extern sichern** (MakeDesk sichert lokal auf demselben Server – zusätzlich regelmäßig z. B. per `rsync` oder dem Backup-Werkzeug des Hosters auf einen anderen Speicherort kopieren):

```bash
sudo rsync -a /var/www/moddesk/storage/update-backups/ /pfad/zu/externem-backup-ziel/
```

**Logs im Blick behalten:**

```bash
sudo tail -f /var/log/apache2/moddesk-error.log
journalctl -u moddesk-discord-worker -f
```

---

## 20. Typische Stolperstellen

- **500 Internal Server Error** direkt nach der Installation: meist fehlende Schreibrechte auf `storage/` (Schritt 12 erneut prüfen) oder `AllowOverride All` fehlt im vHost (Schritt 13).
- **SSH-Verbindung bricht nach Schritt 3 ab:** Root-Login war schon deaktiviert, bevor der Schlüssel-Login für `deploy` getestet wurde. Über die Server-Konsole des Hosters (Rescue-/VNC-Konsole) einloggen und `PermitRootLogin yes` vorübergehend zurücksetzen.
- **Zertifikat schlägt fehl:** DNS-A-Record zeigt noch nicht auf die Server-IP, oder Port 80/443 ist in der Firewall des Hosters (zusätzlich zu UFW) gesperrt.
- **Discord-Bot bleibt „offline“:** `systemctl status moddesk-discord-worker` und `journalctl -u moddesk-discord-worker` prüfen; meist ein falsches Bot-Token oder fehlende Gateway-Intents im Discord Developer Portal.
- **Twitch- oder Discord-Login schlägt fehl:** Die Redirect-URI in den Twitch- bzw. Discord-Entwicklereinstellungen muss exakt `https://moddesk.beispiel.de/?page=twitch-login-callback` bzw. `.../?page=discord-login-callback` lauten.
