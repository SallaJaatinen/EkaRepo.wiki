# Käyttöjärjestelmä
Käyttöjärjestelmä on Windows 2019 Server 6 bit ja siihen asennettiin graafinen käyttöliittymä. Maa-asetukset Finland ja näppäimistö Finland.

## Verkko-asetukset

| Asetus | Arvo |
|---|---|
Konenimi (host) | MaanantaiAD 
Toimialue (domain) | Maanantai.intra
NetBIOS-toimialue | MAANANTAI
IP-osoite | 192.168.196.70 /24
Reititin (default gateway) | 192.168.196.2
Ensisijainen DNS-palvelin | 127.0.0.1

# Palvelinroolit
Palvelimeen asennettiin seuraavat roolit:
* ActiveDirectory Directory Services (ADDS)
* DNS Server

Roolien asennuksen yhteydessä lisättiin niihin liittyvät hallintatyökalut

Roolien lisäysasetukset on määritelty seuraavassa XML-tiedostossa:


[ADroolit.xml](https://github.com/SallaJaatinen/EkaRepo/blob/main/AD-Asetukset.xml)


