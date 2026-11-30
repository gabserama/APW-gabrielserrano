 # UD2. Gestió d'arxius web · Pràctica G0
**Alumne/a:** Gabriel Serrano Amado
## 1. Variació
- Port:8080
- Projecte:
- Adreça de la MV:10.20.9.226
## 2. Pràctica: títol
Pràctica G1 · Instal·lació de Nextcloud i domini de
confiança
## 3. Errors i com els he resolt
En la captura n4, ja vaj posar la meua ip al .env , per el tant el nextcloud em va funcionar a la primera i no va donar error.
## 4. Respostes
![Descripció de la captura](/github_apw/UD2/CAPTURES/practica_G1/1.png)
![Descripció de la captura](/github_apw/UD2/CAPTURES/practica_G1/2.png)
![Descripció de la captura](/github_apw/UD2/CAPTURES/practica_G1/3.png)
![Descripció de la captura](/github_apw/UD2/CAPTURES/practica_G1/4.png)

a) Què significa "${NC_PORT}:80" al compose.yml?
El port de la maquina virtual.
b) On queden guardats els fitxers que pujaràs i per què sobreviuen si s'elimina el
contenidor?
Es queden guardats a github.
c) Per què db i app comparteixen la contrasenya de la base de dades i d'on la lligen?
Perque tenen que autentificarse a la base de dades de mariadb
d) Per què .env no es puja a Git?
Perque hi han datos importants com contraseñes.
e) Per què té Nextcloud la protecció de dominis de confiança?
Per a evitar cualquier fraude.

## 5. Estat final

