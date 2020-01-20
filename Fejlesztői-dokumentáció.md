# Raspberry PI alapú sebességmérő eszköz

## 1. A feladat:

Sebességmérő eszköz megvalósítása infrakapuk segítségével Python programnyelven.

## 2. Hardver rész

A mérést három darab infra kapu végzi, amelyek előre rögzített távolságban vannak egymástól, így az elhaladó gépjármű triggereli a infra bemeneteket. Az infrák sorrendjéből és az időből a gépjármű sebessége a v=s/t képlettel egyszerűen számítható.
Mivel nincs lehetőség kalibrált mérésekre, valamint nem rendelkeztünk referencia adatokkal, ezért fontos, hogy a rendszer minél több ponton ellenőrizni tudja saját magát és a hibás mérési adatokat kiszűrje.
Ezért a minimális 2 infra kapu helyett 3 kapu került kialakításra, így egy mérés alatt három eredmény is születik ( mérés az 1-2, 1-3 és 2-3 kapu között), amelyeket összehasonlítva kiszűrhetők a hibák, valamint kiszámolható az egyes mérések és az átlagsebesség eltéréséből adódó hibák. A teszt mérések alapján elmondható, hogy a rendszer max 2%-os hibával működik, ami tekintve a felhasznált kommersz eszközöket, jónak mondható. A mérési hibáknak sok forrása lehet, de jellegük szerint egy fix és egy proporcionális részből adódnak össze. A teszt körülmények között csak alacsony sebességeket lehetett mérni, ezért feltételezzük, hogy nagyobb sebességeknél még a mérés pontossága magasabb is lehet a fix hibák arányának csökkenése miatt.
Az rendszerben hagyományos kereskedelmi forgalomban kapható biztonságtechnikai infrakapuk kerültek felhasználásra. Gyakorlatilag bármely infrakapuval működöképes a rendszer, egyszerűsége és kedvező ára miatt a Gardengate Fotomouse típusú infrakapu került beépítésre.
Problémát jelentett a infrában lévő relé "prellezése", ami egy biztonsági rendszerben nem jelent gondot, de itt a méréseknél hibás eredményeket adott, ugyanis egy mérési időpont helyett mindig több eredmény jött be a relé hibája miatt. Ezt a problémát sikerült kiküszöbölni, azzal, hogy nem a infrakapu relé kimenő jelét használjuk, hanem a bemenetét "párhuzamosítjuk". Ez a jel sajnos nincs kivezetve a infra kapun, ezért itt egy kis "reverse enginering"-re és némi forrasztgatásra volt szükség. Miután ezt megcsináltuk, a jelet egy reed relén (Raylex R2-1A12) keresztül vezetjük a RPI GPIO portjára. ( A reed relék előnye, hogy nem hajlamosak a "pergésre", viszont nem alkalmasak nagy áramok kapcsolására, de ez esetünkben nem okozott gondot.)
Mivel biztonságtechnikai eszközökről van szó, ezért ezek mindig NC (normal close) működésűek. Hogy ne kelljen további elektronikát beépíteni, ezért ezt a problémát szoftver szinten kezeltük. A programban emiatt nem a jel felfutó élét, hanem a lefutó élet kellett figyelni.
A bemenetek mellett, használunk egy GPIO kimenetet is a riasztások kezelésére. Ez a kimenet egy GSM átjelző modult aktivál, ha egy előre beállított értéknél nagyobb sebességet mér a program. (Gyorshajtás!)

A infra kapuk és a GPIO port illesztése viszonylag egyszerű kapcsolással megoldható:

