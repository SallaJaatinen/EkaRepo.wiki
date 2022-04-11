# NAT-verkko
Oletuksena uudet virtuaalikoneet käyttävät NAT-verkkoa. Koulussa kaikissa koneissa NAT-verkon osoitesarjana on 192.168.196.0/24 verkko. NAT-verkon koneet liikennöivät internettiin käyttämällä oikean koneen ip-osoitetta.

# NAT-verkko ilman VMWare DHCP-palvelua
Koulussa on valmiiksi rakennettu verkko VMNet 9, jossa on NAT-palvelu, mutta ei DHCP-palvelinta, jolloin siihen voi rakentaa oman DHCP-palvelimen. Verkko käyttää osoitesarjaa 192.168.192.0/24
![VMWareNet9 drawio](https://user-images.githubusercontent.com/101089925/162727453-571b5033-d5b6-473e-b804-fd87a1acfd7d.png)
u