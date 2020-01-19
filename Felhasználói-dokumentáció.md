## Raspberry PI alapú sebességmérő eszköz

### Tartalomjegyzék
#### -Az eszköz műszaki leírása
#### -Az eszköz telepítése és beüzemelése
#### -Hibakeresés, hibajavítás
***
### Az eszköz műszaki leírása
Az eszköz ipari felhasználási célú infravörös kapuk - kibocsátó és érzékelő pár - segítségével képes a kapuk között áthaladó tárgy, jármű sebességének az informatív jellegű megállapítására. Az eszköz jelen fejlesztési szintjén és ajánlott felhasználása alapján nem alkalmas hitelesített mérések végzésére. A mérési eredményekből semmilyen jogkövetkezmény nem vezethető le. Az eszköz nem képes az áthaladó járműveket, azok jellegétől függően 100%-os biztonsággal megmérni. Erre a célra eltérő érzékelési technológia és jelfeldolgozás szükséges.
Az eszköz az előre beprogramozott sebbesség túllépését érzékelve egy GSM-Modem segítségével értesítheti az előre beprogramozott telefonszámo(ka)t. (opcionális tartozék)
A központi kiértékelő (Raspberry PI) a tápfeszültség csatlakoztatása után 1-2 perccel üzemkész állapotba kerül és az előzőleg beprogramozott paraméterekkel működik. A pereméterek megváltoztatásához a Raspberry PI-ban futó programot módosítani kell. Ez történhet hálózaton kereszül (rj45 csatlakozó, Wlan) és valamely távoli asztal vagy egyéb kliens segítségével, vagy szükséges perifériák, mint képernyő, billentyűzet, egér csatlakoztatásával. A program módosítása csak gyakorlott felhasználók számára ajánlott.

Az eszköz házon kívüli használatra alkalmas. A tartozékok por és cseppálló tokozásban vannak. A felszerelés helyén érdemes vízhatlan fedőlapot helyezni a tartozékok fölé, hogy erős szél és záporeső esetén se ázzon be, továbbá az eszköz érzékelőit betakaró hó képes a működést nullára csökkenteni. Az eszköz tartozékait vízbe meríteni nem szabad.

### Tartozékok:
1 db központi kiértékelő egység (Raspberry Pi, tokozott)  
1 db csatlakozó egység az összes elem összekapcsolásához  
3 db kibocsátó egység  
3 db érzékelő egység  
6 db tartó  
1 db tápegység Raspberry PI-hoz, mikro USB  
1 db tápegység a csatlakozó egységhez, az összes többi aktív elem tápellátásához  
opcionálisan 1 db GSM modem (SIM-kártya nélkül.) 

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
  
A kapuk beállítása  
 
A jelkibocsátók és jelérzékelők irányának beállítására különös gondot kell fordítani. Azoknak páronként egymás irányába kell mutatniuk, hogy biztonsággal erzékelje a vevő a folyamatosan érkező kibocsátott jelet és annak megszakadását is. Ezt kézzel vagy egy legalább 200x200 mm méretű tárggyal érdemes kipróbálni.  
A többi tartozék elhelelyezésénél is figyelembe kell fenni a műszaki leírás vonatkozó részeit. (védelem eső, hó ellen).  
A telepítés utáni teendők  
    
A végleges telepítés után a telepített kapuk távolságát meg kell adni a program számára a következő formátumban:  
  
   "gate_distance1_2=5 * 3.6  # Kapu tavolság 5 m  *3.6, hogy km/h-ban legyen a végeredmény"    
   "gate_distance2_3=5 * 3.6  # Kapu tavolság 5 m"  
   "gate_distance1_3=10 * 3.6  # Kapu tavolság 5 m"  
  
Alapértelmezett értékként az egyes kapuk között 5m távolság, a két szélső között 10m távolság van megadva. Amennyiben ilyen távolságra kerülnek a kapuk a telepítés során, a pereméter értékeket nem kell megváltoztatni. 
  
Az opcionálisan beszerezhető GSM-modem használati leírása a modem tartozéka. Az értesítendő telefonszámokat egy mobiltelefonban elhelyezve kell a megfelelő módon a SIM-kártyán eltárolni, majd a SIM-kártyát a modembe helyezni. A tápfeszültség jelenlétében néhány másodperc elteltével üzemképessé válik a modem.  
  
Vezetékek bekötése  

A központi egység és a csatlakozó egység csatlakozási pontjai feliratozva vannak. A csatlakozó egységet kell csatlakoztatni az összes többi tartozékkal a megjelölt csatlakozási pontokon.  
Jeladó 1,2,3  
Jelérzékelő 1,2,3  
Tápfeszültség
Adatátvitel a központi egységhez  
Opcionálisan a GSM-modem tápfeszültsége és az indító jel  
A központi egység  önálló tápellátással rendelkezik. Azt külön kell csatlakoztatni.  

***
### Hibakeresés, hibajavítás
Amennyiben a berendezés nem szolgáltat semmilyen eredményt, ellenőrizni kell a tápfeszültség ellátást minden tartozél esetén.
Amennyiben minden elem tápellátása biztosított és nem szolgáltat mérési eredményt, a következő ellenőrzéseket és elhárító cselekményeket ajánljuk végrehajtani.  
  
-A központi egység lefagyása vagy rendellenes működése okozhatja, hogy nem kapunk eredményt. Ilyenkor a központi egység tápellátását megszakítjuk legalább 10 másodperc időtartamra. A tápellátás visszaállítása után 1-2 perccel a központi egység újra működőképes.  
  
-Amennyiben értelmetlennek tűnő eredmények születnek, érdemes az infravörös jelkibocsátókat és érzékelőket páronként ellenőrizni, hogy megfelelő látószögben helyezkednek el egymáshoz képest és működtetésüket a csatlakozó egység megfelelő kontroll led kijelzője jelzi.


***
Reméljük, hogy elégedett lesz termékünkkel. Amennyiben bármely észrevétele, kérdése, problémája adódik, lépjen velünk kapcsolatba a megadott elérhetőségeken.



