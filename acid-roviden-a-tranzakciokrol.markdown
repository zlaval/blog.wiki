Egy tranzakció olyan műveletek összessége, melyeknek együttesen, osztatlanul kell sikeresen lefutnia. 
Ha hiba történik, a rendszer állapota visszaáll a tranzakció kezdete előtti állapotba. 

Nézzük meg egy tipikus példát. 

Tegyük fel, hogy utalni szeretnénk a bankszámlánkról egyik barátunknak. A pseudokód(kódvázlat) valahogy így néz ki: 
    
```java   
void penzKuldes(osszeg){
    if(vanElegPenz){
        levonKuldotol(osszeg)
        jovairFogadonak(osszeg)
    }
}
```     

Mi történik, ha a rendszer a levonKuldotol metódus után, de még a jovairFogadonak metódus befejezése előtt hibára fut? 

Inkonzisztens állapotba kerül, a küldőtől levonta a pénzt, de a fogadóhoz soha nem érkezik meg. 

Erre a problémára megoldás a tranzakció. 
    
```java     
void penzKuldes(osszeg){
     try{
           beginTansaction
                 if(vanElegPenz){
                       levonKuldotol(osszeg)
                       jovairFogadonak(osszeg)
                 }
           commitTransaction
      catch(exception){
          rollbackTransaction
      }
}
```    

A beginTransaction jelöli a tranzakció kezdét, ha minden metódus sikeresen lefutott, akkor a commitTransaction jóváhagyja a változásokat.
 Ha hiba keletkezik, a rollbackTransaction visszagörgeti a rendszert a beginTransaction előtti állapotba. 
 
 **ACID** 
 
 Egy mozaikszó, amely a tranzakció alapköveiből áll össze. Ezek biztosítják az adatbázis integritását. 
 
 **A** tomic (elemi): Több műveletet osztatlan műveletként legyen végrehajtható. 
 
 **C** onsistency (állapot): Érvényes állapotból a tranzakció végén érvényes állapotba kerüljenek az adatok. 
 
 **I** solation (elkülönítés): A folyamatban lévő tranzakciók nem látják egymás részműveleteinek eredményeit. 
 A párhuzamosan futó tranzakciók futásának végén a rendszer állapota megfelel annak, mintha sorban hajtották volna végre őket. 
 
 **D** urability (tartósság): Ha egy tranzakció sikeresen befejeződik, az eredménye tárolásra kerül, így az adatok megmaradnak. 
 
 Később kitérünk a Propagáció és Izolációs szintek módosítására és hatásaira.
