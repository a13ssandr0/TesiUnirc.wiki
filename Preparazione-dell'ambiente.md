# TeX Live
Essendo il processo più lungo, è consigliabile cominciare con l'installazione di TeX Live.

## Windows
Per l'installazione su Windows scaricare l'installer da https://mirror.ctan.org/systems/texlive/tlnet/install-tl-windows.exe.

L'installer è firmato con una chiave non registrata in Windows, di conseguenza SmartScreen visualizzerà un avviso,
l'installer è completamente sicuro ed è possibile ignorare questo avviso.

<img src="images/texlive/win/1_smart_screen.png" width=400>

Cliccare "Ulteriori informazioni" per mostrare il pulsante "Esegui comunque" e cliccarlo.

<img src="images/texlive/win/2_smart_screen_2.png" width=400>

Nella prima schermata dell'installer scegliere "Install", poi premere "Next" e infine "Install".

<img src="images/texlive/win/3_install_mode.png" width=400>
<img src="images/texlive/win/4_start_installer.png" width=400>

Nella schermata che si apre scegliere il mirror italiano dal menu a tendina.

<img src="images/texlive/win/6_mirror_select.png" width=600>

Dal momento che si userà solo Visual Studio Code per la scrittura, è possibile escludere TeXworks dall'installazione.
Utenti più esperti possono usare le opzioni avanzate per selezionare manualmente i pacchetti da installare
e velocizzare l'installazione. Questa parte non è attualmente oggetto della documentazione e viene lasciata
come triviale esercizio per il lettore.

<img src="images/texlive/win/7_configurator.png" width=400>

L'installazione di tutti i pacchetti può richiedere anche due ore, è possibile continuare a seguire i passaggi successivi di questa guida.

<img src="images/texlive/win/8_download_packages.png" width=400>
<img src="images/texlive/win/9_end_screen.png" width=400>

### Risoluzione dei problemi
In uno dei casi di installazione su Windows il processo non andava a buon fine
nella cartella predefinita, possibili soluzioni:
* Eseguire l'installazione con l'antivirus disattivato
* Riavviare l'installazione come amministratore
* Tornare al passaggio di configurazione dell'ambiente e cambiare la cartella di installazione da `C:/texlive/20XX` a `C:/Programmi/texlive/20XX`.

## MacOS
Per l'installazione su MacOS scaricare https://mirror.ctan.org/systems/mac/mactex/MacTeX.pkg, 
fare doppio clic per installarlo. 
L'installazione su MacOS richiede circa dieci minuti.

Il programma di installazione presenta:
1. una pagina di benvenuto

    <img src="images/texlive/mac/1_introduzione.png" width=600>

2. una pagina ReadMe con ulteriori informazioni

    <img src="images/texlive/mac/2_leggimi.png" width=600>

3. una pagina di licenza software

    <img src="images/texlive/mac/3_licenza.png" width=600>

4. una finestra di dialogo per accettare la licenza

    <img src="images/texlive/mac/4_accettazione_licenza.png" width=600>

5. una pagina di conferma della posizione di installazione

    <img src="images/texlive/mac/5_destinazione.png" width=600>

6. una pagina con il progresso dell'installazione (confermare autenticandosi)

    <img src="images/texlive/mac/6_installazione.png" width=600>

7. una pagina finale

    <img src="images/texlive/mac/7_fine_installazione.png" width=600>

Al termine dell'installazione una finestra di dialogo chiede se si vuole eliminare l'installer,
spostarlo nel cestino per risparmiare spazio su disco.

<img src="images/texlive/mac/8_eliminazione_installer.png" width=600>

### Risoluzione dei problemi
#### ENOENT
Nel caso in cui la compilazione dei documenti dovesse dare un errore di tipo ENOENT, è necessario aggiungere il compilatore al PATH, per farlo aprire un terminale e scrivere:
```bash
nano $HOME/.zshrc
```
Nel file che si apre aggiungere alla fine la riga
```bash
export PATH="/usr/local/texlive/2024/bin/universal-darwin:$PATH"
```
Per sicurezza verificare il percorso, perchè la cartella `2024` cambia
in base alla versione, mentre la cartella `universal-darwin` cambia in base,
non solo alla versione, ma anche all'architettura del processore.<br/>
Dopo questo passaggio è consigliabile chiudere COMPLETAMENTE Visual Studio Code 
dal menù in alto a sinistra e riaprirlo, se non dovesse risolvere, riavviare il computer.

#### Installazione bloccata su `Verifica...`
A volte, l'installatore visualizza una finestra di dialogo che dice 
“Verifica...” e poi l'installazione si blocca. In tutti i casi conosciuti, 
il riavvio del Macintosh risolve il problema. Dopo il riavvio, 
eseguire nuovamente l'installazione.

#### Errori di installazione
Se durante l'installazione vengono segnalati altri problemi, riferirsi alla sezione [Errori di installazione](https://www.tug.org/mactex/mactex-download.html) della guida ufficiale.

#### Collegamento a MacTeX
MacTeX scrive un collegamento simbolico /Library/TeX/texbin che punta alla directory dei binari di TeX Live. Configurare i programmi GUI per utilizzare questo collegamento. I programmi GUI forniti si configurano automaticamente.

## Linux e Unix
Per voi uomini e donne temerari che non avete paura di usare un terminale, 
propongo i comandi per l'installazione su distribuzioni Debian-based:
```bash
sudo apt install texlive-science texlive-latex-extra latexmk \
    texlive-extra-utils texlive-publishers texlive-science texlive-xetex \
    texlive-lang-italian texlive-lang-english
```

# Visual Studio Code
Per la scrittura si userà Visual Studio Code, editor multipiattaforma 
estensibile con numerosi plug-in.
D'ora in poi ci si riferirà ad esso col suo nome breve: vscode.

## Installazione
### Windows, MacOS e distribuzioni Linux senza snap
Per l'installazione su queste piattaforme si consiglia di seguire 
direttamente il sito del programma https://code.visualstudio.com/download.

### Distribuzioni Linux con snap
```bash
sudo snap install code --classic
```

## Configurazione
Installato Visual Studio Code, seguire la configurazione guidata iniziale
(è possibile saltare questo passaggio), una volta terminata,
la schermata presentata sarà simile a questa.

<img src="images/vscode/vscode.png" width=600>

Cliccare su <img src="images/vscode/estensioni_icona.png" width=25>
per aprire il menu delle estensioni.

<img src="images/vscode/vscode_latex_workshop.png" width=600>

Nella barra di ricerca cercare Latex Workshop e premere su installa per avviare l'installazione.