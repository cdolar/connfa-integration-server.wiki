# Server-Einrichtung mit Plesk
## PHP 5.6 einrichten
Unter dem Menüpunkt "Tools and Settings" auf "Plesk - Update and Upgrades" klicken.
Dann auf "Add and Remove Product Components" unter dem Punkt "Web Hosting" und "PHP" die Version PHP 5.6 auswählen
Wenn man sich per SSH einwählt, sollte man den Pfad "/opt/plesk/php/5.6/bin" in ".bash_profile" als erstes eintragen, dann ist auch auf der Kommandozeile php 5.6 verfügbar.

## Einrichten einer Domäne und einer Sub-Domäne.
Sofern noch nicht geschehen, sollte unter Plesk eine Domäne und eine Sub-Domäne angelegt werden.
Die Sub-Domäne sollte exklusiv für connfa reserviert sein. Ich habe sie direkt "connfa" genannt.
Bei den Settings für das Dokumenten-Verzeichnis der sub-Domäne sollte man direkt "connfa.<yourdomain>/public" angeben.

Danach sollte das Verzeichnis "/var/www/vhosts/<yourdomain>/connfa.<yourdomain>/" existieren.
Man kann nun getrost den Ordner "public" löschen und anschließend die connfa-Sourcen in "/var/www/vhosts/<yourdomain>/connfa.<yourdomain>" entpacken oder clonen.

## Einrichten einer Datenbank
Für die Sub-Domäne sollte nun noch eine Datenbank hinzugefügt werden.

# Installation
Läuft wie auf http://connfa.com/integration-server/install/ beschrieben.
Einige Ausnahmen bei den Settings in der .env Datei
* Ich habe noch den DB_HOST auf "localhost" setzen müssen.
* Ich hatte  Probleme mit CACHE_DRIVER=file.Doch damit habe ich immer Probleme mit dem Fehlerhinweis "Tagging not supported" bekommen. CACHE_DRIVER=array hilft.

Dann hatte ich noch Probleme mit dem APP_KEY.
Dazu habe ich "php artisan key:generate" eingeben müssen, bevor "php artisan db:migrate" und "php artisan db:seed"