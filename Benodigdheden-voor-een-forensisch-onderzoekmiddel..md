# Hardware en Software lijst

## Hardware Specificaties (Het "Station")
Om effectief data te verwerken zonder het origineel te beschadigen, heb je een specifieke configuratie nodig:
De "Host" PC:
- CPU: Multicore processor (bijv. Ryzen 7/9) voor het indexeren van bestanden en het kraken van hashes.
- RAM: Minimaal 32GB (forensische tools vreten geheugen bij het analyseren van databases).
- Opslag: Gebruik drie aparte schijven: 1 voor je OS/Tools, 1 als "Temp/Cache" voor snelle verwerking, en 1 grote HDD/SSD voor de "Images" (de kopieën).
- De Write-Blocker (Essentieel):
- Om juridisch/forensisch valide te werken, mag je de bronschijf nooit direct aan je PC koppelen.
- Budget optie: Coolgear of WiebeTech USB WriteBlockers.
- Software-matig: In Linux kun je schijven read-only mounten, maar dit is minder veilig dan een hardwarematige blocker.
- Kabels & Adapters: Een set adapters voor verschillende interfaces: M.2 NVMe, SATA, IDE (voor oude schijven) en micro-USB/USB-C.