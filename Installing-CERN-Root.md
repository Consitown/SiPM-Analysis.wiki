This first section is dedicated to demonstrate a way to install CERN Root on Win11.

<!-- Dokumentation: (getestet unter Win11 im Januar 23)
WSL installieren:
https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-11-with-gui-support#1-overview
alle Schritte befolgen; inklusive updates, configs und wsl2 (grafikeinheit)

Root installieren:
https://newini.wordpress.com/2017/08/08/install-root/
Anleitung befolgen
Link zur aktuellen Version holen von:
https://root.cern/install/all_releases/
Aktuellstes Release auswählen und Link von 'source distribution' zum Installieren benutzen
Bei 3. und 4. immer die aktuelle Versionsnummer ersetzen
Wenn es Fehler beim Building auswirft einfach den Befehl nochmal ausführen, hat jedenfalls bei mir geholfen

Zum Ausführen hilft es einen Alias einzurichten:
Bash-Datei öffnen mit
"sudo nano /etc/bash.bashrc"
Am Ende den Alias hinzufügen (name 'root' kann beliebig gewählt werden, versionsnummer wie immer ersetzen)
"alias root='source /opt/root/6.22.02-install/bin/thisroot.sh'"
Datei beenden und speichern
Eingabe von 'root' sollte dann das root-program starten
-->