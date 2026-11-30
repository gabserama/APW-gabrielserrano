# UD2. Gestió d'arxius web · Pràctica G0
**Alumne/a:** Gabriel Serrano Amado
## 1. Variació
- Port:8080
- Projecte:
- Adreça de la MV:10.20.9.226
## 2. Pràctica: títol
Pràctica G0 · Preparar la MV: instal·lar Docker Engine
amb Compose
## 3. Errors i com els he resolt
Durant la preparació de la màquina virtual, he comprovat la connexió de xarxa i la configuració de la IP.
## 4. Respostes
![Captura 1](CAPTURES/practica_G0/1.png)


![Status](CAPTURES/practica_G0/2.png)

1) Què diferència hi ha entre docker run i docker compose up?

docker run serveix per crear i executar un contenidor individual a partir d'una imatge. En canvi, docker compose up serveix per iniciar tots els serveis definits en un fitxer compose.yml, com ara una aplicació i la seua base de dades.

2) Per què afegim el nostre usuari al grup docker?

Per poder executar ordres de Docker sense haver d'escriure sudo cada vegada. Els usuaris que pertanyen al grup docker tenen permisos molt elevats, pràcticament equivalents als de root, per això només se han de afegir usuaris de confiança.


## 5. Estat final
