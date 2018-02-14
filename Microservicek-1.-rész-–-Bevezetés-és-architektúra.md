Napjainkban egyre népszerűbb a _Microservice Architektúra_. 
Ebben a bejegyzésben megnézzük, milyen előnyei és hátrányai vannak az így felépített alkalmazásoknak 
a _Monolitikus_ szoftverekkel összevetve, majd megtervezzünk és megvalósítunk egy Microservicekből 
álló programot Spring Cloud és Netflix OSS segítségével. 

Az egy egységként felépített, egy telepíthető állományból álló programokat, Monolitikus alkalmazásnak nevezzük.
A modern Monolitikus alkalmazások is kisebb 
modulokból / könyvtárakból épülnek fel. A Microservicek ezt a modularizációt alapul véve, továbbfejlesztve épülnek fel. 
Az egyes modulok önállóan futtatható alkalmazások, melyek a többi komponenssel kommunikálva, együttműködve alkotnak 
egy egész alkalmazást. 

Mint mindennek, természetesen Microservice Architektúrának is vannak előnyei és hátrányai: 

Előnyök: 

  1. Könnyen skálázható. Az adott servicet csak telepíteni kell egy új példányban és máris használható.
  2. Nem csak egy nyelv és egy technológiai készlet használható. Minden service a legoptimálisabb eszközkészlettel készülhet.
  3. Kis kódbázis. Egy fejlesztő könnyen megérti az alkalmazást.
  4. Kis csapatok dolgozhatnak az egyes szolgáltatásokon, ami hatékonyabb ([2 pizza szabály](http://www.bizjournals.com/bizjournals/how-to/human-resources/2016/11/jeff-bezos-two-pizza-rule-for-building-productive.html))
  5. Az egyes servicek könnyen tesztelhetőek, de a teljes alkalmazás nehezebben.
  6. Egyes komponensek cseréje könnyű.
  7. Rugalmasság (resilient). Egy service hibája nincs kihatással a teljes alkalmazásra.

Hátrányok: 

  1. A távoli szolgáltatások hívása költségesebb mint az egy alkalmazáson belüli adatkérés.
  2. Nehéz az integrációs tesztelés.
  3. A tranzakciók kezelése problémás.
  4. Plusz munka megoldani a problémát, amikor egy szolgáltatás nem elérhető.
  5. A teljes architektúra telepítése komplex.
  6. Verziók kezelése odafigyelést igényel.
  7. Az alkalmazás monitorozása nehéz.
  8. Precíz tervezést igényel (persze ez nem igazi hátrány és a Monolitikus alkalmazásoknál is fontos lenne)

Monolitikus alkalmazás felbontása Microservicekre: Először szét kell választani az alkalmazás egyes 
funkcióit különálló egységekre. Kövessük az 
Egy Felelősség elvét ([Single Responsibility](http://javadevzed.com/2017/03/06/legy-solid/)). 
A legjobb megoldás ha Főnevek alapján szeparáljuk. Pl: User kezelés -> UserService, Product kezelés -> ProductService. 

A továbbiakban egy autó összeállító példa alkalmazást tervezünk meg, majd készítünk el. 
Az egyes szolgáltatásoknál részletesen átbeszéljük a komponens funkcióját. Most álljon itt egy rövid összefoglaló.

A kliens a _böngésző_ , melyet egy _Creator UI_ alkalmazás szolgál ki. 
A UI három serviceszel kommunikál. Ezek az autókhoz szükséges alkatrészeket szolgáltatják. 
Mindegyik saját (mock) adatbázisból táplálkozik. Ezek az _Engine Service,_ mely a motort biztosítja, a _Wheel Service,_ 
mely a kerekeket adja és a _Chassis Service_ , ahonnan a kasztni érkezik. Az egyes komponensek HTTP-n keresztül 
REST-et használva kommunikálnak. 

Az szolgáltatásokból 1..n különálló példány telepíthető. 
Load Balancer oldja meg a azonos service példányok közül való kiválasztását. 
Minden service induláskor a _Config Service_ elérését ismeri, innen konfigurálja fel magát. 
Így központosul a konfiguráció, mivel a széttördelt konfiguráció sok hiba forrása és a kezelése is nehézkes. 
Indításnál a szolgáltatások beregisztrálják magukat az _Eureka Service_ -hez, mely automatikus szolgáltatás felderítést biztosít. 
Az ide regisztrált servicek így ismerni fogják egymás elérhetőségét, nem kell minden servicenek megadni 
az összes szolgáltatás összes elérhetőségét. 

![picture alt](https://github.com/zlaval/blog/blob/master/img/carcreatorarchitecture1.png "diagram")

Az egyes szolgáltatásokból természetesen több példány is lehet. 
A kliens oldali terhelés elosztó választja ki, melyik példány szolgálja ki a kérést. 

![picture alt](https://github.com/zlaval/blog/blob/master/img/carcreatorarchitecture2.png "diagram")

A következő részben a Config Servicet valósítjuk meg, hisz a többi szolgáltatásnak szüksége lesz rá az induláshoz.
