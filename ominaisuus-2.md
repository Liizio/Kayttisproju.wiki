# Ominaisuus Etäruokinta

* Ominaisuuden vastuuhenkilö: Antti Tuovinen
* Status Hyväksytty

### Kuvaus

Erillisesti ostettava Petcapsule ruokalisälaitteen avulla voi ruokkia lemmikkiä etänä. Ruokinta voi tapahtua joko manuaalisesti tai ajastettuna.


### Käyttötapaukset (Use Cases)

Täitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Use Case 1](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/pohja-kayttotapauskuvaus.md)
* [Use Case 2](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/pohja-kayttotapauskuvaus.md)


### Alustavat käyttäjätarinat (User Storys)

* _Käyttäjänä haluan, että voin olla varma eläimeni saavan antamani ruuan._
* _Käyttäjänä haluan, että tiedän milloin ruokavarasto pitää täyttää katsomatta itse fyysisesti ruokavarastoon, sillä kauppa on kaukana ja haluan nähdä ruuan määrän työpäivän aikana kännykästä._
* _Ylläpitäjänä haluan, että ruuan määrän voi valita tarkasti, jolloin lemmikin yli- tai aliruokinta ei ole meidän virhe._
* _Käyttäjänä haluan, että asettamani automaattiset ruuanjakopäivät ovat tarkkoja ja varmasti tallessa, esimerkiksi lomamatkallani Karabian saarilla, jolloin en voi katsoa tilannetta joka päivä._
* _Käyttäjänä haluan, että ruokavarasto on hyvin suojattu minun dobermanniltani, sillä hän on erittäin tarkka löytämään ruuat ja hajoittamaan heppoiset paperiset ruokapussit._

### Käyttöliittymänäkymä/mock

https://www.fluidui.com/editor/live/preview/p_abd42ddae12a40f731652bf601ea3437.1459430623681

### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Ruokavaraston tilanteen tarkistus
* Automaattisen ruuanjaon asetus
* Manuaalinen ruuanjakomahdollisuus
* Käyttäjä voi määritellä, kuinka paljon ruokaa hän haluaa jakaa
* Virhetilanteessa käyttäjän varoittaminen
* Äänimerkin antaminen lemmikille, kun ruuanjako on aloitettu

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Ruokavarasto suojattu lemmikiltä
* Ruuan jakaminen 50g tarkkuudella
* Ajastuksen toimiminen 1 minuutin tarkkuudella
* Ajastuksien varmuuskopiointi palvelimilla

### Ominaisuuteen liittyvät rajaukset

* Ajastuksen voi enintään asettaa 3 vuotta etukäteen


### Testauksessa huomioitavaa:





