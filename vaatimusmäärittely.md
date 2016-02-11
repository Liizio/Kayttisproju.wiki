
#PetCapsule -palvelun vaatimusmäärittely

Dokumentin versionumero 0.1.337 alpha, like its makers.

### Materiaalin luokittelu

Julkinen

### Oikeudet

Liizio & anttuov

## Johdatus

  * Vaatimusmäärittely petCapsule -palvelun toiminnasta. 

### Lyhyt tuote/palvelukuvaus/asiakastarina

  * PetCapsule on palvelu, jonka ideana on myydä lemmikinomistajalle PetCapsule -laite, jolla voi kommunikoida lemmikin kanssa. PetCasuleita tarjotaan useita erilaisia erilaisille lemmikeille, ja siihen voi myös hankkia erilaisia lisälaitteita.

### Tilaaja
Narsuman

### Toimittaja

  Tm. LIIZIO&ANTTUOV&co. RY OY LTD. 

### Aikataulu

| Etappi | Alkaa | Loppuu | | | 
|:-----:|:-----:|:-----:|:-----:|:-----:|
| Profiiliasiakastapaamiset | 10.1.2016 | 16.1.2016 |  | P3 |
| Sidosryhmä tapaaminen | 12.2.2016 | |  | P4 |
| Esi-katselmointi | 25.3.2016 | |  | P1 |
| Vaatimusmäärittely luovutetaan | 28.4.2016 | 12.4.2016 |  | P1 |

## Palvelun/ohjelmiston tunnistetut sidosryhmät ja asiakkaat (Stakeholders and customers) 


### Sidosryhmät (Stakeholders)

