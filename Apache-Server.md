# Apache

### Installieren:

```bash
sudo apt update
sudo apt install apache2 -y
```

### starten und aktivieren:

```bash
sudo systemctl start apache2
sudo systemctl enable apache2
```

### neustarten:

```
sudo systemctl restart apache2
```

### Config Datei des Apache Server prüfen

```
sudo apachectl configtest
```
Wenn alles In Ordnung ist, kommt eine Rückmeldung mit `Syntax: OK`

### Config Datei öffnen

```
sudo nano /etc/apache2/sites-enabled/000-default.conf
```

### Logs abrufen

```
sudo tail -f /var/log/apache2/error.log
```
