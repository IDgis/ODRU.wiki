## Op de testserver
1. Maak een script update-\<datum\>.sh in de map /home/ubuntu/odru/scripts/testserver met aanroep van update_production.sh en nieuwe en gewijzigde tabellen als parameters
1. Script van vorige stap runnen onder ubuntu account

### Toelichting
Het script voert de volgende acties uit:
* Tomcat service stoppen
* Export maken van de gewijzigde tabellen
* Kopiëren van Geoide service configuratie (geoide.xml, sld.xml, *xsd, etc), inhoud "extra" mappen met o.a. metadata, deegree workspaces (WMS&WFS), export van vorige stap en export van author db naar een map op de productieserver
* Tomcat service starten

## Op de productieserver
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