* https://en.wikipedia.org/wiki/Stakeholder_analysis
* [Mikä ihmeen sidosryhmä?](https://fi.wikipedia.org/wiki/Sidosryhm%C3%A4)
* Kuka on kiinnostunut tuotteesta tai kenellä on sanansa sanottavana liittyen tuotteen kehittämiseen ?

Sidosryhmät (esimerkkejä)

* [Linkki sidosryhmän omaan sivuun]()
* Mungo consulting Oy, Palvelun tarjoaja
* RahoittajaA, yrityksen osakas, Bankoman Oy, osakkeen omistaja 55 %
* RahoittajaB, Yrityksen osakas, Mauri Bosse, omistaa 5 %
* TuotantotiimiA, em. yrityksen työntekijät, Kalle, Kille, Pelle ja Pöppö
* SuurAsiakasA, NordMan Oy, yritysasiakas
* SuurAsiakasB, Bill Cates Ikkunatehdas, yritysasiakas
* Bad Man, kiusantekijä
* Snake Consulting Oy, kilpailija

Tunnistetut asiakasprofiilit 

## Asiakasprofiilit (Customer Profiles)

* [Profiili 1 - Jarno Purnu](JarnoPurnu)
* [Profiili 2 - Olga Tammimäki](Olga)
* [Profiili 3 - Simo Selin](Selin)
* [Profiili 4 - Matias Moilanen](Matias)
* [Profiili 5 - Maija Laatikka](Maija)
* [Profiili 6 - Kalervo Pulsu](Kalervo)
* [Profiili 7 - Mauri "Sad Frog" L****n](SadFrog)
* [Profiili 8 - Jamppa K. Ukka](Jamppa)
* [Profiili 9 - Eliisa Avanto](Eliisa)

  


## Sidosryhmäkartta (Stakeholder map)

![placeholder](https://www.lucidchart.com/publicSegments/view/084f6f64-91c4-4039-89f8-678242fb0576/image.png)

## Yleinen palvelun asiakaspolku (General Customer Journey)

![](https://www.lucidchart.com/publicSegments/view/bb6595c3-5912-402c-a1fe-8865401b6d39/image.png)

## Palvelun osa-aluejako (Service Domain areas)

Millaisiin osa-alueiseiin voidaan ohjelmisto/palvelu voidaan jakaa.

Onko olemassa erilaisia tuoteversioita eri ympäristöihin, mitä?

  * Työpöytäversio ?
  * Mobiiliversio ?
  * Kenttäversio  

ohjelmiston osa-alueita/lohkoja?

  * Hallintapaneeli ?
  * Tietokanta-palvelut ?
  * Käyttöliittymät ?
  * Autentikointi ?
  * Laskutus ?

## Tärkeimmät asiakaspolut (Customer Journey Maps) valituiden asiakasprofiilien näkökulmasta

  * Tarkennetaan kuvausta tehtävän mukaisesti ?

### Asiakaspolku käytöönotto [Profiili 1:n](JarnoPurnu) näkökulmasta

![](https://www.lucidchart.com/publicSegments/view/bb6595c3-5912-402c-a1fe-8865401b6d39/image.png)
### Use case Tilin luomisesta ja hallinnasta

![](https://www.lucidchart.com/publicSegments/view/aecef620-9bc6-4e9f-be0e-8f13d1fd8e01/image.png)
* [Tilin luominen ja aktivoiminen](Usecase_1_1)
* [Salasanan vaihto](Usecase_1_2)
* [Kirjautuminen](Usecase_1_3)

### Asiakaspolku lisälaitteen hallinta [Profiili 4:n](Matias) näkökulmasta
![](https://www.lucidchart.com/publicSegments/view/0fbc870c-466d-47d1-82ab-be8f8e09d852/image.png)

### Use case ruokalisälaitteen hallinnasta
![](https://www.lucidchart.com/publicSegments/view/03029284-b002-48aa-82fb-c94549b65a7c/image.png)
* [Ruuan määrän tarkastus](Usecase_2_1)
* [Ruuan jakaminen](Usecase_2_2)
* [Automaattisen ruuanjaon asettaminen](Usecase_2_3)

![](https://www.lucidchart.com/publicSegments/view/c53db8b4-091b-4c22-b9ac-23dfda31c784/image.png)



## Tärkeimmät piirteet/ominaisuudet (Features)

  * Kirjataan tärkeimmät ominaisuudet
  * Mitä ovat oleelliset ominaiduudet ?
  * [Tsekkaa MVP - Minimum Viable Product Features](https://en.wikipedia.org/wiki/Minimum_viable_product)

### Videopuhelu

  * Videoyhteys Petcapsuleen etänä Internetin kautta
  ## Vaatimukset
  * Viive alle sekunti
  * Pitää toimia tietokoneilla ja mobiililaitteilla
  * 60 FPS


### Etäruokinta

  * Ruokalisälaitteen avulla voi ruokkia lemmikkiä
  ## Vaatimukset
  * Ruuan määrän tarkistus
  * Automaattinen asetus
  * Ruokavarasto suojattu lemmikiltä

### Yksinkertainen käyttö

  * Helppo ja nopea ottaa käyttöön, kaikki osaa ;^).
  ## Vaatimukset
  * Käyttöliittymä ja ohjeet yleisimmillä kielillä
  * QR-koodi rekisteröinti mahdollista
  * Käyttöliittymä suurikokoinen ja skaalautuva
  * Monimutkaisemmat ominaisuudet piilossa peruskäyttäjältä

### Kustomointi

  * Erikokoiset Petcapsulet ja monipuoliset lisälaitteet.
  ## Vaatimukset
  * 4 Paikkaa eri lisälaitteille

## Käyttötapaukset

### Tärkeimmät käyttötapaukset kuvana

![](https://www.lucidchart.com/publicSegments/view/6994e113-aa9d-4eeb-ab5d-edc605b604ef/image.png)

### Käyttötapaus 1

   * [Rekisteröityminen](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Käyttötapaus 2

   * [Salasanan vaihto](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Käyttötapaus 3

   * [Esimerkki4](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Käyttötapaus 4

   * [Esimerkki4](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

## [Riskit](Riskit)  (Risks)

## Yleiset vaatimukset (Functional Requirements)

  * Tässä osiossa voidaan nostaa esiin huomioitavia tärkeitä vaatimuksia, jotka on hyvä pitää mielessä!

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|YVA0001| Palvelun täytyy toimia Android versiosssa 4.x alkaen | Tekninen | "ASAP"-tuotantotiimi | P1 |
|YVA0002| Palvelun täytyy toimia Windows Phonessa | totetutus |  "ASAP"-tuotantotiimi | P2 |
|YVA0003| Palvelun täytyy toimia Windows 95:ssa, koska johtajalla on moinen koneessaan! | totetuts |  "ASAP"-tuotantotiimi | P5 |

## Tunnistetut toiminnnalliset vaatimukset (Functional Requirements)

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAT0001|  | Toiminnnallinen | "ASAP"-tuotantotiimi | P1 |
|VAT0002| Käyttäjä voi tarvittaessa vaihtaa salasanansa | Toiminnnallinen |  "ASAP"-tuotantotiimi | P5 |
|VAT0003| Salasanan vaihdon jälkeen ei käyttäjän tarvitse kirjautua uudestaan | Toiminnnallinen |  "ASAP"-tuotantotiimi | P3 |

  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali


## Tunnistetut laadulliset /ei-toiminnalliset vaatimukset (Non-Functional Requirements)

  * [Esimerkkejä tietoturvavaatimuksista](https://confluence.csc.fi/display/oppija/10.+Tietoturvavaatimukset)

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAL0201| Palvelun pitää skaalatua hetkellisesti 1000 käyttäjälle | Skaalautuvuus | "ASAP"-tuotantotiimi | P1 |
|VAL0202| Palvelun saatavuus on oltava 99.1 % | Stabiilisuus |  "ASAP"-tuotantotiimi | P5 |
|VAL0203| Käyttäjän tiedot on salattavat | Tietoturva |  "ASAP"-tuotantotiimi | P3 |

  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali

### Käytettävyys

  * Mitä on otettava huomioon ?
  * Asiakkaan toiveet ?
  * Teknologiset osa-alueet/asiat, jotka vaikuttavat käytettävyyteen?

# Käyttöliittymä prototyyppi


### Prototyypin esittely

   * Linkit prototyyppi ympäristöön
   * Tarvittavat tiedot prototyypin tarkasteluun


## Palvelun/ohjelmiston arkkitehtuuri

  * Tämä osio voidaan sisällyttää osaksi teknistä suunnittelua. 
  * Vaatimusmäärittelyssä voi kuitenkin olla  hyvä tarvittaessa kuvata yleistä totetutusta ja siihen liittyviä ongelmakohtia
  

![](https://camo.githubusercontent.com/5c169deb4debb278bb6219208f577843075ddab3/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6179707170797376726831316133312f636f6e747269626f6172642d6172636869746563747572652e706e673f646c3d31)

   * [Esimerkki elävästä elämästä](https://confluence.csc.fi/display/OPHPALV/Koodistopalvelun+tekninen+dokumentaatio)




### Luokkaehdokkaat (Class proposal)

  * Yleensä osa tarkempaa suunnittelua
  * Voidaan viitata linkeillä...

  * Tunnistetut luokkaehdokkaat

![](https://www.lucidchart.com/publicSegments/view/16b2b5a7-f349-48bf-8efb-594521131e09/image.png)

### Luokkamalli (Class Diagram)

  * Ainoastaan karkea kuvaus tarpeen ?

![](https://www.lucidchart.com/publicSegments/view/c680dd6c-6e68-43b7-bf6c-421bbe21a17c/image.png)

### Toiminta kuvaus (Sequence Diagram)

  * Sekvenssikuvalla on aika kätevä esittää muutakin

![](https://en.wikipedia.org/wiki/File:CheckEmail.svg)

### Sijoittelunäkymä (Deployment diagram

  * Vaatimusmäärittelyssä tämä saattaa olla yksi hyödyllisimpiä UML-kuvauksia ?
  * Miten ohjelmisto/palvelu tulee karkeasti toimimaan osana vanhaa totetutusta..
  * Miten olemassa oleva järjestelmä tulee karkeasti toimimaan

![](https://www.lucidchart.com/publicSegments/view/6f727a36-f880-4dca-b5ac-133f6f860697/image.png)


## Riskiperustainen esi-testaussuunnitelma

### Tunnistetut riskit ja testikohtee

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve


##  Julkaisusuunnitelma ja priorisointi

Julkaisujärjestys ei aina ole lineaarinen. [Ks. Kriittinen polku](https://fi.wikipedia.org/wiki/Kriittinen_polku)
Joskus se saattaa tuntua siltä: [Release Plan](https://wiki.documentfoundation.org/ReleasePlan)


Toiminnallisuudet ja toteuttamisjärjestys

  * Ominaisuus 1 - Maaliskuu 2019
  * Ominaisuus 3 - Huhtikuu 2019
  * Ominaisuus 5 - Toukokuu 2019
  * Ominaisuus 2 - Syyskuu 2019
  *     


### Priorisointi 


  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali


## Standardit ja lähteet

  * ISTQB
  * IPMA
  * etc..



# Lähteet

# Lähteitä

  * https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely

