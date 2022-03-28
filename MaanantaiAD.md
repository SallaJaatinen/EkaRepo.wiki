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

AD:n asetukset ilmenevät seuraavasta skriptistä, jolla voidaan suorittaa konfigurointi uudelleen:

``` powershell
#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\Windows\NTDS" `
-DomainMode "WinThreshold" `
-DomainName "maanantai.intra" `
-DomainNetbiosName "MAANANTAI" `
-ForestMode "WinThreshold" `
-InstallDns:$true `
-LogPath "C:\Windows\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\Windows\SYSVOL" `
-Force:$true

```

## DNS-palvelin
AD:n asennus lisää automaattisesti DNS-roolin ja tekee tarvittavat vyöhykkeet (zone) ja auktorisoi DNS-palvelimen AD-palveluun.
DNS forwarders-palvelimet määritellään käsin. VMWare-ympäristössä ensimmäinen Forwarder-palvelin on WMVaren DNS-palvelin '192.168.196.2'


