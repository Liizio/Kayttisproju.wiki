
#PetCapsule -palvelun vaatimusmäärittely

Dokumentin versionumero 1.2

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

![placeholder](https://www.lucidchart.com/publicSegments/view/d760936a-faba-44c1-a900-a6c4e4b65ed4/image.png)

### Asiakaspolku käyttöönotto [Profiili 1:n](JarnoPurnu) näkökulmasta

![](https://camo.githubusercontent.com/369bafade9d4aa6cdc858454056063c2cb5f170a/68747470733a2f2f7777772e6c7563696463686172742e636f6d2f7075626c69635365676d656e74732f766965772f62623635393563332d353931322d343032632d613166652d3838363534303162366433392f696d6167652e706e67)


### Asiakaspolku lisälaitteen hallinta [Profiili 4:n](Matias) näkökulmasta
![](https://www.lucidchart.com/publicSegments/view/0fbc870c-466d-47d1-82ab-be8f8e09d852/image.png)

## Tärkeimmät piirteet/ominaisuudet (Features)

* [Ominaisuus 1: Videopuhelu](ominaisuus 1)

* [Ominaisuus 2: Etäruokinta](ominaisuus 2)

* [Ominaisuus 3: Yksinkertainen käyttö](ominaisuus 3)

* [Ominaisuus 4: Lisälaitteet](ominaisuus 4)

* [Ominaisuus 5: Kustomointi](ominaisuus 5)

* [Ominaisuus 6: Aktiivisuusseuranta](ominaisuus 6)


## Käyttötapaukset

### Use case Tilin luomisesta ja hallinnasta

* [Tilin luominen ja aktivoiminen](Usecase_1_1)
* [Salasanan vaihto](Usecase_1_2)
* [Kirjautuminen](Usecase_1_3)

### Use case ruokalisälaitteen hallinnasta
* [Ruuan määrän tarkastus](Usecase_2_1)
* [Ruuan jakaminen](Usecase_2_2)
* [Automaattisen ruuanjaon asettaminen](Usecase_2_3)

### Toiminnalliset vaatimukset 

| Vaatimus ID | Kuvaus | Vastuualue |
|:-----:|:-----:|:-----:|
|VT001| Videoyhteyden saa tietokoneilla ja mobiililaitteilla | Videoryhmä |
|VT002| Käyttäjä näkee ruudulla videoyhteyden lopettamisen mahdollistaman napin | Videoryhmä |
|VT003| Videon laatu voi muuttua internetyhteyden nopeuden mukaan | Videoryhmä |
|VT004| Ruokavaraston tilanteen tarkistus | Ruokalisälaite |
|VT005| Automaattisen ruuanjaon asetus | Ruokalisälaite |
|VT006| Manuaalinen ruuanjakomahdollisuus | Ruokalisälaite |
|VT007| Käyttäjä voi määritellä, kuinka paljon ruokaa hän haluaa jakaa | Ruokalisälaite |
|VT008| Virhetilanteessa käyttäjän varoittaminen | Ruokalisälaite |
|VT009| Äänimerkin antaminen lemmikille, kun ruuanjako on aloitettu | Ruokalisälaite |
|VT010| Lisälaite yhdistetään Petcapsuleen yhdellä johdolla | Lisälaitetiimi |
|VT011| Sovelluksessa on erillinen lisälaite valikko, jossa näkee kaikki yhdistetyt lisälaitteet ja niiden toiminnot| Lisälaitetiimi |
|VT012| Petcapsule tunnistaa lisälaitteen automaattisesti | Lisälaitetiimi |
|VT013| Petcapsule mobiilisovelluksen on toimittava Android 2.0:lla ja uudemmilla | Mobiilitiimi |
|VT014| Käyttöliittymä ja ohjeet yleisimmillä kielillä | Käyttisryhmä |
|VT015| QR-koodi rekisteröinti mahdollista | Käyttisryhmä |
|VT016| Käyttöliittymä suurikokoinen ja skaalautuva | Käyttisryhmä |
|VT017| Monimutkaisemmat ominaisuudet piilossa peruskäyttäjältä | Käyttisryhmä |
|VT018| Tarjolla Erikokoisia Petcapsuleja eri kokoisille eläimille | Kustomointiryhmä |
|VT019| Monia erilaisia lisälaitteita | Kustomointiryhmä |
|VT020| Kustomointimahdollisuus myös erilaisten värien muodossa | Kustomointiryhmä |
|VT021| Lisälaitteiden asennus onnistuu helposti | Kustomointiryhmä |
|VT022| PetCapsuleen on asennettavissa suoraan erilaisia leluja eri eläimille | Kustomointiryhmä |
|VT023| PetCapsulen sisustus on kustomoitavissa erilaisilla matoilla ja muilla koristeilla | Kustomointiryhmä |
|VT024| PetCapsulen valaistus on muutettavissa erilaisilla valoilla | Kustomointiryhmä |
|VT025| Tarjolla Erikokoisia Petcapsuleja eri kokoisille eläimille | Kustomointiryhmä |
|VT026| Kamera aktivoituu, kun elikko liikehtii | Videoryhmä |
|VT027| Käyttäjä voi myöhemmin katsella eläimen liikkeitä sovelluksen kautta | Videoryhmä |
|VT028| Klippejä voi jakaa sosiaaliseen mediaan suoraan sovelluksen kautta | Videoryhmä |
|VT029| Klippien poisto ja tallennus toimii suoraan sovelluksen kautta | Videoryhmä |


### Ei-toiminnalliset vaatimukset 

| Vaatimus ID | Kuvaus | Vastuualue |
|:-----:|:-----:|:-----:|
|VET001| Videoyhteys on 60 FPS | Videoryhmä |
|VET002| Videon viive on alle sekunti | Videoryhmä |
|VET003| Äänen bitrate on vähintään 64 kbps | Videoryhmä |
|VET004| Videon bitrate on vähintään 500 kbps | Videoryhmä |
|VET005| Videopuhelu tallennetaan Petcapsulen palvelimille 30 päiväksi | Videoryhmä |
|VET006| Ruokavarasto suojattu lemmikiltä | Ruokalisälaite |
|VET007| Ruuan jakaminen 50g tarkkuudella | Ruokalisälaite |
|VET008| Ajastuksen toimiminen 1 minuutin tarkkuudella | Ruokalisälaite |
|VET009| Ajastuksien varmuuskopiointi palvelimilla | Ruokalisälaite |
|VET010| Lisälaitteen tunnistamisessa kestää alle 10 sekuntia| Lisälaitetiimi |
|VET011| Lisälaite toimii USB:n kautta saamalla virralla | Lisälaitetiimi |
|VET012| Lisälaite kommunikoi Petcapsulen kanssa USB:n kautta| Lisälaitetiimi |
|VET013| Johto on hyvin suojattu lemmikkejä vastaan| Lisälaitetiimi |
|VET014| Käyttöliittymän tulee toimia jouhevasti vanhoillakin laitteilla | Käyttisryhmä |
|VET015| Kaikki Lisälaitteet ovat suoraan yhteensopivia erilaisten PetCapsuleiden kanssa | Kustomointiryhmä |
|VET016| Lelut ja koristeet eivät saa haitata Petcapsulen normaalia toimintaa | Kustomointiryhmä |
|VET017| Kaikkien virallisten PetCapsule lelujen/koristeiden/lisälaitteiden täytyy olla ehdottoman turvallisia eri lemmikeille | Kustomointiryhmä |
|VET018| Käyttöliittymän tulee toimia jouhevasti vanhoillakin laitteilla | Videoryhmä |
|VET019| Videokuva käyttää H.264 enkoodausta | Videoryhmä |
|VET020| Järjestelmä tallentaa klippejä elikon liikkeistä, ja säilyttää niitä määräajan laitteen muistissa | Videoryhmä |
|VET021| Palvelimilla pitää olla hyvät suojaukset palvelunestohyökkäksiä vastaan | Sysadmin |






## [Riskit](Riskit)  (Risks)


