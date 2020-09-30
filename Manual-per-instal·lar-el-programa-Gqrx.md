# Instal·lar el programari per observar la senyal
El programa a instal·lar és el [GQRX](https://gqrx.dk/).

```bash
sudo apt install gqrx-sdr –y
```

1. Connectar el programa GQRX al RTL-SDR de Nooelec:
   1. Després d’instal·lar els drivers del RTL-SDR de Nooelec, tenir connectat el dispositiu al USB, i instal·lar el programa GQRX, podem conectar tots dos. 
   2. Obriu un terminal i executeu `rtl_tcp` (no tanqueu finestra).
   3. Obriu el programa GQRX a través del menú d’aplicacions.
   4. Aquesta és la pàgina principal de GQRX (imatge inferior), on podem distingir diferents parts importants:
      * Espectre de la senyal
      * Panell de control de recepció
      * Panell de senyal àudio
      * Selecció de dispositiu
      * Guardar la senyal rebuda

<p align="center">
  <img src="https://i.imgur.com/UJ5pGem.png">
</p>
