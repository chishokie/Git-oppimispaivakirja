# Oppimispäiväkirja: Git projektissa

__Mitä hyötyä voisi olla versionhallinnasta, jos kehität projektia yksin?__

Jos kehität projektia yksin, versionhallinta voi olla hyötyä siten, että siitä näkee helposti projektin kaikki versiot, eikä uudet erilliset muutokset vaikuttaisi heti projektiin. Tällöin käyttäjät pystyisivät käyttämään vielä vanhempaa versiota vaikka uutta versiota on alettu jo tekemään. Versionhallinnasta pystyy myös hakemaan eri versioita esimerkiksi jos uudempi versio todettaisiinkin huonommaksi.

__Mitä hyötyä voisi olla versionhallinnasta, jos projektissa on useita kehittäjiä?__

Jos projektissa on useita kehittäjiä, versionhallinta auttaa siinä, että jokainen voi koodata omia haarojaan. Myös uudet muutokset voi helposti pullata ja näkee mitä kaikkea muut kehittäjä ovat jo koodailleet. Commiteistan näkee myös tiivistetysti kaikki lisätyt elementit tai aiheet, jolloin on helppo jatkaa siitä mihin toinen kehittäjä on jäänyt.

__Miten järjestäisit projektitiimin versionhallinnan 3-4 hengen ohjelmistoprojektikurssilla? Laadi tiimiläisille lyhyt ohje, miten projektissa toimitaan.__

Projektissa käytetään Git-versionhallintaa ja yhteistä etärepositoriota. Päähaarassa on aina toimiva versio, eikä siihen tehdä suoria muutoksia. Ennen työn aloittamista haetaan aina uusimmat muutokset.  Jokainen uusi ominaisuus tai korjaus tehdään omassa haarassa, josta muutokset yhdistetään päähaaraan. Muutokset tallennetaan pieninä committeina, joissa on selkeät viestit.

__Kommenttini opintojaksosta, esim. sisällöstä, materiaalista, työmäärästä, hyödyllisyydestä, työmäärästä. Mitä toivoisit olevan enemmän, mitä vähemmän?__

Materiaalit olisivat voineet olla erillisessä paikassa esim powerpoint pdf muodossa, jolloin niitä olisi ollut helpompi seurata. Itse tehtävien ohjeet olivat hyvin epäselkeitä, joten ne olisivat voineet olla selkeemmin selitettyjä, etenkin jokaisen vaiheen odotettu tulos.

Kun tehtävissä oli kohtia, joissa piti tehdä omia muutoksia, kuten lisätä tiedostoja, pitäisi sanoa että ei kannata lisätä saman nimisiä tiedostoja mitä tulevaisuudessa projektiin lisätään (kuten styles.css ja scripts.js), ettei botti mene näistä sekaisin. Oppilas ei voi tietää, nämä kyseiset tiedostot lisätään tulevaisuudessa.

Myös harjoitus 6 kohdassa 5 pitäisi erikseen ilmoittaa, että botti lisää uudet toiminnallisuudet kahdessa eri osassa. Jouduin tekemään kaksi eri committia ja pushata ne ennen kuin botti suostui lisäämään kellotaulun... Näiden kahden kommitinkin jälkeen jouduin kahteen kertaan ajaa git pull komennon ennen kun viimeisimmät botin muutokset tulivat. En tiedä johtuko tämä sitten siitä että botti ei osannut lisätä uutta toiminnallisuutta niin nopeasti. Johtui mistä vaan niin tälläiset asiat pitäisi kertoa tehtävän annossa, miten ja milloin botti reagoi ja antaa omat muutoksensa, nyt se oli hyvin epäselkeä/rikki. Myös harjoitus 7 kohdat 2-5 olivat aika epäselvät.