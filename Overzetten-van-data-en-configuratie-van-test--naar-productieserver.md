## Doel
Het maken van een exacte kopie van database, configuratie en dus kaartbeeld van de testserver op de productie server.   

## Voorbereiding
1. Open een linux terminal met putty waarbij de Postgres poort 5432 met een SSH tunnel beschikbaar wordt voor de eigen PC (pgAdmin). Doe dit zowel voor de testserver als de productieserver. Login als gebruiker ubuntu (=sudoer).     
Type het command ``byobu`` om een betrouwbaarder verbinding tot stand te brengen.
1. start pgAdmin en maak verbinding met postgres op beide servers.
1. start WinSCP en maak sessies naar de testserver en de productieserver (gebruik het ODRU account).

## testserver
1. Terminal: zet tomcat service uit
1. Terminal: maak tar bestanden van de volgende folders:   
    /home/odru/mdzou_config/   
    /home/odru/extra/   
    /home/odru/deegree_workspaces   
   Commando's:   
   ``cd /home/odru``   
   ``sudo -u odru tar -pczf config.tar.gz mdzou_config/``   
   ``sudo -u odru tar -pczf deegree.tar.gz deegree_workspaces/``   
   ``sudo -u odru tar -pczf extra.tar.gz extra/ --exclude "extra/upload"``   
1. WinSCP: Kopieer de volgende bestanden van de testserver naar de eigen PC.   
``/home/odru/config.tar.gz``  ca. 50Mb   
``/home/odru/deegree.tar.gz`` ca. 45 Kb   
``/home/odru/extra.tar.gz``   ca. 520 Mb   
1. pgAdmin: maak backups van de database ``mdzou_author`` en ``mdzou_db2``
gebruik de volgende instellingen:   
 Format: custom   
 Encoding: UTF8   
 Rolename: postgres   
 Bestandsgrootte is ca.  mdzou_author: 250 Kb, mdzou_db2:  1 Gb    
1. Terminal: zet tomcat service aan

## productieserver
1. WinSCP: kopieer de 3 tar.gz bestanden naar /home/odru
1. Terminal: hernoem folders   
   ``cd /home/odru``   
   ``sudo -u odru mv mdzou_config/ mdzou_config-DATUM/``   
      waarbij DATUM=YYYY-MM-DD bv 2016-01-23    
   ``sudo -u odru mv extra/ extra-DATUM/``    
   ``sudo -u odru mv deegree_workspaces/ deegree_workspaces-DATUM/``    
1. Terminal: pak de tar.gz bestanden uit   
   ``cd /home/odru``   
   ``sudo -u odru tar -xzf config.tar.gz -C .``   
   ``sudo -u odru tar -xzf deegree.tar.gz -C .``   
   ``sudo -u odru tar -xzf extra.tar.gz -C .``   
1. pgAdmin: restore de database backups van de testserver
   1. maak een database aan mdzou_author-temp (owner: postgres, encoding: UTF8)
   1. restore met het backup bestand van de testserver (rolename: postgres)
   1. maak een database aan mdzou_db2-temp (owner: postgres, encoding: UTF8)
   1. restore met het backup bestand van de testserver (rolename: postgres)
1. Terminal: zet tomcat service uit
   1. zet Nagios meldingen eerst uit
1. pgAdmin: hernoem databases   
   1. hernoem database mdzou_author naar mdzou_author-DATUM   
   1. hernoem database mdzou_db2 naar mdzou_db2-DATUM   
   1. hernoem database mdzou_author-temp naar mdzou_author   
   1. hernoem database mdzou_db2-temp naar mdzou_db2   
1. pgAdmin: verwijder de voorlaatste database kopiëen   
Er blijven dan alleen de volgende databases over:    
mdzou_author en mdzou_author-DATUM   
mdzou_db2 en mdzou_db2-DATUM   
1. pgAdmin: fix urls in databases met het volgende script    
    ``cd /home/ubuntu/odru/scripts/productionserver``    
    ``/bin/sh db_fix.sh``     
    Pas dit script zonodig aan zodat er ook nieuwe tabellen worden gefixed.   
1. Terminal: zet tomcat service aan
   1. zet Nagios meldingen weer aan 
1. Checks
   1. Vergelijk de sites met elkaar:   
       [Test](http://odru-test.gispubliek.nl/mdzou_basis/client/client.jsp?context=mdzou&guiconfig=mdzou)   
       [Productie](http://odru.gispubliek.nl/mdzou_basis/client/client.jsp?context=mdzou&guiconfig=mdzou)   
       Kijk vooral of de nieuwe of te updaten lagen gelijk zijn in de kaart.  
   1. Check een aantal tabellen die door db_fix.sh zijn geraakt
   1. vergelijk metadata indien deze zijn geüpdate
