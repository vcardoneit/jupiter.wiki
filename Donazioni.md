<h1 align="center">Sezione donazioni</h1>
<p align="center">Tramite questa sezione riusciamo a gestire le donazioni!</p>
<p align="center"><img src="https://i.imgur.com/ivYQMYb.png"></p>

***

## <a href="#addDonz" id="addDonz" name="addDonz">Aggiungere una donazione</a>

Il pulsante "Aggiungi Donazione" aprirà un pop-up dove inserire i vari dati della donazione tra cui:
| Dato | Descrizione |
| ------------- | -------------  |
| `Numero Tessera` | Numero tessera del donatore che effettua la donazione |
| `Data` | La data della donazione |
| `Tipo Donazione` | `Sangue`, `Plasma`, `Piastrine` |

## <a href="#modDonz" id="modDonz" name="modDonz">Modifica donazione</a>

Inserendo l'ID della donazione e cliccando "Modifica Donazione" sarà possibile modificare i dati della donazione.
<br><br>Inoltre, se il donatore ha scelto di ricevere digitalmente i referti, comparirà un'ulteriore campo "Referto" in cui caricare il file del referto in formato pdf, che verrà automaticamente rinominato seguendo il seguente format: ```Referto_NomeDonatore_CognomeDonatore_DataDonazione.pdf```

***

## <a href="#strDonz" id="strDonz" name="strDonz">Storico donazioni</a>

Inserendo il numero della tessera del donatore e cliccando "Storico Donazioni" sarà possibile visualizzare tutte le donazioni effettuate dal donatore.

***

## <a href="#invRef" id="invRef" name="invRef">Invio referti</a>

Per inviare il referto relativo alla donazione, sarà sufficiente modificare la donazione e caricare il referto nell'apposito campo.
<br><br>Dopo aver salvato la modifica verrà inviata automaticamente un'email di notifica al donatore:
```
Gentile nomeDonatore cognomeDonatore,

Ti informiamo che il referto dell'esame relativo alla donazione effettuata il dataDonazione è ora disponibile per essere scaricato nella tua area riservata!
Accedi con le tue credenziali e visita lo storico delle donazioni per scaricare il referto!

Accedi alla tua area riservata

Attenzione! Il file verrà cancellato automaticamente dopo 28 giorni.

Per qualsiasi dubbio e per prenotare la tua prossima donazione visita la nostra pagina web dedicata alla donazione del sangue! Donazione Sangue
```
Grazie ad uno script, il file della donazione verrà automaticamente cancellato dopo 28 giorni.