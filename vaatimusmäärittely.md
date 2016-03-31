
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

* [Ominaisuus 1: Videopuhelu](ominaisuus 1)

* [Ominaisuus 2: Etäruokinta](ominaisuus 2)

* [Ominaisuus 3: Yksinkertainen käyttö](ominaisuus 3)

* [Ominaisuus 4: Lisälaitteet](ominaisuus 4)

* [Ominaisuus 5: Kustomointi](ominaisuus 5)

* [Ominaisuus 6: Aktiivisuusseuranta](ominaisuus 6)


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


