# Utvecklingsdagbok

## 2019-05-10

### Vad har jag gjort?

* Skapat ER-diagram. Fixat bugfixar. Lagt till support för debug inbyggt i vscode precis när jag är färdig.

### Vad har gått mindre bra?

* Att lägga i fas med utveckligsdagbok?

### Vad ska jag göra nästa gång?

* Lämna in.


## 2019-05-09

### Vad har jag gjort?

* Lagt till en check för att se till att varje kolumn finns innan man gör kallar på get, create, all, etc.

### Vad har gått mindre bra?

* Att hitta ett sätt att inte skriva det på varje funktion, ser inte snyggt ut.

### Vad ska jag göra nästa gång?

* Visa resultatet för Daniel.


## 2019-05-08

### Vad har jag gjort?

* Lagt till funktion så man kan radera dokument. Att databasen skapas dynamiskt utifrån models filerna. Har lagt till tester, för skapande och inloggande för användare + dokument.

### Vad har gått mindre bra?

* Att få till testerna på ett smidigt sätt.

### Vad ska jag göra nästa gång?

* Bättre felhantering.


## 2019-05-07

### Vad har jag gjort?

* Ändrade till consistent naming convention. under_score
* Lade till license.slim som saknades. 
* Ändrade så man måste sätta in de flest fält i alla form fields. Det krävdes innan också men fanns ingenting som stoppade en från att skicka in tomt ändå innan. 
* Posts kan nu ha egna valda bilder. 
* Signup är nu i app.rb.
* Bugfixar, mesta med databasen. 

### Vad har gått mindre bra?

* hålla koll på Bugfixar som uppstår. Ett stort problem var att ändra till consistent naming convention.. 

### Vad ska jag göra nästa gång?

* polish, planerar inte att lägga till några stora funktioner efter nu. 


## 2019-05-06

### Vad har jag gjort?

* Flyttat alla `db.execute` till en Model klass. Har ändrat alla andra ställen för att gå allt baseras runt Model klassen.
* Databasen byggs nu upp ifrån dess respektive klasser. Kolumner och argument finns inskrivna i klasserna. 

### Vad har gått mindre bra?

* Att hålla koll på hur jag skulle designa klass metoderna som finns i Model för att få allt att fungera. 

### Vad ska jag göra nästa gång?

* buggfixar. 
* Undvika komplicerade funktioner i alla models klassur utom just Model. Som User, Document, etc. 


## 2019-05-02

### Vad har jag gjort?

* Har fixat den stabila versionen och försökt att få `store_data()` till att vara generell och generera automatiskt.

### Vad har gått mindre bra?

* Glömde publisera min lokala branch från hemma så var tvungen att arbeta på annat och vänta med det som ligger hemma. Tar för lång tid att implementera igen.

### Vad ska jag göra nästa gång?

* Fixa `Model` klassen och göra alla andra klasser att använda den.


## 2019-05-01

### Vad har jag gjort?

* Fått programmet att fungera korrekt för tillfället
* Kan lägga till användare korrekt nu.
* Kan, när man är inloggad, skapa dokument nu.
* Pages läggs nu till automatiskt när dokumentet skapas.

### Vad har gått mindre bra?

* Strukturen på mitt program är inte optimalt och det märks när jag nu har börjat med att implementera Model's singletons in i alla andra klasser.

### Vad ska jag göra nästa gång?

* Ska kolla på strukturen så som jag har kommit hittills och justera behöver utifrån det. Ska också dubbelkolla hur jag ska göra med läraren, att checka av hur jag ligger jämförelse med hur de som läser programmering 2 ligger.


## 2019-04-29

### Vad har jag gjort?

* Ändrade så programmet sparar den data som man får ut ur diffString skript. Hade glömt ändra det förra gången.

### Vad har gått mindre bra?

* Att få det att se ut på ett smidigt sätt. Är väldigt svårt att läsa vilket gör det svårare att förstå som leder till mer förvirring.

### Vad ska jag göra nästa gång?

* Skapa användare, dokument och pages automatiskt istället för manuellt.


## 2019-04-27

### Vad har jag gjort?

* Hållt på med textarea i javascript.
* Skapar Page klassen, för att hålla koll på varje individuell page i ett dokument. Försöker fixa autosparning av page igen.
* Skapar Model klassen, använder inte än.
* Lagt till tabellnamnet för varje klass för att lättare nå den variabeln.

### Vad har gått mindre bra?

