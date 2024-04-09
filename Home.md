# TCP/IP-verkon periaate

![DIGI KAAVIO drawio](https://github.com/50904/Verkko/assets/156064167/b3950ffb-7900-4c9b-add9-73e8e3e995f7)

Kuvassa on kuvattu verkon ydinpalvelut yhden luokassa olevan koneen kannalta. Kone on Windows 11- käyttöjärjestelmää käyttää työasema. Kaaviossa on koneen TCP/IP-asetusten ikkuna ja siihen liittyvät palvelimet, joiden IP-osoitteet on saatu DHCP-palvelemilta.

## DHCP-palvelu
Nykyaikaisissa koti- ja tietoverkoissa tyäasemat saavat tarvitsemansa asetukset ** Dynamic Host Configuration Protocol** -protokollaa (DHCP) kääyttävältä palvelimelta. Se antaa tyypillisesti seuraavat asetukset

* IP-osoite
* IP-osoitteen verkon- ja koneosaan jakava verkkopeite (maski)
* Lähimmän reitittimen IP-osoite eli ns. oletusyhdyskäytävä (Default Gateway)
* Internet- nimipalvelimet (Domain Name Service, DNS) IP-osoitteet

Asetuksissa voi olla myös runsaasti muita koneen toimintaan vaikuttavia asetuksia, muuta yleensä luetellut asetukset riittävät. Nykyisin on käytössä rinnakkain IPv4 ja IPv6 osoitteet. Palvelin voi jakaa molempia useimmin ainoastaan IPv4 osoitteita.

## DHCP-palvelun toiminta
Käynnistyessään työasema lähettää kaikille lähiverkon koneille osoitetun **DHCP Discorvert**-viestin. Jos verkosta löytyy DHCP-palvelin, se vastaa viestiin **DHCP offer**-viestillä, joissa se tarjoaa koneelle IP-asetuksia. Viestin saatuaan työasema lähettää**DHCP Request** viestin, jolla on tilaa tarjotut asetukset. Lopullisesti asetukset ovat käytettävissä, kun DHCP-palvelin vahvistaa ne **DHCP Acknowledgement**-viestillä.

Työasema saa asetukset käyttöönsä vain määräajaksi (lease time) joka vaihtelee puolesta tunnista useisiin vuorokausiin. Kun puole määräajasta on kulunut, työasema yrittää uusia saamansa asetukset lähettämällä DHCP Request- viestin. Jos palvelin vastaa siihen DHCP Acknowledgement - 
viestillä asetusten käyttö voidaan jatkaa. Jos palvelimen asetuksia on muutettu, se vastaa **DHCP Not Acknowledgement** -viestillä. Silloin vanhojem asetusten käyttöä ei voi enää jatkaa ja asetusten haku alkaa alusta. Näin tehdään myös jos palvelimelta ei saada mitään viestiä.