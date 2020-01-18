# Raspberry PI alapú sebességmérő eszköz

## 1. A feladat:

Sebességmérő eszköz megvalósítása infrakapuk segítségével Python programnyelven.

## 2. Hardver rész
A mérést három darab infra kapu végzi, amelyek előre rögzített távolságban vannak egymástól, így az elhaladó gépjármű triggereli a infra bemeneteket. Az infrák sorrendjéből és időből a gépjármű sebessége a v=s/t képlettel számítható.
Mivel nincs lehetőség kalibrált mérésekre, ezérf fontos, hogy a rendszer minél több ponton önellenőrizni tudja saját magát. 
Ezért a minimális 2 infra kapu helyett 3 kapu került alkalmazásra, így egy mérés alatt három eredmény is születik ( mérés az 1-2, 1-3 és 2-3 kapu között), amelyeket összehasonlítva kiszürhetők a hibák, valamint kiszámolható az egyes mérések és az átlagsebesség eltéréséből adódó hibák. A teszt mérések alapján elmondható, hogy a rendszer max 2%-os hibával működik, ami tekintve a felhasznált kommersz eszközöket, jónak mondható.
Az rendszerben hagyományos kereskedelmi forgalomban kapható biztonságtechnikai infrakapuk kerültek felhasználásra. Gyakorlatilag bármely infrakapuval működöképes a rendszer, egyszerűsége és kedvező ára miatt a Gardengate Fotomouse típusú infrakapu került beépítésre.
Problémát jelentett a infrában lévő relé "prellezése", ami egy biztonsági rendszerben nem jelent gondot, de itt a méréseknél hibás eredményeket adott, ugyanis egy mérési időpont helyett mindig több eredmény jött be a relé hibája miatt. Ezt a problémát sikerült kiküszöbölni, azzal, hogy nem a relé kimenő jelét használjuk, hanem a bemenetét "párhuzamosítjuk" és ez a jelet egy reed relén (raylex R2-1A12) keresztül vezetjük a RPI GPIO portjára. ( A reed relék előnye, hogy nem hajlamosak a "pergésre", viszont nem alkalmasak nagy áramok kapcsolására, de ez esetünkben nem okozott gondot.)
Mivel biztonságtechnikai eszközökről van szó, ezért ezek mindig NC (normal close) működnek. Hogy ne kelljen további elektronikát beépíteni, ezért ezt a problémát szoftver szinten kezeltük. A programban emiatt nem a jel felfutó élét, hanem a lefutó élet kellett figyelni.
A bemenetek mellett, használunk egy GPIO kimenetet is a riasztások kezelésére. Ez a kimenet egy GSM átjelző modult aktivál, ha egy előre beálított értéknél nagyobb sebességet mér a program. (Gyorshajtás!)
Kiépítésre került minden bemenetre egy ledes visszajelzés is, ami a tesztelés során nagyon nagy szolgálatot tett.
A hardver kiépítését "breadboard"-on kezdtük, de kapcsolás egyszerűsége ellenére - mivel három bemeneti és egy kimenet áramkör is van - kénytelenek voltunk hamar áttérni egy saját próbapanelre, mert breadboardon folyamatos problémát okozott az áttekinthetetlenség és a kontakt hibák folyamatos megjelenése. 

A panel:

![Panel](https://github.com/ferenchejja/traffipax/blob/master/panel.png)


A teszteléshez építettünk egy kis próbapályát. Gondot okozott, hogy ezek az infra kapuk adója nagylátószögű és hajlamosak zavarni egymást, mivel a kapuk itt relatív ( pár cm ) kis távolságra helyezkedtek el egymástól. Szerencsére ezt sikerült McGiver módszerrel izolálni (Az infra kapukra extra zsugorcsöveket kellett applikálni.)

A próbapálya:

![Próbapálya a tesztléshez](https://github.com/ferenchejja/traffipax/blob/master/pr%C3%B3bap%C3%A1lya.png)

 