* Att få sidorna att sparas på ett effektivt sätt. 
* Att hålla koll i javascript när man ska skapa ett nytt textarea samt ta bort gamla.
* Att hålla det effektivt utan att allt saktas ner. Men också att hålla koll på min kod i javascript filen.

### Vad ska jag göra nästa gång?

* Strukturera klasserna bättre. Göra det mer optimerat, mindre onödiga operationer.
* Börja arbeta med databasen, det som ska vara bedömningsunderlag. Har fokuserat för mycket på javascript även om jag inte behöver.


## 2019-04-21

### Vad har jag gjort?

* Att textarea ändrar storlek beroende på vad som var i den var segt och osmidigt, så löser det genom att lägga till
efter man skriver.
* Lagt till framtida funktioner för att spara, skapa och lägga till nya pages i ett dokument.
* Javascript kan nu lägga till, spara och rader pages.

### Vad har gått mindre bra?

* Att hålla koll på all javascript. Framför allt addEventListener() och hur jag stannar dem.
* Hålla koll på när nya textarea taggar ska skapas

### Vad ska jag göra nästa gång?

* Ska kunna spara dokumentet med pages innehållet och kunna återuppta det efter att ha sparat det.


## 2019-04-04

## Vad har jag gjort?

* Har försökt att fixa till att dokumenten sparas, samt att sidnumret följer med in till databasen.

### Vad har gått mindre bra?

* Att hålla koll på vilken sida dokumentet är och spara korrekt in i databasen. Hade även svårt att se till att textarea inte får overflow och byter till nästa sida utan att börja en nya sida på andra raden istället för första.

### Vad ska jag göra nästa gång?

* Ska se till att fixa en temporär lösning som funkar, och sedan arbeta på de funktionerna som kommer att krävas för kursen och lägga till det jag redan kan lägga till.


## 2019-03-23

### Vad har jag gjort?

* Lagt till user.slim sida.
* Lagt till javascript fil, som kan autospara ett dokument. Iaf kan den hålla koll på när den ska spara och hålla koll på vad den ska spara

### Vad har gått mindre bra?

* CSS var lite jobbigt. Vet man inte behövde men ville ha det ändå.
* Kunna skicka en POST request utan att behöva använda redirect eller ladda om sidan. Löste det med jQuery's Ajax.
* Lära mig setTimeout.

### Vad ska jag göra nästa gång?

* Att textarean ska autoskala med hur mycket man skriver.


## 2019-03-21

### Vad har jag gjort?

* Fixat så index.slim visar alla dokument när man är inloggad
* Lagt till mer CSS.
* Lagt till flash för login + signup.
* Fixa gemfile igen.
* Lade till scss till --ignore option i rakefile för rerun.

### Vad har gått mindre bra?

* CSS var lite jobbigt. Vet man inte behövde men ville ha det ändå.
* Kunna skicka en POST request utan att behöva använda redirect eller ladda om sidan. Löste det med jQuery's Ajax.
* Lära mig setTimeout.

### Vad ska jag göra nästa gång?

* Att textarean ska autoskala med hur mycket man skriver.


## 2019-03-17

### Vad har jag gjort?

* Första commit
* Lagt till de första slim filerna
  * Layout
  * Header
  * Footer
  * Index
  * Login
  * Sign Up
  * About
* Lagt till en del css (skrivit i scss)
* Skapat app.rb, med funktioner såsom att kunna logga in.
* Började med att importera delar av en väns kod för att ha som struktur i saker som man inte skriver själv. Detta var innan kursen och den enda saken jag hade för att jämföra med vad som pågick i programmerings 2 kursen. Exempel på filer som jag importerade och använde själv:
  * rakefile
  * Gemfile
  * spec_helper.rb
  * login_spec.rb (så jag har något att utgå ifrån i framtiden)
  * seeder.rb (så jag har något att utgå ifrån i framtiden)
  * config.ru
  * environment.rb

### Vad har gått mindre bra?

* CSS var jobbigt. Vet man inte behövde men ville ha det ändå.
* Att bli van i hur man ska strukturera app.rb. Gick mindre bra i att det tog tid, men gick bra till slut.

### Vad ska jag göra nästa gång?

* Ska lägga till så jag kan skriva i något som ska vara ett form av dokument. Får se hur långt det tar och vad jag gör efter det. Ska iaf se hur jag kan spara innehållet och få in det i databasen.


# Notes

* Bugfixar har nästan alltid gjorts vare sig det står eller inte, ibland kändes de för minimala för att dokumentera. För att se vilka de buggarna var kan man titta bland de commits som har gjort och kolla på titlarna.