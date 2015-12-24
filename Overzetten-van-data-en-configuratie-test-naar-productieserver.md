## Op de testserver
1. Maak een script update-<datum>.sh in de map /home/ubuntu/odru/scripts/testserver met aanroep van update_production.sh en nieuwe en gewijzigde tabellen als parameters
1. Script van vorige stap runnen onder ubuntu account

## Op de productieserver
1. Pas zo nodig de update statements aan in /home/ubuntu/odru/scripts/productionserver/fix_db_urls.sql
1. Maak een script update-<datum>.sh in de map /home/ubuntu/odru/scripts/productionserver met aanroep van update_production.sh en nieuwe en gewijzigde tabellen als parameters (identiek aan het script
1. Script van vorige stap runnen onder ubuntu account