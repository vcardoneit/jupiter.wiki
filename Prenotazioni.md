<h1 align="center">Sezione prenotazioni</h1>
<p align="center">Tramite questa sezione riusciamo a gestire le prenotazioni</p>
<p align="center"><img src="https://i.imgur.com/1m74BQs.png"></p>

***

## <a href="#addPrd" id="addPrd" name="addPrd">Aggiungere prenotazione</a>

L'inserimento di una prenotazione avviene tramite l'endpoint API `/api/addprt` inserendo i seguenti dati
| Dato | Descrizione |
| ------------- | -------------  |
| `nome` |  |
| `telefono` |  |
| `data` |  |
| `analisieffettuate` | L'utente ha effettuato le analisi predonazione? (Si/No) |

***

## <a href="#confPrt" id="confPrt" name="confPrt# ">Conferma prenotazione</a>

Inserendo l'ID della prenotazione e cliccando "Conferma prenotazione":
* se l'utente è già un donatore verrà semplicemente eliminato il record
* se l'utente invece è un potenziale donatore, ed ha effettuato le analisi di idoneità, vengono automaticamente inseriti i dati nella sezione "Idoneità" e lo status di idoneità viene posto "In attesa".

***

## <a href="#delPrt" id="delPrt" name="delPrt#">Elimina prenotazione</a>

Inserendo l'ID della prenotazione e cliccando "Elimina prenotazione" verrà semplicemente eliminato il record

***

## <a href="#notPrt" id="notPrt" name="notPrt#">Notifica prenotazioni</a>

Poiché le donazioni avvengono ogni venerdì, il sistema controlla il giorno precedente la presenza di prenotazioni e invia una notifica con un riepilogo alle email specificate nella variabile d'ambiente `NOTIFYEMAIL`