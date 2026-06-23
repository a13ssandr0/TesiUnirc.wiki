# Controllo versione

La scrittura di un lavoro di tesi richiede tempo ed è consigliabile che questo
documento non esista in una sola copia, per evitare disastri e per poter lavorare
da più dispositivi (se necessario), è altamente consigliabile usare un software di
controllo versione per poter sempre avere traccia delle modifiche e sincronizzarle
con un server remoto all’occorrenza.

Per svolgere questo compito ci si avvarrà del programma git e del servizio
GitHub.


## Git
Git è un client che permette la creazione e gestione di repository.

### Installazione
#### Installazione su Windows
Cliccando col tasto destro sull’icona di Start, a seconda della versione del sistema
operativo e della configurazione, comparirà una delle tre opzioni sotto, cliccare:
- Powershell (Amministratore)
- Prompt dei comandi (Amministratore)
- Terminale (Admin)

Nel terminale scrivere 
```powershell
winget install git.git
```
Premere "invio".
Al primo utilizzo winget potrebbe
chiedere di accettare i termini, accettare con `y` e poi il tasto invio quando chiede conferma.

#### Installazione su MacOS
In base alle prove effettuate, risulta già installato su MacOS.
Qualora non lo fosse, recarsi nel terminale e scrivere
```sh
git
```
Premere ”invio”. Il programma installerà automaticamente git dopo aver chiesto
conferma per l’installazione degli strumenti sviluppatore.

#### Installazione su Linux
Anche in questo caso l’installazione dipende da distribuzione a distribuzione. Per
le distribuzioni Debian-based, il comando è il seguente:
```bash
sudo apt install git
```

### Configurazione
Per poter usare Git è necessario specificare nome e email dell’utente che lo userà.
Sempre nel terminale inserire questi due comandi (uguali per tutte le piattaforme)
opportunamente modificati con i vostri dati, e premere invio dopo ogni comando. È
molto importante prestare attenzione alle virgolette attorno a nome e email.

```sh
git config --global user.name "Mario Rossi"
git config --global user.email "mario.rossi@unirc.it"
```

NOTA: l'email in questo caso non è necessario che sia una email valida,
molte volte è comodo impostare come campo email `nome_utente@nome_computer`
per rendere più evidente quale utente da quale pc ha effettuato le modifiche.

## GitHub
GitHub è un servizio di hosting per progetti software, che implementa
lo strumento di controllo versione distribuito Git. Dalla pagina
da cui si sta leggendo è possibile registrarsi o accedere al proprio account,
per poter creare un proprio progetto sulla base di questo modello.

La registrazione è una procedura triviale e non è necessario documentarla.

Recarsi alla pagina https://github.com/a13ssandr0/TesiUnirc e premere
il pulsante Use this template in alto a destra e poi cliccare su Create a new
repository.

![](images/github/template.png)

Nella pagina che appare dare un nome alla repository e concludere con Create
repository.

<img src="images/github/new_repo.png" width=680>

Terminato il caricamento, GitHub reindirizzerà l’utente alla sua repository, la
pagina dovrebbe apparire così:

<img src="images/github/new_repo_created.png" width=680>


## Visual Studio Code
Creata la repository personale, è possibile clonarla in vscode.
In caso il menu non dovesse essere come sotto, ma presentasse un errore, nel messaggio d’errore dovrebbe essere presente un pulsante "reload" per ricaricare VSCode,
nel caso non fosse presente nemmeno quello, chiudere e riaprie VSCode.


<img src="images/vscode/vscode_clone_repo.png" width=680>

La prima volta, prima di far selezionare la repository chiederà di accedere con
il proprio account GitHub. Inserire il nome della propria repository per clonarla,
premere invio e selezionare la cartella in cui clonarla. Vscode automaticamente la
scaricherà e aprirà il progetto.
Se tutto è stato configurato correttamente, aprendo il file `main.tex` comparirà
un triangolo verde in alto a destra per compilare il documento e creare il pdf, in
generale il progetto viene ricompilato automaticamente ad ogni salvataggio del file.
Su MacOS è molto probabile che all’esecuzione del compilatore venga restituito
un errore ENOENT, fare riferimento al 
[primo punto della pagina Risoluzione dei problemi](Preparazione-dell'ambiente.md#enoent).