# Oppimispäiväkirja: Hajautettu git

__Mikä osion tehtävissä oli vaikeaa ja mikä helppoa? Mikä auttoi minua oppimaan? Miten selvitin esteet, jotka vaikuttivat tehtävän suorittamiseen?__

Etärepositorion luonti GitHubiin oli helppoa, sillä olen aiemminkin luonut GitHubiin etärepositorion. Myös helppo käyttöliittymä ja vähäiset valintamahdollisuudet repositorion luonnissa helpotti vaihetta. Oppimispäiväkirja on tosi hämäävä, kun päiväkirjan eri vaiheet ovat eri haaroissa. Nyt kun teen kolmatta kertaa koko tehtävää, ymmärrän paremmin mistä ja miten päiväkirjan eri osat löytyvät. Myös tässä osassa ChatGPT auttoi huomattavasti, sillä se osaa selittää joka vaiheen tarkemmin auki, mikäli on epäselvää mitä jossain tehtävän vaiheessa pitää tehdä tai mitä joku tietty komento tekee.

## Osiossa käyttämäni Git-komennot

| Komento | Kuvaus |
| --------| ------ |
| git remote add origin https://github.com/chishokie/Git-versionhallinta.git | Yhdistää paikallisen repositorion GitHubiin nimellä origin |
| git remote -v | Näyttää mihin paikallinen repositorio on yhdistetty |
| git push -u origin master | Lähettää paikallisen master haaran GitHubiin ja asettaan sen oletushaaraksi |
| git branch | Näyttää olemassa olevat haarat |
| git fetch | Lataa uudet muutokset |
| git checkout origin/master | Vaihtaa master haaran etärepositorio tilaan |
| git checkout master | Vaihtaa paikalliseen master haaraan |
| git merge origin/master | Yhdistää etärepositorion master haaran muutokset paikalliseen master haaraan |
| git status | Tarkistaa työtilan muutokset |