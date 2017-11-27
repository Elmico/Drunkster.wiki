# Johdanto

Drunkster on ohjelma, joka mahdollistaa erilaisten drinkkeihin tulevien aineiden ja drinkkien ohjeiden kirjaamisen tietokantaan. Voit valita kirjatuista aineista, ne joita sinulta löytyy kotoa. Jos näistä aineksista on mahdollista tehdä tietokannasta löytyvä drinkki, ohjelma listaa mahdolliset drinkit selattavaksi teko-ohjeineen.

+ Työpöytäsovellus
+ Swing GUI
+ MySQL tietokanta
+ JDBC-yhteys
+ MVC-malli
+ Datasidonnaiset-käyttöliittymäkomponentit
+ Yksikkötestit

# Käyttöliittymä

![](https://github.com/CancerWorks/Drunkster/blob/master/drunkster%20gui2.JPG) ![](https://github.com/CancerWorks/Drunkster/blob/master/drunkster%20gui1.JPG)

# Tietokanta

Tietokantana käytettiin JAMKIN puolesta opiskelijoille tarjottua MySQL-tietokantaa. Sisältää vain kaksi taulua. Luotiin aluksi relaatiotietokantojen perspektiivistä well-formediksi. Ainekset olivat erikseen, joihin oli linkattuna Tyyppi taulu viiteavaimella, jolloin joka Aineksella oli oma tyyppi. Drinkit taulusta puolestaan kaikki viisi ainesta olivat viitteitä Ainestaulun aineksiin. Tämä relaatiomalli aiheutti kuitenkin epäedullisia rakenteita ja tarpeettoman monimutkaisia kyselylauseita. Tämä monimutkaisuus ei tuonut mitään lisäarvoa projektiin, joten tietokanta uudelleenrakennettiin kyselyjen ja koodin toiminnallisuuden puolesta yksinkertaisemmaksi. Taulut eivät viittaa toisiinsa kannassa, mutta koodi vertaa aineksia drinkit-taulussa, aineisiin aines-taulussa merkkijonoina. 

![tietokantamalli](https://github.com/CancerWorks/Drunkster/blob/master/uusitietokantamalli.JPG) 

# Luokkakaavio

Toteutettiin vaatimusten mukaisesti parhaamme mukaan MVC-mallia. Drunkster-luokka on käytännössä main-metodin sisältävä joka potkaisee DrunksterUI-luokan käyntiin. DrunksterUI ja frameLisääDrinkki ovat suoraan JFramen extendaavia GUI-luokkia, jotka hoitavat yhdessä ListSelectionHandlerin kanssa MVC-mallin View-osuuden.

Model-osuus on Aines - ja Drinkki-luokat. Tietokannasta kysellään dataa, joiden pohjalta rakennetaan ajon aikana Aines ja Drinkki oliot. Näiden olioiden ominaisuuksia käytetään View-komponenttien täyttämiseen ja kantaan kirjoittamiseen.

Controller-osuuteen jää DB-luokka, joka hoitaa kaikki tietokantaan liittyvät toiminnot suoraan ja parsiin datasta Aines ja Drinkki-olioita, palauttaen nämä View-komponenteille.

![Luokkakaavio](https://github.com/CancerWorks/Drunkster/blob/master/Luokkakaavio.png)

# Käyttötapauskaavio

![käyttötapauskaavio](https://github.com/CancerWorks/Drunkster/blob/master/drunkster_use_case.png)

# Yksikkötestaus

Jouduimme perehtymään yksikkötestaukseen ja sen määritelmiin ja kävi ilmi, että metodit ja luokat jotka käyttävät tietokantaa, kuuluvat funktionaalisen - ja integraatiotestauksen piiriin, eivät yksikkötestauksen. Jos näitä kuitenkin haluaisi testata, tulisi hyödyntään useita erilaisia tietokantojen testausta tukevia kirjastoja ja komponentteja testaustietokannan lisäksi. Tästä syystä päätimme jättää tietokantojahyödyntävät metodit testaamatta.

Toisaalta Swing-käyttöliittymäkomponenttien testaus on ilmeisesti myös oma lukunsa, joka on asiastakertovien lähteiden mukaan hyvin vaikeaa johtuen huomattavasta mockkaus koodin määrästä jota täytyy kirjoittaa, jotta voidaan simuloida käyttäjä klikkailemassa erilaisia UI-komponentteja. Koska 50 tunnin työmäärä on jo ohitettu ja UI-testauksen suorittaminen yksikkötestein olisi huomattavan suuri uusi-oppikokonaisuus, päätimme jättää swing-komponenttien testaamisen tekemättä.