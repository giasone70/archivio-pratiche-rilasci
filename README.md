# Archivio pratiche

Archivio delle pratiche per studi legali, su un solo computer e senza server. © 2026 Gioacchino Alessandro Silvestro.

Il programma si scarica dalla pagina [Releases](https://github.com/giasone70/archivio-pratiche-rilasci/releases/latest): scegliere lo zip del proprio sistema, `ArchivioPratiche-VERSIONE-Windows.zip` per Windows 10 e 11 oppure `ArchivioPratiche-VERSIONE-Linux-x86_64.zip` per Linux. Ogni zip contiene il programma e il file `Archivio pratiche - Istruzioni.pdf`, con l’installazione e l’uso spiegati passo per passo. Gli altri file della pagina (`.exe` e `aggiornamento-windows.json`) servono all’aggiornamento automatico.

## Windows

Estrarre lo zip (clic destro, “Estrai tutto”) e aprire `ArchivioPratiche-VERSIONE-Windows.exe`. Il programma non ha una firma digitale a pagamento: alla finestra “Windows ha protetto il PC” fare clic su “Ulteriori informazioni” e poi su “Esegui comunque”. L’installazione non chiede la password di amministratore e crea la voce “Archivio pratiche” nel menu Start. I dati restano in `%LOCALAPPDATA%\Archivio pratiche`.

Le nuove versioni si installano dal programma stesso con il pulsante “Aggiorna adesso”, che compare agli amministratori quando ne esce una.

## Linux

Estrarre lo zip, spostare il file `.AppImage` in una cartella stabile (per esempio `~/Applicazioni`) e aprirlo con un doppio clic; se non risulta eseguibile, renderlo tale da Proprietà, Permessi, oppure con `chmod +x`. Se non si avvia, dal terminale:

```
./ArchivioPratiche-VERSIONE-Linux-x86_64.AppImage --appimage-extract-and-run
```

I dati restano in `~/.local/share/archivio-pratiche`. Per aggiornare si chiude l’archivio e si sostituisce il file `.AppImage` con quello della nuova versione.

## Password dimenticata

Chiudere l’archivio, creare nella cartella dei dati un file vuoto chiamato `reimposta-accesso` e riaprire il programma: il browser mostrerà la pagina per scegliere una nuova password.
