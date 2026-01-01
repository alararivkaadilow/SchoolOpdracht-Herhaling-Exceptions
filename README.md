# Errors and Exceptions: Sportheld

In deze applicatie kunnen we gegevens ingeven van een sportheld. Als de gegevens niet voldoen aan de voorwaarden, verschijnt er een boodschap in de text block.

![Screen shot](Data/ScreenShot.png)

Er zijn reeds enkele constanten aanwezig in de code behind om ons het leven wat makkelijker te maken.

## Opstarten

 In de globale variabele victories wordt de waarde van de constante DefaultVictories opgeslagen.

 In lblVictories wordt de waarde getoond die opgeslagen is in victories.

## Validatie van het aantal overwinningen

### Methode ChangeVictories

Deze methode krijgt als informatie of het al dan niet om een toevoeging gaat.

Al naar gelang het geval wordt er één bij **victories** bijgeteld of afgetrokken. Zorg ervoor dat er in het geval van een overflow een exception wordt gegooid.

### BtnChangeVictory_Click

Deze event handler wordt uitgevoerd bij een klik op **btnRemoveVictory** en **btAddVictory**.

Op basis van de naam van de button (sender) wordt een call gemaakt naar **ChangeVictories**.

Als er zich een OverflowException voordoet, wordt de tekst uit **InvalidVictories** getoond.

Doet er zich een andere fout voor, dan wordt de tekst getoond 'Er is een fout opgetreden:', gevolgd door de Message van de Exception die zich heeft voorgedaan.

## Validatie van de naam en de datum van de laatste overwinning

### Methode ValidateName

Deze methode ontvangt een naam en gaat na of de lengte van de naam ten minste 6 tekens lang is.
Hierbij worden spaties vooraan of achteraan de doorgegeven tekst eerst verwijderd.

Voldoet de input niet, dan wordt er een exception gegooid omdat het argument dat bij de call werd meegegeven niet aan de voorwaarden voldoet. Gebruik hierbij de tekst uit **InvalidNameException**.

Is er geen probleem met de input, dan wordt de eventueel aangepaste tekst geretourneerd.

### BtnValidate_Click (Name)

- De naam wordt opgehaald uit de GUI.
- Er wordt nagegaan of de input valied is.
  - Zo ja, dan:
    - verschijnt de boodschap 'De input is correct'
    - wordt de tekst in **txtName** geselecteerd
    - wordt de cursor in **txtName** geplaatst
  - Zo niet, dan verschijnt de boodschap die meegegeven is bij de exception.

### Methode ValidateLastVictory

Deze methode krijgt de input van **dtpLastVictory** binnen (let op het datatype!).

Als de datum in de toekomst ligt, wordt een exception gegooid met de tekst in **InvalidDateException**. Kies een exception die erop wijst dat het doorgegeven argument niet binnen de gewenste grenzen ligt.

Als er overwinningen zijn, mag de datum niet leeg zijn. Gooi in het geval van een fout tegen deze regel een ArgumentNullException, met de tekst in **DateNullException**

### BtnValidate_Click (LastVictory)

- De input wordt opgehaald uit **dtpLastVictory**.
- Er wordt via **ValidateLastVictory** nagegaan of de datum correct is.
  - Zo ja, dan verschijnt de boodschap 'De input is correct'.
  - Zo niet, dan:
    - verschijnt de boodschap die meegegeven is bij de exception
    - wordt de geslecteerde datum op vandaag gezet
    - wordt de cursor in **dtpLastVictory** geplaatst


Na de validatie van de input in **dtpLastVictory** probeer je de input op te slaan in een variabele van het type DateTime. Ga na wat er gebeurt als je geen datum hebt geselecteerd.

Als deze exception zich voordoet én het aantal overwinningen is één of meer, dan wordt de tekst uit **DateNullException** getoond. Anders wordt de exception genegeerd (je doet dus niks).

Doet er zich een andere fout voor, dan wordt de tekst getoond 'Er is een fout opgetreden:', gevolgd door de Message van de Exception die zich heeft voorgedaan.
