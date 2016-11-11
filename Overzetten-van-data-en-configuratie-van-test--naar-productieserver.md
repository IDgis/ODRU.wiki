## Voorbereiding
1. Open een linux terminal met putty waarbij de Postgres poort met een SSH tunnel beschikbaar wordt voor de eigen PC (pgAdmin). Doe dit zowel voor de testserver als de productieserver. Type het command ``byobu`` om een betrouwbaarder verbinding tot stand te brengen.
1. start pgAdmin en maak verbinding met de database op beide servers.
1. start WinSCP en maak sessies naar de testserver en de productieserver (gebruik het ODRU account).

## testserver
1. Terminal: zet tomcat service uit
1. Terminal: maak tar bestanden van de volgende folders:   
    /home/odru/mdzou_config/   
    /home/odru/extra/   
    /home/odru/deegree_workspaces   
   Commando's:   
   ``cd /home/odru``   
   ``tar -pczf config.tar.gz mdzou_config/``   
   ``tar -pczf deegree.tar.gz deegree_workspaces``   
   ``tar -pczf extra.tar.gz extra/ --exclude "extra/upload"``   
1. WinSCP: Kopieer de volgende bestanden van de testserver naar de eigen PC.   
``/home/odru/config.tar.gz``  ca. 50Mb   
``/home/odru/deegree.tar.gz`` ca. 45 Kb   
``/home/odru/extra.tar.gz``   ca. 520 Mb   

1. pgAdmin: maak backups van de database ``mdzou_author`` en ``mdzou_db2``
gebruik de volgende instellingen:
 Format: custom
 Encoding: UTF-8
 Rolename: postgres
1. Terminal: zet tomcat service aan

## productieserver
1. Pas zo nodig de update statements aan in /home/ubuntu/odru/scripts/productionserver/fix_db_urls.sql
1. Maak een script update-\<datum\>.sh in de map /home/ubuntu/odru/scripts/productionserver met aanroep van update_production.sh en nieuwe en gewijzigde tabellen als parameters (identiek aan het script op de testserver)
1. Script van vorige stap runnen onder ubuntu account

### Toelichting
Het script voert de volgende acties uit:
* Tomcat service stoppen
* Backup maken van data en configuratie met datum van vandaag in bestandsnaam
* Importeren van author db
* Importeren van gewijzigde geo-tabellen
* Kopiëren van Geoide service configuratie, inhoud "extra" mappen met o.a. metadata en deegree workspaces van tijdelijke map naar productiemappen.
* Tomcat service starten