![Kapcsolási rajz](https://github.com/ferenchejja/traffipax/blob/master/kapcsol%C3%A1si%20rajz_70.png)


Kiépítésre került minden bemenetre egy ledes visszajelzés is, ami a tesztelés során nagyon nagy szolgálatot tett.
A hardver kiépítését "breadboard"-on kezdtük, de kapcsolás egyszerűsége ellenére - mivel három bemeneti és egy kimenet áramkör is van - kénytelenek voltunk hamar áttérni egy saját próbapanelre, mert breadboardon folyamatos problémát okozott az áttekinthetetlenség és a kontakt hibák folyamatos megjelenése. 

A panel:

![Panel](https://github.com/ferenchejja/traffipax/blob/master/panel.png)


A teszteléshez építettünk egy kis próbapályát. Gondot okozott, hogy ezek az infra kapuk adója nagylátószögű és nem kódolt digitálisan, ezért hajlamosak zavarni egymást, mivel a kapuk itt relatív ( pár cm ) kis távolságra helyezkedtek el egymástól. Szerencsére ezt sikerült McGiver módszerrel izolálni (Az infra kapukra extra zsugorcsöveket kellett applikálni.) Lehet, hogy ez a pálya feleslegesnek tűnik, mert lehetne helyettesíteni 3 szimpla nyomógombbal is, és a kapcsolódó program is sokkal egyszerűbb lett volna, csak éppen nem működött volna valós körülmények között. 

Infra kapuk:

![Infra kapuk](https://github.com/ferenchejja/traffipax/blob/master/infra%20kapu.png)

A próbapálya:

![Próbapálya a teszteléshez](https://github.com/ferenchejja/traffipax/blob/master/pr%C3%B3bap%C3%A1lya.png)

A teszteléskor keresnünk kellett egy - közel - azonos sebességű és reprodukálható módszert. Első ötlet egy papírlap mozgatása volt az infra kapuk előtt. Miután rájöttünk, hogy az infra simán "átlát" egy papírlapon áttértünk egy fém lapra. 
Sajnos ennek a kézi mozgatását képtelenség egyenletes sebességgel megoldani, így nem lehetett eldönteni, hogy a mérés volt hibás, vagy csak a kezünk remegett. Következő próba egy kisautó volt, amit a pálya megdöntésével kívántunk mozgatni. Sajnos ez a módszer sem volt jó, mert a pálya túl rövid volt, hogy beálljon egy egyenletes sebesség és a folyamatos gyorsulás két nagyon eltérő mérési eredményt szolgáltatott a kapuk között. A végleges megoldás vízszintes pályán egy elektromos meghajtású játékmozdony jelentette. Ez jó közelítéssel és megismételhetően egyenletes sebességgel haladt. 
 
A tesztjármű:

![Mozdony](https://github.com/ferenchejja/traffipax/blob/master/tesztmozdony.png)

Bár a fenti dolgok apróságoknak tűnnek, de mégis olyan komoly mérési hibákat okoztak, ami miatt nem lehetett eldönteni, hogy program hiba okozza a gondot, vagy valami más. Sokáig a programban kerestük a hibákat és csak azután tudtunk továbblépni, miután sikerült ezeket a problémákat kiküszöbölni. 


## 3. A szoftver:


A megvalósítás ideális eszközének a Python programnyelv tűnt alkalmasnak leginkább.
Az RPI-n alapból támogatja a GPIO portok kezelését. Eleve az volt az elképzelés, hogy semmiféle külső könyvtárat nem alkalmazunk, minden programot mi írunk meg és csak a Python szabványos könyvtárait használjuk. Ennek legfőbb oka az volt, hogy - bár - mások által megírt könyvárakkal könnyebb dolgunk lett volna és a végeredmény is szebb lett volna. ( A konzolon kimeneten futó alkalmazások nem nyújtanak túl nagy felhasználói élményt.) De így legalább elmondható, hogy 100%-ban csak a saját munkánkra támaszkodtunk.
Alapvetően a Pythonban kétféle módszerrel lehet a GPIO portokat kezelni. Egyrészt a "pollozós" másrészt az "interrupt"-os módszerrel. 
Kiváncsiak voltunk, hogy a két módszer mérési eredménye van-e lényeges különbség (nem volt), ezért mindkét módszert megvalósítottuk. 
A pollozós tűnt az egyszerűbbnek ezért először azt választottuk. Arra gondoltunk, hogy a nemlineáris programfutás nagyban megnehezíti a hibakeresést. Mint utólag kiderült ez egy jogos félelem volt, mivel egyszerre zajlott a hardver és a szoftver fejlesztése, sokszor azt sem lehetett tudni, hogy a szoftver, vagy a hardver oldalon van a hiba.
Miután elkészült a pollozós verzió és sikerült egy hibák nélküli, stabilan futó, letesztelt kódot elkészíteni. Viszonylag könnyű volt megvalósítani az interruptos verziót. Ha ezzel a nehezebb feladattal kezdtük volna, akkor egyszerre sokkal több probléma jelentkezett volna, mint így, két lépésben megvalósítva a feladatot. Másrészről az interruptos módszer elegánsabb és csökkenti az adat olvasáskori adatvesztés lehetőségét. További fejlesztés esetén mindenképp ebben az irányban fogunk haladni.   

Az pollozós módszer folyamatábrája:

![Poll flowchart](https://github.com/ferenchejja/traffipax/blob/master/code2flow_poll_25.png)


### 3.1 Kapu ellenörzés:


        if (not GPIO.input(GPIOGATE_1) and gate_1_trg==0):
            gate_1_trg=1
            gate_1_timestamp=datetime.now()       

Ha valamelyik kapunál van lefutó jel ( NC logika miatt) a bemeneten akkor megjegyzi az időpontot és beállít egy triggrer bitet, hogy a következő ciklusban, már ne változtassa meg az időt.
Ezt mindhárom kapunál figyeli

### 3.3 Szűrés 

           if gate_1_trg==1 and  idokulonbseg(datetime.now(),gate_1_timestamp) >2:  
           print("Reset Gate1")
           gate_1_trg=0

Ha 2 sec-ig nem történik semmi,akkor érvénytelen mérés. Lenullázza a triggert, hogy a későbbi méréseket lehetővé tegye!

### 3.4 Kiértékelés

Kiszámítja a időpontokból az időkülönbségeket, ebből pedig a sebességeket.

### 3.5 Gyorshajtás
Sebesség túllépés esetén a 21-es GPIO portot aktivizálja egy másodpercre. Erre a kimenetre van bekötve a gsm átjelző.

### 3.6 Interruptos megoldás
Az interruptos módszer nagyon hasonló módon működik, csak ott a ciklusból kikerültek a bejövő jelek érzékelése. (Három interrupt kezelő eljárásokba.)
A ciklusban maradt a szűrés/kiértékelés/riasztás programrész.

## 4. Konklúzió, tapasztalatok

Úgy érezzük, hogy a feladat megoldása során sikerült az tantárgyban tanultakat - részben -  gyakorlatban is hasznosítani.
A fejlesztés további iránya a gyűjtött adatok tárolása és kiértékelése valamint rendszám felismerő rendszer illesztése lehet. 
További érdekes feladat lehet a "rendszer" valós forgalomban való kipróbálása és az eddig rejtve maradó,de akkor jelentkező problémák megoldása.
 







