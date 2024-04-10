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