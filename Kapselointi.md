# Verkkomallit
Tietoliiketeessä käytettynä useita erilaisa standardeja määrittelemään sitä, missä muodossa dataa pitää lähettää ja vastaanottaa. Kansainvälisellä standardointijärjestö ISO:lla (International Standardisation Organisation) on ns. viitemalli (reference model), johon viitataan kun halutaan kuvata verkkojen ja ohjelmistojen toimintaa. Perustavoitteena on modulaarinen rakenne, jossa sovelluksen eri osat hoitavat tarkasti rajattuja toimintoja puuttumatta toisen osan toimintoihin.
Menetelmässä käytetään nimitystä **kapselointi** (encapsulation). 

## OSI-malli
ISO:n OSI-malli (Open Systems Interconnection Reference Model) sunniteltiin alunperin standardiksi, mutta käytännössä se on viitekehys toimintojen kuvaaminen. OSI-malli koostuu 7 kerroksesta, joista kukin hoitaa yhden tehtävän. TCP/IP ei ole mallin mukainen, mutta useimmissa dokumenteissa viitataan vastaaviin OSI-kerrosten numeroihin, jolloin niiden summittaisesta osaamisesta on hyötyä.

| Numero | Englanti | Suomi | Tehtävät | Laite|
|---|---|---|---|---|
7 | Application | Sovellus | Varsinaiset ohjelmiston toiminnot | Tietokone
6 | Presentation | Esitystapa | Koodijärjestelmät, pakkaus ja salaus | tietokone
5 | Session | Istunto | Kirjautuminen ja käyttäjähallinta | Tietokone
4 | Transport | Kuljetus | Miten datavirta pilkotaan lähetysyksiköiksi | Tietokone
3 | Network | Verkko | Miten reititys ja liikenteen priorisointi hoidetaan | Reititin
2 | Datalink | Siirtoyhteys | Lähiverkkoliikenteen kehysten muodostus | Kytkin ja verkkokortit / tukiasemat
1 | Physical | Fyysinen | Kaapelit, liittimet ja sähköiset arvot | Yleiskaapelointi (EN50173 standardi)

Tietokoneen ohjelmiston avulla toimivia keroksia kutsutaan isäntäkerroksiksi (host layers) ja laitteiston avulla hoidettavista kerroksista 
nimityksiä media ja medium layers. Kotoinen termi on rautataso ja rautakerrokset joiden toiminnot hoidetaan verkon aktiivilaitteiden ja kaapeleiden 
avulla.

## TCP/IP-malli
TCP/IP-sovelluksissa ei ole tehty selkeää jakoa sovelluksen, esitystavan ja istunnon välillä, vaan ohjemoija saa ratkaista asiat haluamallaan tavalla.
Käytännössä OSI-malli ajatukset näkyvät useimissa käytännön ratkaisuissa.

| Numero | Englanti | Suomi | Tehtävät | 
|---|---|---|---|
4 |Application | Sovellus | Kaikki sovellukseen liittyvät ohjelmistokomponentit
3 |Transport | Kuljetus | Pakettien muodostus, tarvittaessa kättelyt ja kuittaukset 
2 |Internet | Internet | Verkkojen välinen tietoliikenne: reititys, priorisointi ja hallinta
1 |Link | Linkki | OSI:n siirtoyhteys ja fyysinen kerros yhdistettynä -> Ethernet

OSI-mallin kerrokset kuitenkin löytyvät useimpien sovellusten protokollapinoja tutkittaessa, esim. suojattu web-liikenne
Unicode, HTML, HTTPS ovat esitystapaan vaikuttavia määrityksiä, käyttäjien tunnistautumisessa taas käytetään vakiintuneita kirjastoja. 

### Kuljetuskerros
Kuljetuskerroksella valittavissa on kaksi eri protokollaa. TCP (Transmission Control Protocol) on tarkoitettu suurempien tietomäärien lähettämiseen. Siinä työasema ja palvelin suorittavat esin ns. kättelyn (hands shaking) jossa 
molemmin puolin annetaan lupa datan lähettämiseen. Protokollassa on mekanismi kerrallaan lähetettävän datan maksimimäärästä sopimiseen ja saadun datan kuittaamiseksi vastaanotetuksi. Internetissä lähetetyt datapaketit voivat tulla vastaanottajalle eri reittejä ja eri järjestyksessä kuin ne on lähetetty. Protokollaan käytettäessä ne saadaan alkuperäiseen järjestykseen ja kadonneet paketit pyydetään lähettämääm uudelleen.  

Kun halutaan lähettää lyhyitä viestejä, joiden perillemenoa ei tarvitse varmistaa, käytetään **UDP**-protokollaa (User Datagram Protocol). Se on ns. yhteydetön protokolla, jossa datan lähettämisestä ei sovita erikseen. Se vain lähetetään vastaanottajalle. Myöskään mitään kuittausmekanismeja tai pakettien uudelleen järjestämistä ei tehdä. DNS-palvelin on esimekki tätä protokollaa käyttävästä sovelluksesta. Lähetetään lyhyitä kysymyksiä ja saadaan lyhyitä vastauksia.

# Kapselointi
Verkkokeskeisten (Network Centric) sovellusten suunnitteluun ja ohjelmointiin liittyy olennaisesti kapselointi (encapsulation). Siinä sovelluksen
datasiirtoon osallistuvat komponentit käsittelevät ainoastaan omaan toimiintaansa liittyviä tietoja lukematta tai muuttamatta kaikkea siirrettävää dataa.
TCP/IP-mallin mukainen kapselointi kuvataan yleensä seuraavasti:

