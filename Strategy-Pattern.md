//TODO sketch, pls return later

A Strategy pattern lehetővé teszi, hogy egy objektum által használt, egységbe zárt (egy típusból származó) algoritmust  futásidőben megváltoztathassunk.
Adott egy ősosztályunk (Vehicle), melynek léteznek gyermek osztályai (Car, Bicycle,Truck..).
Tegyük fel, hogy szeretnénk elindítani a járművek motorját. Amennyiben ha nincs neki, szeretnénk erről tájékoztatást nyújtani.
Probléma: ha abstract metódusként definiáljuk a szülő osztályban a startEngine metódust, akkor minden gyermek osztályban felül kell írnunk. Ez rengeteg kód duplikációhoz vezet.
Amennyiben csoportosítható a szükséges működés asszerint, pl mely járműveknél kell indítani a motort és melynél kell kiírni, hogy nincs, érdemes strategy patternel megvalósítani, mely jármű mely algoritmust használja a csoportból. 

//TODO description of algorithm

//TODO UML

//TODO code

A példa forráskódja megtalálható [GitHubon](https://github.com/zlaval/algorithms/tree/master/src/main/java/com/zlrx/designpattern/strategy).

//TODO format