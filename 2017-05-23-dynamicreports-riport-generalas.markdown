Gyakran szükséges bizonyos adatokat vizualizáli az ügyfeleknek különféle szempontok alapján. 
Ebben lehet segítségünkre a _DynamicReports_ , mely egy JasperReports alapú, könnyen használható, teljesen Javaból összeállítható 
riport szerkesztő könyvtár. 

A példában egy fizetéseket tároló listát jelenítünk meg. A riport sorai a következő oszlopokat tartalmazzák: 
    
```java    
@Getter
@Setter
@Builder
public class ReportRow {
    private String name;
    private Integer salary;
    private String address;
    private String job;
}
```   

A riport összeállítása mindössze pár sor: 
    
```java     
public class ReportGenerator {

    public static void main(String[] args) {
    
        try (OutputStream outputStream = new FileOutputStream("report.pdf")) {
    
            StyleBuilder boldCentered = stl.style()
                    .bold()
                    .setHorizontalTextAlignment(HorizontalTextAlignment.CENTER);
    
            StyleBuilder columnTitleStyle = stl.style(boldCentered)
                    .setBorder(stl.pen1Point())
                    .setBackgroundColor(Color.LIGHT_GRAY);
    
            TextColumnBuilder<Integer> salaryColumnBuilder =
                    Columns.column("Salary", "salary", DataTypes.integerType());
    
            TextColumnBuilder<String> nameColumnBuilder =
                    Columns.column("Name", "name", DataTypes.stringType());
    
            Bar3DChartBuilder salaryChart = cht.bar3DChart()
                    .setTitle("Salary")
                    .setCategory(nameColumnBuilder)
                    .addSerie(cht.serie(salaryColumnBuilder));
    
            report()
                    .setColumnTitleStyle(columnTitleStyle)
                    .highlightDetailEvenRows()
                    .title(cmp.text("Salary").setStyle(boldCentered))
                    .columns(
                            nameColumnBuilder,
                            Columns.column("Job", "job", DataTypes.stringType()),
                            Columns.column("Address", "address", DataTypes.stringType()),
                            salaryColumnBuilder
                    )
                    .subtotalsAtSummary(sbt.sum(salaryColumnBuilder))
                    .summary(salaryChart)
                    .setDataSource(reportData())
                    .toPdf(outputStream);
    
        } catch (DRException | IOException e) {
            throw new RuntimeException(e);
        }
    
    }

    private static List<ReportRow> reportData() {
        List<ReportRow> rows = new LinkedList<>();

        rows.add(ReportRow.builder()
                .address("Budapest")
                .job("Developer")
                .name("Gipsz Jakab")
                .salary(2100)
                .build());

        [...]

        return rows;
    }
}
```    

**[7. - 13. sor]** 
>Először létrehozunk két stílust, az első a címsor, a második az oszlopok fejlécének stílusa.
 
**[15. - 19.]** 
>Létrehozzuk a név és fizetés oszlopokat. Mivel a többi oszlopot csak egyszer használjuk, így azokat inline példányosítjuk. 

**[21. - 24.]** 
>Egy oszlopdiagramot hozunk létre, melynek kategóriája a dolgozók neve, az értékkészlete pedig a dolgozók bére. 

**[26]** 
>A _DynamicReports_ osztály statikus _report()_ metódusa visszaad egy _JasperReportBuildert_ , melyet felhasználva 
paraméterezhetjük a riportot. 

**[27. - 29.]** 
>Beállítjuk a stílusokat, címsort, valamint minden páros sort színezünk. 

**[30. - 35.]** 
>Beállítjuk a kívánt oszlopokat. A _fieldName_ paraméternek meg kell egyeznie a pojo osztályban lévő mezőnévvel. 

**[36]** 
>A fizetést tartalmazó oszlopban szereplő értékeket az oszlop alatt összesítjük. 

**[37]** 
>Beállítjuk a korábban létrehozott diagramot.

**[38]** 
>Átadjuk az adatokat, melyeket a _reportData()_ függvényben állítunk össze. 

**[39]** 
>A kimeneti streamre exportáljuk a riportot pdf formátumban. 

Elkészült a riportunk: 

![picture alt](https://github.com/zlaval/blog/blob/master/img/dynamic1.jpg "diagram")

A forrás elérhető [GitHubon ](https://github.com/zlaval/Report) 

A DynamicReports hivatalos oldala [itt](http://dynamicreports.org/examples/examples-overview).
