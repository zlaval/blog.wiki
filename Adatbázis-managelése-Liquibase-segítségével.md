A Liquibase egy adatbázis verziókövető szoftver, mely segítségével az adatbázis változásokat és adatmigrációt vezérelhetjük. 
A változásokat nem közvetlenül az adatbázison végezzük manuálisan, hanem úgynevezett _changelog_ fájlokban tároljuk, mely
alapján a Liquibase végrehajtja a szükséges módosításokat. Segítségével könnyedén végigkövethetjük az adatbázis változásokat. 
A changelog fájlok tárolhatók bármely verziókezelő rendszerben, ezáltal bármikor létrehozhatjuk az alkalmazás verziójához illeszkedő 
adatbázist, akár manuálisan, akár a szoftver indulásakor automatizáltan futtatva. Ha vissza kell térnünk az alkalmazásunk egy régebbi 
verziójára, mindig rendelkezésre áll a megfelelő adatbázis struktúra. A Liquibase nyilvántartást vezet a már elfogadott 
változásokról és csak a még nem végrehajtott bejegyzéseket futtatja le. 

A nyilvántartás egy adatbázis tábla, melyet a Liquibase kezel:

![picture alt](https://github.com/zlaval/blog/blob/master/img/liquibase.png "diagram")
 
A changelog egy leíró fájl, mely tartalmazza az adatbázis sémát és séma változásokat. Több formátum támogatott (XML, YAML, JSON, SQL, Groovy). 
A változásokat a fájlon belül úgynevezett _changeSet_ struktúrákba szervezzük, melyeket az _author_ és az _id_ egyedileg azonosít. 
A _DATABASECHANGELOG_ táblában minden, már elfogadásra került changeSet bejegyzésre kerül a főbb paramétereivel valamint egy 
checksum kíséretében, mely biztosítja hogy a már elfogadásra került changeSet tartalma ne változhasson (amennyiben nem új changeSetetet 
deklarálunk az újabb adatbázis változás kezelésére, hanem a régi, már elfogadott bejegyzést módosítjuk, hibát kapunk). 
A _DATABASECHANGELOG_ tábla alapján a Liquibase ellenőrizni tudja, melyek azok a changeSetek, amelyeket le kell futtatnia. 
A program a következő SQL adatbázisokat támogatja: 

  1. _MySQL_
  2. _PostgreSQL_
  3. _Oracle_
  4. _Sql Server_
  5. _Sybase Enterprise_
  6. _Sybase Anywhere_
  7. _DB2_
  8. _Apache Derby_
  9. _HSQL_
  10. _H2_
  11. _Informix_
  12. _Firebird_
  13. _SQLite_

Vegyük fel az [előző bejegyzésben](https://github.com/zlaval/blog/wiki/JPA-1.-r%C3%A9sz---Entit%C3%A1sok) bemutatott _programmer_ tábla leíróját a changelog fileba. 
    
```xml   
<changeSet author="javadevzed" id="1503859387433-3">
    <createTable tableName="programmer">
        <column name="id" type="VARCHAR(32)">
            <constraints nullable="false" primaryKey="true" primaryKeyName="PK_PROGRAMMER"/>
        </column>
        <column name="version" type="BIGINT"/>
        <column name="name" type="VARCHAR(255)"/>
        <column name="senior" type="CHAR(1)"/>
        <column name="address_id" type="VARCHAR(32)"/>
        <column name="created_at" type="datetime(6)">
            <constraints nullable="false"/>
        </column>
        <column name="updated_at" type="datetime(6)">
            <constraints nullable="false"/>
        </column>
    </createTable>
</changeSet>
``` 

Ahogy említettem, a changeSet _author_ és _id_ attribútumai egyedileg azonosítják az adott changeSetet. 
Egy changeSeten belül több változást is leírhatunk (pl több createTable, stb). 
A _createTable_ tag egy tábla létrehozását írja le a tábla nevével, oszlopainal leírásával és egyéb metaadatok megadásával. 
    
```xml       
<changeSet author="javadevzed" id="1503859387433-11">
    <createIndex indexName="FK6pu5m57kmn7a1141gl6u7952o" tableName="programmer">
        <column name="address_id"/>
    </createIndex>
</changeSet>
```    

A _programmer_ táblában található egy foreign key, mely az _address_ tábla _id_ oszlopára mutat. 
A gyorsabb keresés érdekében erre az oszlopra felveszünk egy indexet. Az index neve jelenleg egy random generált String, 
de természetesen bármit megadhatunk, lényeg hogy egyedi legyen az adatbázison belül.
 
Az adatmigráció legegyszerűbb módja ha _csv_ fájlba felvesszük az adatokat. Például a _programmer_ táblába két bejegyzést rögzítünk, 
felül a mező nevek, alatta pedig soronként a beszúrni kívánt rekordok találhatóak: 

```text
id,version,name,senior,address_id,created_at,updated_at
1,0,Zalan,Y,1,2017-08-28,2017-08-28
2,0,Jakab,N,2,2017-08-28,2017-08-28
```

Ahhoz, hogy a migráció megtörténjen, a changelog fájlban meg kell adni, mely fájlt szeretnénk futtatni és melyik táblára. 
    
```xml    
<changeSet id="201708281945" author="javadevzed">
    <loadData tableName="programmer" file="migration/programmer.csv" encoding="UTF-8" separator=","/>
</changeSet>
```    

A changelog fájlok futtatása többféleképpen történhet. A példaprogramban a program indításakor a Spring Boot futtatja. 
Csak megadjuk a changelog helyét az _application.yml_ fájlban. Mivel itt az adatbázis elérés is definiálva van, 
így automatikusan a megadott adatbázison kerül elfogadásra. 

```yaml
liquibase:
  change-log: 'classpath:changelog.xml'
```

Futtathatjuk parancssorból a következő módon: 

```text
java -jar liquibase.jar \
      --driver=com.mysql.jdbc.Driver \
      --classpath=jdbcdriver.jar \
      --changeLogFile=changelog.xml \
      --url="jdbc:mysql://192.168.99.100/dbdemo" \
      --username=myuser \
      --password=mypass \
      update
```

Illetve akár Maven vagy Gradle segítségével is. 

Természetesen sok egyéb típusú műveleteket is végrehajthatunk, feltételeket szabhatunk egyes _changeSet_ ek futására, 
hibakezelést vezethetünk be... 

További információt a [Liquibase oldalán ](http://www.liquibase.org/documentation/index.html)találhattok. 

A példa forráskódja megtalálható [GitHubon](https://github.com/zlaval/database/).
