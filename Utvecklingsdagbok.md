# 2019-05-10

## Vad har jag gjort?

* Skapat ER-diagram. Fixat bugfixar. Lagt till support för debug inbyggt i vscode precis när jag är färdig.

## Vad har gått mindre bra?

* Att lägga i fas med utveckligsdagbok?

## Vad ska jag göra nästa gång?

* Lämna in.


# 2019-05-09

## Vad har jag gjort?

* Lagt till en check för att se till att varje kolumn finns innan man gör kallar på get, create, all, etc.

## Vad har gått mindre bra?

* Att hitta ett sätt att inte skriva det på varje funktion, ser inte snyggt ut.

## Vad ska jag göra nästa gång?

* Visa resultatet för Daniel.


# 2019-05-08

## Vad har jag gjort?

* Lagt till funktion så man kan radera dokument. Att databasen skapas dynamiskt utifrån models filerna. Har lagt till tester, för skapande och inloggande för användare + dokument.

## Vad har gått mindre bra?

* Att få till testerna på ett smidigt sätt.

## Vad ska jag göra nästa gång?

* Bättre felhantering.


# 2019-05-07

## Vad har jag gjort?

* Ändrade till consistent naming convention. under_score
* Lade till license.slim som saknades. 
* Ändrade så man måste sätta in de flest fält i alla form fields. Det krävdes innan också men fanns ingenting som stoppade en från att skicka in tomt ändå innan. 
* Posts kan nu ha egna valda bilder. 
* Signup är nu i app.rb.
* Bugfixar, mesta med databasen. 

## Vad har gått mindre bra?

* hålla koll på Bugfixar som uppstår. Ett stort problem var att ändra till consistent naming convention.. 

## Vad ska jag göra nästa gång?

* polish, planerar inte att lägga till några stora funktioner efter nu. 


# 2019-05-06

## Vad har jag gjort?

* Flyttat alla `db.execute` till en Model klass. Har ändrat alla andra ställen för att gå allt baseras runt Model klassen.
* Databasen byggs nu upp ifrån dess respektive klasser. Kolumner och argument finns inskrivna i klasserna. 

## Vad har gått mindre bra?

* Att hålla koll på hur jag skulle designa klass metoderna som finns i Model för att få allt att fungera. 

## Vad ska jag göra nästa gång?

* buggfixar. 
* Undvika komplicerade funktioner i alla models klassur utom just Model. Som User, Document, etc. 


# 2019-05-02

## Vad har jag gjort?

* Har fixat den stabila versionen och försökt att få `store_data()` till att vara generell och generera automatiskt.

## Vad har gått mindre bra?

* Glömde publisera min lokala branch från hemma så var tvungen att arbeta på annat och vänta med det som ligger hemma. Tar för lång tid att implementera igen.

## Vad ska jag göra nästa gång?

* Fixa `Model` klassen och göra alla andra klasser att använda den.


# 2019-05-01

## Vad har jag gjort

* Fått programmet att fungera korrekt för tillfället
* Kan lägga till användare korrekt nu.
* Kan, när man är inloggad, skapa dokument nu.
* Pages läggs nu till automatiskt när dokumentet skapas.

## Vad har gått mindre bra?

* Strukturen på mitt program är inte optimalt och det märks när jag nu har börjat med att implementera Model's singletons in i alla andra klasser.

## Vad ska jag göra nästa gång?

* Ska kolla på strukturen så som jag har kommit hittills och justera behöver utifrån det. Ska också dubbelkolla hur jag ska göra med läraren, att checka av hur jag ligger jämförelse med hur de som läser programmering 2 ligger.


# 2019-04-04

## Vad har jag gjort?

* Har försökt att fixa till att dokumenten sparas, samt att sidnumret följer med in till databasen.

## Vad har gått mindre bra?

* Att hålla koll på vilken sida dokumentet är och spara korrekt in i databasen. Hade även svårt att se till att textarea inte får overflow och byter till nästa sida utan att börja en nya sida på andra raden istället för första.

## Vad ska jag göra nästa gång?

* Ska se till att fixa en temporär lösning som funkar, och sedan arbeta på de funktionerna som kommer att krävas för kursen och lägga till det jag redan kan lägga till.

_De som saknas kommer att läggas till._