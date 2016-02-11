
## Käyttäjätunnuksen luominen

Yleiskuvaus	Kuvataan lyhyesti mikä on käyttötapauksen tarkoitus/ tehtävä. 
Esim. Käyttäjä lisää, muuttaa tai poistaa tietoja

## Kuva

![](https://www.lucidchart.com/publicSegments/view/aecef620-9bc6-4e9f-be0e-8f13d1fd8e01/image.png)

###Laatija: Liizio

  * 4.2.2015 ver. 1.0
  * Prosessi: Laitteen käyttöönottoprosessi
	
### Käyttäjäroolit	

  * rooli 1: Käyttäjä
  * rooli 2: Järjestelmä

### Esitiedot/ehdot	

  * Kuvataan käyttötapauksen esiehdot, kuten esim. mitä järjestelmä tietää, mitä tietoja järjestelmä tarvitsee, mitä pitää olla tehtynä, mitä käyttötapaus olettaa, missä tilassa järjestelmä on, jotta käyttötapaus voidaan suorittaa. 	
  * Esim. Käsittelijä on kirjautunut järjestelmään omilla tunnuksillaan. Käsittelijä on syöttänyt asiakasnumeron järjestelmään. Järjestelmä on hakenut asiakkaan tiedot asiakastietokannasta ja avannut ne käsittelijälle.

### Käyttötapauksen kuvaus

  * 1. Käyttäjä painaa login -nappulaa Petcapsule -sivustolla.
  * 2. Käyttäjä valitsee käyttäjätunnuksen, salasanan ja muut profiilia varten tarvittavat tiedot.
  * 3. Järjestelmä tarkastaa, että edellä annetut tiedot ovat oikein, ja että salasana on sopiva.
  * 4. Käyttäjältä kysytään vahvistusta annetuista tiedoista.
  * 5. Järjestelmä tallentaa tarvittavat tiedot tietokantaan.
  * 6. Järjestelmä lähettää aktivointiviestin käyttäjän sähköpostiin.
  * 7. käyttäjä aktivoi tunnukset saamansa linkin kautta.


### Poikkeukset
 
   * P1 valittu käyttäjätunnus/salasana on jo käytössä, käyttäjää kehotetaan vaihtamaan tunnus/salasana.

   * P2 Järjestelmä huomauttaa käyttäjän tietojen virheellisyydestä. Järjestelmä kehottaa käyttäjää korjaamaan virheet.
   * P3 Käyttäjä ei onnistu aktivoimaan tunnuksia. Tunnus poistuu järjestelmästä määräajan kuluttua.
	
### Lopputulos	

Asiakkaan tiedot on lisätty järjestelmään, ja ne on aktivoitu. Käyttäjä voi nyt hallita tiliään.

### Käyttötiheys

Uusien käyttäjien määrää on hankala arvioida, mutta parhaassa tapauksessa on lienee syytä varautua jopa satoihin uusiin tileihin /pvä.