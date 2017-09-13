Specifikationer för inlämning:
Karta:
* Visas med menyn Archive nedfällt
* New Map så visas en fildialog där användaren kan välja en bild
* Bilden ska laddas in och visas i fönstret
* Om bilden är större än fönstret ska rulllistor visas så att man ska kunna scrolla kartan
* Kunna förstora fönstret genom att dra ut det.
*
Position:
* Varje plats har ett namn som anges då platsen skapas, en position och en färg (som bestäms av kategorin).
* Positionen anger helt enkelt platsens pixelkoordinater och ska representeras med en egenskriven klass med namnet Position.
* Position-klassen ska därför förberedas så att dess objekt ska fungera väl som nycklar i hash tabeller.
* Obs den lilla komplikationen att platsens grafiska area räknas från dess övre vänstra hörn, medan platsens position enligt denna tillämpning är triangelns nedre spets. Det kräver lite omräkning av koordinater.

Platser:
* I uppgiften ingår att det ska finnas två typer av platser: NamedPlace som (förutom koordinater, kategori osv) har bara ett namn och en DescribedPlace som (förutom koordinater, kategori osv) har både ett namn och en beskrivande text.
* En plats skapas genom att användaren väljer kategori i listan till höger
* Väljer platstypen med hjälp av radioknapparna vid New-knappen och trycker på knappen New
* Då ska markören över kartan ändras till ett kors (för att markera att nästa klick på kartan skapar en plats)
* och en klick på kartan skapar en plats på den klickade positionen. Obs att det är tänkt att den nedre triangelspetsen visar var platsen finns, så det behövs en viss justering av koordinater för platsen.
* Om ingen kategori är markerad när en plats skapas blir platsen kategorilös och dess färg blir svart.
* Om det redan finns en plats på den klickade punkten ska ett felmeddelande ges – det är endast tillåtet med en plats per position. 
* Efter att platsen är skapad ska inte kartan vara mottaglig för klickning förrän användaren trycker på knappen New igen.
* När en NamedPlace skapas ska användaren ange platsens namn, vilket kan ordnas med en JOptionPane.showInputDialog.
* När en DescribedPlace skapas ska användaren dels ange namnet, dels en beskrivning som (av tekniska skäl) består av bara en rad – detta kan ordnas med en dialog med ett litet formulär (en JPanel).
* En plats ska kunna vara synlig eller gömd (man kan gömma platser man är ointresserad av för att göra kartan mer överskådlig).
* Platsen ska kunna vara markerad eller ej.
* Användaren kunna högerklicka på en plats och då få se dess information i en dialogruta.
* Hantering av om platsen är synlig eller inte kan implementeras med anrop till Swings grafiska komponenters setVisible-metod (Plats-klassen bör givetvis ärva från JComponent). Om platsen visas markerad eller inte ska implementeras i Plats-klassen.
* Användaren ska kunna markera/avmarkera en plats genom att klicka på den med vänster musknapp3. Flera platser ska kunna vara markerade samtidigt. Hur en markerad plats visas kan du bestämma själv, exempelvis kan markerade platser visas med en omgivande röd rektangel.
* Användaren ska kunna klicka på en plats med höger musknapp och då få se information om platsen. Informationen visas i en dialogruta placerad över platsen. Vilken information som visas beror på platstypen: för en NamedPlace visas namnet och koordinaterna och för en DescribedPlace visas namnet med koordinater, samt beskrivningen.
* Programmet måste kunna hålla reda på vilka platser som är markerade – operationerna Hide och Remove arbetar på de markerade platserna.

Search
* Den börjar med att avmarkera ev. platser som är markerade före sökningen, hämtar den söksträngen från sökfältet, och gör alla platser som har detta namn synliga och markerade.
* Resultatet av sökningen presenteras alltså genom att platser med detta namn blir markerade (och synliga om de var gömda förut).
* Search-operationen förutsätter att man snabbt kan få fram alla platser som har angivet namn. Det behövs en lämplig datastruktur som gör det möjligt. Obs att vi låtsas som om antalet platser kan vara mycket stort, sekvensiell genomgång av olämpliga datastrukturer kan därför inte accepteras.
 