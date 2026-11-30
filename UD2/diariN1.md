 # UD2. nstal·lació de Nextcloud i domini de confiança · Pràctica G01
**Alumne/a:** Gabriel Serrano Amado
## 1. Variació
- Port:
- Projecte:
- Adreça de la MV:
## 2. Pràctica: títol
Pràctica G1 · Instal·lació de Nextcloud i domini de
confiança
## 3. Errors i com els he resolt

## 4. Respostes




![Fitxer creat](CAPTURES/practica_N1/1.png)



![Compose up i down](CAPTURES/practica_N1/2.png)



![Reiniciat tot en el port 8081](CAPTURES/practica_N1/3_reiniciat_tot.png)





##Diferencies

1. `docker compose down` atura i elimina els contenidors del projecte.

2. Tambe elimina la xarxa creada per Docker Compose.

3. Els volums amb nom es conserven i, per tant, les dades continuen guardades.

4. `docker compose down -v` també elimina els volums associats al projecte.

5. En eliminar els volums, es perden els datos emmagatzemats, com els fitxers i la configuració de Nextcloud.

## 5. Estat final
