L'installazione dei programmi verrà documentata per le tre principali piattaforme
* Windows
* MacOS
* Linux e Unix-like

# TeX Live
Essendo il processo più lungo, è consigliabile cominciare con l'installazione di TeX Live.

ATTENZIONE:<br/>
Nel progetto di esempio viene usato il pacchetto minted per la colorazione della sintassi.
L'uso di questo pacchetto richiede l'interprete Python con il modulo pygments installato.

Seguire questa facile guida per installare Python https://www.aranzulla.it/come-installare-python-1210886.html,
mettere la spunta sulla casella "Aggiungi Python 3.X al PATH", finita l'installazione, cliccare su "Disable PATH length limit".

Successivamente aprire un terminale in cui digitare `pip install Pygments` per installare il suddetto modulo
(dopo ogni comando inserito nel terminale, anche nei casi successivi, premere invio per eseguire il comando).

## Windows
Per l'installazione su Windows scaricare l'installer da https://mirror.ctan.org/systems/texlive/tlnet/install-tl-windows.exe.

L'installer è firmato con una chiave non registrata in Windows, di conseguenza SmartScreen visualizzerà un avviso,
l'installer è completamente sicuro ed è possibile ignorare questo avviso.

![](https://github.com/a13ssandr0/TesiUnirc/blob/main/images/texlive/win/1_smart_screen.png)

Cliccare "Ulteriori informazioni" per mostrare il pulsante "Esegui comunque" e cliccarlo.

![](https://github.com/a13ssandr0/TesiUnirc/blob/main/images/texlive/win/2_smart_screen_2.png)

Nella prima schermata dell'installer scegliere "Install", poi premere "Next" e infine "Install".

![](https://github.com/a13ssandr0/TesiUnirc/blob/main/images/texlive/win/3_install_mode.png)
![](https://github.com/a13ssandr0/TesiUnirc/blob/main/images/texlive/win/4_start_installer.png)

Nella schermata che si apre scegliere il mirror italiano dal menu a tendina.

![](https://github.com/a13ssandr0/TesiUnirc/blob/main/images/texlive/win/6_mirror_select.png)

Dal momento che si userà solo Visual Studio Code per la scrittura, è possibile escludere TeXworks dall'installazione.
Utenti più esperti possono usare le opzioni avanzate per selezionare manualmente i pacchetti da installare
e velocizzare l'installazione. Questa parte non è attualmente oggetto della documentazione e viene lasciata
come triviale esercizio per il lettore.

![](https://github.com/a13ssandr0/TesiUnirc/blob/main/images/texlive/win/7_configurator.png)

L'installazione di tutti i pacchetti può richiedere anche due ore, è possibile continuare a seguire i passaggi successivi di questa guida.

![](https://github.com/a13ssandr0/TesiUnirc/blob/main/images/texlive/win/8_download_packages.png)
![](https://github.com/a13ssandr0/TesiUnirc/blob/main/images/texlive/win/9_end_screen.png)

### Risoluzione dei problemi
In uno dei casi di installazione su Windows il processo non andava a buon fine
nella cartella predefinita, possibili soluzioni:
* Eseguire l'installazione con l'antivirus disattivato
* Riavviare l'installazione come amministratore
* Tornare al passaggio di configurazione dell'ambiente e cambiare la cartella di installazione da `C:/texlive/20XX` a `C:/Programmi/texlive/20XX`.