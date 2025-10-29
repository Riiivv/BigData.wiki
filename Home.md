Hvordan Git hjælper med at holde styr på ændringer i både kode og konfiguration

Git bruges som versionsstyringsværktøj til at holde styr på ændringer i projektets filer.
Det betyder, at alle ændringer i både kode (Python-filer) og konfiguration (YAML-filer) bliver gemt som commits, så man kan:

se præcist hvad der er ændret, og hvornår

gå tilbage til en tidligere version (rollback)

arbejde på forskellige funktioner i grene (branches)

samarbejde med andre udviklere uden at miste historik

Kort sagt: Git sikrer sporbarhed, kontrol og samarbejde på tværs af kode og pipeline-konfigurationer.


Hvordan YAML-konfiguration gør pipeline’en deklarativ

Med YAML-konfiguration beskriver du “hvad” pipelinen skal gøre – ikke “hvordan” den gør det.
Det betyder, at pipeline-strukturen (rækkefølgen af trin, data-input, output osv.) defineres i YAML-filen, og din kode (f.eks. pipeline_runner.py) blot fortolker det.

Eksempel:

steps:
  - script: extract/extract_https.py
  - script: transform/mapper.py
  - script: transform/reducer.py
  - script: load/load.py


→ Her ændrer du rækkefølgen eller et trin uden at ændre Python-koden – du ændrer kun YAML’en.

Kort sagt: YAML gør din pipeline deklarativ, så du beskriver hvad der skal ske, mens koden kun sørger for at udføre det.