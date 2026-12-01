# Custom validatie tijdens afcoderen

Tijdens het afcoderen roept het autoscript een functie
“Custom_ValidationCheck” uitgevoerd. Als parameter wordt een
javascript object met de status code die is geklikt doorgegeven. Als
resultaat geeft deze functie een boolean terug die aangeeft of het
afcoderen door mag gaan of niet.

Deze functie oproep wordt vooral gebruikt om extra veld controles te
laten uitvoeren op basis van de afcodering die is gekozen. Bijvoorbeeld
om bij een nieuwe afspraak te controleren dat de NAW gegevens wel
compleet zijn ingevuld, of dat er een email adres voor de lead is
ingevuld. Doorgaans wordt deze functie in de variabele `SCRIPT.HEADER`
geplaatst.

```javascript
function Custom_ValidationCheck(status) {

switch(status.code)
{
    case "780":
        // Afspraak
        setFieldValue("script_app_email_to", getFieldValue("script_name_email"));
        setFieldValue("script_exp_app","");
        break;
    case "710":
        // Stuur informatie + nabellen
        if(getFieldValue("script_info")=="")
        {
            status.errors.add("Kies eerst een informatiepakket");
        }
        if(getFieldValue("script_info_email_to")=="")
        {
            status.errors.add("Kies een email adres voor de verzending");
        }
        if(!checkValidEmail("script_info_email_to"))
        {
            status.errors.add("Het opgegeven email adres is niet geldig");
        }
        if(status.errors.length() == 0)
        {
            // Last check still valid
            setFieldValue("script_exp_info","");
        }
        break;
}
return (status.errors.length() == 0);
}
```

> In bovenstaande voorbeeld kan ook gebruik worden gemaakt van de `id` property in plaats van `code`.

In deze voorbeeld functie wordt bijvoorbeeld voor het versturen van
informatie (code 710) gecontroleerd of de diverse verplichte velden wel
zijn gevuld. Zo niet dan wordt de errors collectie van het status object
gevuld met een melding die vervolgens door het autoscript wordt
afgebeeld.

Het interne status object heeft de volgende velden die kunnen worden
uitgelezen en gebruikt.

<table>
<thead>
<tr class="header">
<th>Veld</th>
<th>Werking</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>Dit is de (interne) unieke code van de belopdrachtstatus</td>
</tr>
<tr>
<td>code</td>
<td>Dit is de code van de belopdrachtstatus die de agent heeft geklikt om af te coderen. Wij hanteren standaard een 3-cijferige code bij de belopdrachtstatussen maar de waard die je hier gebruikt is de waarde die bij de belopdrachtstatus is vastgelegd.</td>
</tr>
<tr>
<td>logicalcategory</td>
<td><p>Dit is het type veld van de belopdrachtstatus zoals ingesteld op het tabblad “Type en Tijd”. Mogelijk waarden zijn:</p>
<p>1 – Niet bereikt</p>
<p>2 – Terugbellen</p>
<p>3 – Verwerkt</p></td>
</tr>
<tr>
<td>prioritycategory</td>
<td><p>Dit is de prioriteitscategory van de belopdrachtstatus. Mogelijke waarden:<br />
1 – Niet bereikt hoog</p>
<p>2 – Terugbellen laag</p>
<p>3 – Verwerkt</p>
<p>4 – Systeem</p>
<p>5 – Niet bereikt laag</p>
<p>6 – Terugbellen hoog</p></td>
</tr>
<tr>
<td>errors</td>
<td>Een collectie met fouten. Via de Add functie kunnen aan de errors collectie extra meldingen worden toegevoegd (zie ook het voorbeeld)</td>
</tr>
<tr>
<td>callbackexpr</td>
<td>Hiermee kan tijdens het afcoderen het standaard gedrag van de belopdrachtstatus worden overschreven voor wat betreft de terugbeltijd expressie.</td>
</tr>
<tr>
<td>callbackagent</td>
<td>Volledige pad+naam van de agent die als terugbelagent moet worden ingesteld.</td>
</tr>
<tr>
<td>mincallbackexpr</td>
<td>Als callbackexpr maar nu voor de betreffende parameter</td>
</tr>
<tr>
<td>maxcallbackexpr</td>
<td>Als callbackexpr maar nu voor de betreffende parameter</td>
</tr>
<tr>
<td>autoselect</td>
<td>Een boolean veld dat aangeeft dat CallPro direct moet afcoderen en <strong>niet</strong> eerst het popupvenster van CallPro moet afbeelden.</td>
</tr>
<tr>
<td>entrynote</td>
<td>Door dit veld te vullen kan het notitieveld worden gezet met de betreffende waarde. Deze waarde heeft voorrang boven een waarde die de agent in een veld in het belscript heeft ingevuld.</td>
</tr>
</tbody>
</table>
