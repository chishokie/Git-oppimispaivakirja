# Oppimispäiväkirja: Paikallinen git

__Mikä osion tehtävissä oli vaikeaa ja mikä helppoa? Mikä auttoi minua oppimaan? Miten selvitin esteet?__

Aluksi oli vaikeaa ymmärtää koko aihe ja mitä tehtävissä piti tehdä, mutta kun pääsi vauhtiin loppu tuntui helpolta, myös tiedostojen muokkaus tuntui helpolta. Nyt kun tekee kolmatta kertaa koko tehtävää, niin ainakin alku on nyt tuntunut helpolta. Sain apua kaveriltani, jonka lisäksi kysyin myös ChatGPT:ltä apua tietyissä kohdissa. Kun on epäselvät ohjeet, ChatGPT osaa hyvin avata niitä ja mitä oikeasti tehtävässä pitää tehdä.

## Osiossa käyttämäni Git-komennot

| Komento | Kuvaus |
| --------| ------ |
| mkdir git-harjoitukset | Luo git-harjoitukset hakemiston |
| cd git-harjoitukset | Vaihtaa git-harjoitukset hakemiston oletushakemistoksi |
| git init | Aloittaa gitissä uuden pojektin |
| git status | Tarkistaa työtilan muutokset |
| echo "Tämä on testitiedosto" > test.txt | Luo test.txt tiedoston jossa lukee "Tämä on testitiedosto" |
| git add test.txt | Lisää test.txt seuraavaan talletukseen |
| git commit –m "Lisätty test.txt tiedosto" | Tallettaa ja kirjaa "Lisätty test.txt tiedosto" kommentin |
| git mv hello.html index.html | Nimeää hello.html tiedoston index.html tiedostoksi |
| git rm test.txt | Poistaa tiedoston test.txt |
| git log | Näkee commit historian |
| git log --stat | Näyttää commit historian ja tiedostojen muutokset |
| git tag harjoitus2 | Luo harjoitus2 nimisen tagin |
| git tag | Näyttää kaikki repositorion tagit |
| git restore --staged index.html | Poistaa index.html tiedoston staging alueelta |
| git commit -m "Tiedosto poistettu" | Tekee commitin kaikista muutoksista |
| git log --oneline | Näyttää commit historian tiivistetyssä muodossa |
| git revert HEAD | Peruutttaa viimeisimmän commitin |
| git checkout -b tyylit | Luo tyylit haaran |
| git checkout master | Vaihtaa master haaraan |
| git merge --no-ff tyylit | Yhdistää tyylit nykyiseen haaraan ilman fast-forward-mergea |
| git clone https://github.com/mruonavaara/git-oppimispaivakirja | Lataa oppimispäiväkirja repositorion |