![draw io_P9f8O6xxRA](https://github.com/50904/Verkko/assets/156064167/aca6d1e4-c92e-466b-ac18-7927b99dff39)

Sovellus haluaa lähettää dataa. Kuljetuskerrokset protokolla lisää dataan omat tietovirran pilkkomiseen ja tiedon perillemenon varmistamiseen liittyvät 
tiedot. Verkkokerroksen protokolla lisää tarvittavat loogiset (IP) osoitteet ja muut verkkojen välisen tietoliikenteen edellyttämät tiedot.
Lähiverkkoliikennettä varten verkkokortti lisää tähän tarvittavat fyysisesti (MAC) osoitteet ja muut lähiverkon kannalta olennaiset tiedot.

Kunkin kerroksen lisäämiä tietoja kutsutaan otsakkeiksi (header). Yleistermiä puhutaan yleisesti paketeista (packet) tai käytetään lyhennettä **PDU**
(Protocol Data Unit). TCP/IP-maailmassa Ethernet-verkkokortin pakettia kutsutaan kehykseksi (frame), IP-pakettia IP-tietosähkeeksi (IP datagram). TCP-pakettia kutsutaan segmentiksi (segment) ja UDP-PAKETTIA UDP-tietosähkeeksi (UDP datagram).

Kun data tulee vastaanottavalle laitteelle, verkkokortti lukee Ethernet-kehyksen tiedot, ja poistaa siihen liittyvät otsakkeet. Verkkokerroksen ohjelmisto lukee IP-otsakkeet ja poistaa ne. TCP- tai UDP-ohjelmisto lukee ja poistaa kuljetuskerroksen otsakkeet. Varsinainen sovellus käsittelee jäljelle jääneen datan.

## Ethernet kehys

![draw io_Czxac0f1BQ](https://github.com/50904/Verkko/assets/156064167/79fe05ed-a045-4663-a8bc-5b71939fd0cd)

Ethernet-kehys alkaa ns. tahdistuskuviolla, jonka tarkoituksena on kertoa, että kyseessä on kokonainen kehyksen alku, eikä esim. viallinen kehys. Siinä on vuorotellen 1- ja 0-bittejä tietty määrä. Seuraava tieto on vastaanottavan koneen fyysinen osoite. Ethernetissä tämä MAC-osoite on 48 bittiä pitkä.
24 ensimmäistä bittiä on valmistajatunnus ja loput verkkokortin 24 bittiä sarjanumero. Esitystapana heksadesimaalinumerot. DSAP ja SSAP ovat numerokoodeja, jotka kertovat mitä verkkokerroksen protokollaa Ethernet-kehys kuljettaa. Nykysin se on lähes poikkeuksetta IP-protokolla. Nykyaikana DSAP ja SSAP sisältävät saman numeron.

## IP-datagrammi

![draw io_AjrOHnbBig](https://github.com/50904/Verkko/assets/156064167/d266431c-3ac0-40ec-8d8d-d69295adfa67)

IP-tietosähkeessä tärkeimpiä tietoja ovat vastaanottajan ja lähettäjän loogiset (IP) osoitteet. Internetin luonteesta johtuen paketit voivat saapua perille eri järjestyksessä kuin ne on lähetetty. Tästä syystä paketit on numeroitu, jolloin ne voidaan järjestää oikeaan järjestykseen vastaanottopäässä.
Pitkissä datasiirroissa saatetaan joutua pilkkomaan dataa pienempiin yksiköihin matkan varrella. Reitittimet huolehtivat tästä.
Lippujen avulla ilmoitetaan pilkkomisesta ja lähettäjä voi myös kieltää sen lippujen avulla. **TTL** (Time To Live) määrittelee kuinka monen reittimen yli paketti saa kulkea. Tämä mekanismi estää virheellisen osoitteen omaavien pakettien loputtoman kiertämisen internetin reittimien välillä.
Windows-koneissa oletus on 128. Seuraavan tason protokolla on mumerokoodi, joka kertoo, mitä IP-datagrammi kuljetta sisällään. Yleensä se on TCP tai UDP. 
Ping-komentoa käytettäessä se olisi **ICMP** (Internet Control Message Protocol).

## TCP-segmentti

![draw io_9GFVeocAGf](https://github.com/50904/Verkko/assets/156064167/399c99e2-3e72-48b1-aac6-0eaa1efcb8a2)

Porttinumeroiden perusteella kerrotaan, mille sovellukselle data on menossa. Pakettinumerolla (segmenttinumerolla) hallitaan kuljetuskerroksen tasolla
datavirran pilkkomista lähetysyksiköihin, jotka reitityksessä voivat tulla välillä hitaammin ja välillä nopeamiin perille. Tästä syystä pakettien järjestys voi muuttua. Kuittausella kerrotaan, että suurin sallittu datamäärä on otettu vastaan ja lisää saa lähettää. Ikkunakoon (Window size) avulla ilmoitetaan lähettäjälle kuinka paljon dataa pystytään sillä hetkellä ottamaan vastaan ja käsittelemään. Lipuilla ilmoitetaan erilaisia asioita, jotka liittyvät yhteyden avaamiseen ja sulkemiseen. 

