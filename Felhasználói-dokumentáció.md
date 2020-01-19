## Raspberry PI alapú sebességmérő eszköz

### Tartalomjegyzék
#### -Az eszköz műszaki leírása
#### -Az eszköz telepítése és beüzemelése
#### -Hibakeresés, hibajavítás
***
### -Az eszköz műszaki leírása
Az eszköz ipari felhasználási célú infravörös kapuk - kibocsátó és érzékelő pár - segítségével képes a kapuk között áthaladó tárgy, jármű sebességének az informatív jellegű megállapítására. Az eszköz jelen fejlesztési szintjén és ajánlott felhasználása alapján nem alkalmas hitelesített mérések végzésére. A mérési eredményekből semmilyen jogkövetkezmény nem vezethető le. Az eszköz nem telepíthető úgy, hogy az áthaladó járműveket 100%-os biztonsággal meg tudja mérni. Erre a célra másfajta érzékelési technológia és jelfeldolgozás szükséges.
Az eszköz az előre beprogramozott sebbesség túllépését érzékelve egy GSM-Modem segítségével értesítheti az előre beprogramozott telefonszámo(ka)t.
A központi kiértékelő (Raspberry PI) a tápfeszültség csatlakoztatása után 1-2 perccel üzemkész állapotba kerül és az előzőleg beprogramozott paraméterekkel működik. A pereméterek megváltoztatásához a Raspberry PI-ban futó programot módosítani kell. Ez történhet hálózaton kereszül (rj45 csatlakozó) és valamely távoli asztal vagy egyéb kliens segítségével, vagy szükséges perifériák, mint képernyő, billentyűzet, egér csatlakoztatásával. A program módosítása csak gyakorlott felhasználók számára ajánlott.

Az eszköz házon kívüli használatra alkalmas. A tartozékok por és cseppálló tokozásban vannak. A felszerelés helyén érdemes vízhatlan fedőlapot helyezni a tartozékok fölé, hogy erős szél és záporeső esetén se ázzon be, továbbá az eszköz érzékelőit betakaró hó képes a működést nullára csökkenteni. Az eszköz tartozékait vízbe meríteni nem szabad.

### Tartozékok:
1 db központi kiértékelő egység (Raspberry Pi, tokozott)  
1 db csatlakozó egység az összes elem összekapcsolásához  
3 db kibocsátó egység  
3 db érzékelő egység  
6 db tartó  
1 db tápegység Raspberry PI-hoz, mikro USB  
1 db tápegység a csatlakozó egységhez, az összes többi aktív elem tápellátásához  

***
### Az eszköz telepítése és beüzemelése
#### Amennyiben közút melletti telepítés történik, kifejezetten szem előtt kell tartani a közlekedés biztonságát. A berendezés semmilyen módon nem zavarhatja, akadályozhatja a forgalmat.  
Az eszköz telepítése és beüzemelése némi gyakorlatot és műszaki hozzáértést igényel. Amennyiben a kedves felhasználó bizonytalan magában, inkább kérjen hozzáértő segítséget.  
A telepítés helyének kiválasztása  
A sebességmérés helyének egy nagyjából 10 m hosszú, lehetőleg egyenes útszakaszt kell kiválasztani. Az útszakasz esetleges kanyarodása és hossza befolyásolhatja a mérés eredményeit. Lényegesen rövidebb útszakasz akár lehetetlenné is tudja tenni a mérés elvégzését, mert az infravörös kibocsátók és érzékelők zavarhatják egymást. Kisebb ívű, éles kanyarban a járművek lelassíthatnak, ezért a mérés eredménye nem ad valódi képet.  
A kiválasztott helyszínen el kell helyezni mindkét oldalon 3-3 tartót olyan magasságban, hogy az áthaladó jármű teste biztonsággal eltakarja egymás elől az kibocsátó és érzékelő elemeket. Ez 500mm és 1000 mm magasság között a legvalószínűbb. Közúti forgalomban közlekedhetnek olyan járművek is, amelyek esetleg ilyen telepítési magasság esetén is problémát okozhatnak a mérés során. (lásd a műszaki leírás hovatkozását a mérés biztonságára és pontosságára).  
A tartókat a leírás szerint érdemes a berendezést felülről védő tetőkkel ellátni. (lásd a műszaki leírás vonatkozó részét).  
A berendezés további aktív elemeit a lehető legközelebb kell elhelyezni. A tartozékok összekötésére szolgáló vezetékek  elhelyezésénél a vezetékek esetleges sérüléseinek az elkerülését és a már említett közlekedésbiztonsági szempontokat kell figyelembe venni.  
A készülék nem fix hosszú vezetékekkel kerül forgalomba. A helyszínen kell a vezetékeket a fentiek figyelembe vételével elkészíteni.  
A jelkibocsátók és jelérzékelők irányának beállítására különös gondot kell fordítani. Azoknak páronként egymás irányába kell mutatniuk, hogy boztonsággal erzékelje a vevő a folyamatosan érkező kibocsátott jelet és annak megszakadását is. Ezt kézzel vagy egy legalább 200x200 mm méretű tárggyal érdemes kipróbálni.  
A többi tartozék elhelelyezésénél is figyelembe kell fenni a műszaki leírás vonatkozó részeit. (védelem eső, hó ellen).  


gate_distance1_2=0.26*3.6  # Kapu tavolság 26cm  *3.6, hogy km/h-ban legyen a végeredmény 
    gate_distance2_3=0.13*3.6  # Kapu tavolság 13cm
gate_distance1_3=0.39*3.6 # Kapu tavolság 26cm

  
***
### Hibakeresés, hibajavítás
Amennyiben a berendezés nem szolgáltat semmilyen eredményt, ellenőrizni kell a tápfeszültség ellátást minden tartozél esetén.
Amennyiben minden elem tápellátása biztosított és nem szolgáltat mérési eredményt, a következő ellenőrzéseket és elhárító cselekményeket ajánljuk végrehajtani.
-A központi egység lefagyása vagy rendellenes működése okozhatja, hogy nem kapunk eredményt. Ilyenkor a központi egység tápellátását megszakítjuk legalább 10 másodperc időtartamra. A tápellátás visszaállítása után 1-2 perccel a központi egység újra működőképes.  
-Amennyiben értelmetlennek tűnő eredmények születnek, érdemes az infravörös jelkibocsátókat és érzékelőket páronként ellenőrizni, hogy megfelelő látószögben helyezkednek el egymáshoz képest.


***
Reméljük, hogy elégedett lesz termékünkkel. Amennyiben bármely észrevétele, kérdése, problémája adódik, lépjen velünk kapcsolatba a megadott elérhetőségeken.



