# Hardware en Software lijst

## Hardware Specificaties (Het "Station")
Om effectief data te verwerken zonder het origineel te beschadigen, heb je een specifieke configuratie nodig:

### De "Host" PC:
- CPU: Multicore processor (bijv. Ryzen 7/9) voor het indexeren van bestanden en het kraken van hashes.
- RAM: Minimaal 32GB (forensische tools vreten geheugen bij het analyseren van databases).
- Opslag: Gebruik drie aparte schijven: 1 voor je OS/Tools, 1 als "Temp/Cache" voor snelle verwerking, en 1 grote HDD/SSD voor de "Images" (de kopieën).
### De Write-Blocker (Essentieel):
- Om juridisch/forensisch valide te werken, mag je de bronschijf nooit direct aan je PC koppelen.
- Budget optie: Coolgear of WiebeTech USB WriteBlockers.
- Software-matig: In Linux kun je schijven read-only mounten, maar dit is minder veilig dan een hardwarematige blocker.
### Kabels & Adapters: 
- Een set adapters voor verschillende interfaces: M.2 NVMe, SATA, IDE (voor oude schijven) en micro-USB/USB-C.

## Software Stack (Open-Source & Gratis)
Deze tools vormen het hart van het onderzoeksproject:

### Besturingssysteem:
- CAINE (Computer Aided INvestigative Environment): Een op Ubuntu gebaseerde Linux-distributie die volledig is ingericht voor forensisch onderzoek. Alles staat standaard in "read-only" modus.
### Harde schijf Analyse:
- Autopsy: De gouden standaard voor gratis GUI-forensics. Hiermee doorzoek je tijdlijnen, herstel je verwijderde bestanden en zie je webgeschiedenis.
- Guymager: Voor het maken van een bit-voor-bit kopie (E01- of DD-formaat) van een schijf.
### Mobiele Telefoon Analyse:
- iLEAPP (iOS) & ALEAPP (Android): Python-scripts die backups van telefoons ontleden en omzetten in leesbare rapporten.
- Android Debug Bridge (ADB): Om handmatig data uit Android-toestellen te trekken die in "Developer Mode" staan.
### Geheugen Forensics (RAM):
- Volatility Framework: Om te onderzoeken wat er in het werkgeheugen stond (bijv. wachtwoorden of geopende chats) op het moment dat een computer nog aanstond.

##  De "Project-Setup" (Stappenplan)
- Imageren: Gebruik Guymager om een kopie te maken van een USB-stick of oude harde schijf.
- Hashing: Genereer een MD5 of SHA-256 hash van het origineel en de kopie om te bewijzen dat ze identiek zijn.
- Analyse: Laad het imagebestand in Autopsy.
- Rapportage: Gebruik de ingebouwde rapportage-functies van Autopsy om je bevindingen (bijv. gevonden EXIF-data van foto's) te exporteren.

## Product specificaties van andere bedrijven:
- https://cellebrite.com/wp-content/uploads/2022/11/Solution_Overview_Cellebrite_UFED_LTR.pdf 
- https://go.magnetforensics.com/2023_GRAYKEY_Product_Overview_Brief_EN
