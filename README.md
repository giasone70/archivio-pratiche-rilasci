# Archivio pratiche: installazione

Archivio delle pratiche per studi legali, su un solo computer e senza server. Gli installatori si scaricano dalla pagina [Releases](https://github.com/giasone70/archivio-pratiche-rilasci/releases/latest) di questo repository. © 2026 Gioacchino Alessandro Silvestro.

I file non hanno firma digitale. Windows e macOS li segnalano come provenienti da uno sviluppatore non identificato; la prima volta bisogna confermare l’apertura come descritto qui sotto. Le volte successive il programma si apre normalmente.

## Windows 10 e 11

Scaricare `ArchivioPratiche-VERSIONE-Windows.exe`. Se il browser avvisa che il file non viene scaricato di frequente, scegliere di conservarlo. Aprendolo compare la finestra “Windows ha protetto il PC”: fare clic su “Ulteriori informazioni”, poi su “Esegui comunque”. L’installazione non chiede la password di amministratore e crea la voce “Archivio pratiche” nel menu Start (e, se richiesto, sul desktop).

Per disinstallare: Impostazioni, App, App installate, Archivio pratiche. I dati restano in `%LOCALAPPDATA%\Archivio pratiche`.

## macOS

Scaricare il file .dmg adatto al Mac: `macOS-arm64` per i Mac con processore Apple (M1 e successivi), `macOS-x86_64` per i Mac con processore Intel. Il tipo di processore è indicato in menu Apple, “Informazioni su questo Mac”, alla voce Chip o Processore.

Aprire il .dmg e trascinare “Archivio pratiche” nella cartella Applicazioni. Al primo avvio macOS ne blocca l’apertura: chiudere l’avviso, aprire Impostazioni di Sistema, Privacy e sicurezza, scorrere fino al messaggio su “Archivio pratiche” e fare clic su “Apri comunque”, poi confermare con la password del Mac.

Se macOS dice che l’app è danneggiata, aprire il Terminale e digitare:

```
xattr -dr com.apple.quarantine "/Applications/Archivio pratiche.app"
```

I dati restano in `~/Library/Application Support/Archivio pratiche`.

## Linux

Scaricare `ArchivioPratiche-VERSIONE-Linux-x86_64.AppImage` e metterlo in una cartella stabile, per esempio `~/Applicazioni`. Renderlo eseguibile (dal gestore dei file: Proprietà, Permessi, “Consenti l’esecuzione come programma”; oppure `chmod +x` nel terminale) e aprirlo con un doppio clic. Se non si avvia, dal terminale:

```
./ArchivioPratiche-VERSIONE-Linux-x86_64.AppImage --appimage-extract-and-run
```

I dati restano in `~/.local/share/archivio-pratiche`.

## Primo avvio

Il programma apre il browser e chiede il nome dello studio, il nome e la password dell’amministratore e la cartella in cui salvare le copie di sicurezza. Conviene una cartella sincronizzata (OneDrive, Dropbox, iCloud, MEGA) o un disco esterno. Subito dopo è consigliato attivare il codice a due fattori dalla pagina Sicurezza.

Per chiudere il programma si usa “Chiudi l’archivio” in alto a destra; si chiude anche da solo dieci minuti dopo la chiusura dell’ultima scheda dell’archivio.

## Aggiornamenti

Quando esce una versione nuova, l’archivio lo segnala agli amministratori. Su Windows basta il pulsante “Aggiorna adesso”: il programma scarica la nuova versione, ne verifica la firma, fa la copia di sicurezza, la installa e si riapre. Sugli altri sistemi si chiude l’archivio, si scarica e si installa la versione nuova come la prima volta. In entrambi i casi i dati non vengono toccati. Le versioni fino alla 0.2.0 non hanno l’aggiornamento automatico: per passare alla 0.3.0 si installa a mano.

## Password dimenticata

Chiudere l’archivio, creare nella cartella dei dati indicata sopra un file vuoto chiamato `reimposta-accesso` e riaprire il programma: il browser mostrerà la pagina per scegliere una nuova password.
