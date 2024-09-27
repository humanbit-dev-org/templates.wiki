# Creating a *Next.js* app with a *Laravel* backend API using Docker

## Set up a boilerplate to start a new project

<details>
  <summary>
    <h3><em>Downloads</em></h3>
  </summary>

  ### 1.  Steps to Enable Virtualization (VT-x/AMD-V) in BIOS/UEFI [*macOS excluded*]

  Enabling Virtualization (VT-x/AMD-V) in the BIOS is mandatory for WSL2, as it uses virtualization technology to run the Linux kernel.<br>
  This is not required for WSL1, but WSL2 depends on it.

  1.  Restart your computer.
  1.  During startup, press the `BIOS/UEFI` key (typically `Delete`, `F2`, `F10`, or `Esc`, depending on your motherboard/brand).
  1.  Once in the `BIOS/UEFI` menu, navigate to the **Advanced or CPU Configuration** settings (*this varies by manufacturer*).
  1.  Look for an option called **Intel VT-x** (*for **Intel***) or *AMD-V* (*for **AMD***) and enable it.
  1.  Save your changes and exit the `BIOS/UEFI` (*usually* by pressing `F10` and confirming).

      > After rebooting, virtualization will be enabled.

  ### 2.  Install [**Windows Subsystem for Linux (WSL)**](https://learn.microsoft.com/en-us/windows/wsl/) [*Windows only*]

  **WSL** enables the feature that allows [**Linux**](https://www.linux.org/) to run on [**Windows**](https://www.microsoft.com/).<br>
  You'll need a [**Linux** distribution](https://distrowatch.com/) to access the command line, where the [kernel](https://en.wikipedia.org/wiki/Kernel_(operating_system)) (the operating system's core) operates.<br>

  To check if you have any **Linux WSL** distributions installed, follow these steps in **Windows Terminal** or **Command Prompt**:

  1.  **Open Windows Terminal** or **Command Prompt** as administrator.
  2.  Run the following command:

      ```
      wsl --list --verbose
      ```

      This will display a list of all installed **WSL** distributions along with their status and version (**WSL1** or **WSL2**).<br>
      If no distributions are installed, it will show an empty list.

  3.  Install **WSL**:
      In the terminal, run the following command:

      ```
      wsl --install
      ```

  4.  Install OS:

      WSL (Windows Subsystem for Linux) is the infrastructure that allows you to run Linux binaries directly on Windows.<br>
      WSL2 is a more advanced version of WSL, providing better performance and compatibility with Linux applications.<br>

      WSL1: Translates Linux system calls into Windows system calls.<br>
      WSL2: Runs a real Linux kernel in a lightweight VM on Windows (with better performance and compatibility).

      ```
      wsl --set-default-version 2
      ```

      > Since **Windows 10, version 2004**, and **Windows 11**, **WSL2** has become the default version when you install **WSL**, but we'll still run the `--set-default-version 2` command just as a precaution.

      For this setup, *where only CLI access is needed*, [**Debian**](https://distrowatch.com/) is a good lightweight option with standard features.<br>
      It’s minimal, fast, and consumes fewer resources, perfect for just using WSL features without needing a full OS.

      ```
      wsl --install --distribution Debian
      ```

      > At the end of this step, you'll be prompted to create your **UNIX** user.

  5.  Set Debian (or desired distro) as the default.

      ```
      wsl --setdefault Debian
      ```

      > [This ensures that Docker Desktop does not override the default distro with its own.](https://stackoverflow.com/questions/76817989/3wsl-358-error-createprocessparsecommon789-failed-to-translate-z/77000249#77000249)

  <details>
    <summary>
      <h4><b>6.  Configuration for Root, <em>Zsh</em>, and Shell Access [<em>OPTIONAL</em>]</b></h4>
    </summary>

  1.  Make Root User Default and Passwordless
      1.  Set root as the default user:
          1.  Open /etc/wsl.conf:

              ```
              sudo nano /etc/wsl.conf
              ```

          2.  Add the following to set the root user as default:

              ```
              [user]
              default=root
              ```

          3.  Save and exit:
              1.  Press `Ctrl + O` to write the file.
              2.  Press `Enter` to confirm.
              3.  Press `Ctrl + X` to exit.

      2.  Then restart WSL.
          1.  Shut it down:

              ```
              wsl --shutdown
              ```

          2.  Relaunch it:

              ```
              wsl
              ```

      3.  Make root passwordless for sudo:
          1.  Open the `sudoers` file:

              ```
              sudo visudo
              ```

          2.  Add this line for passwordless sudo (use the arrow keys in **Nano**):

              ```
              root ALL=(ALL) NOPASSWD:ALL
              ```

          3.  Save the file:
              1.  Press `Ctrl + O` to write the file.
              2.  Press `Enter` to confirm.
              3.  Press `Ctrl + X` to exit.

  2.  Install **Zsh** and **Oh My Zsh**, and Make **Zsh** Like **Bash**
      If you're looking for a stable, standard shell for scripting and don’t need advanced features, Bash is great.<br>
      If you want advanced customization, powerful features, and an enhanced user experience, Zsh is worth exploring.<br>

      1.  Open your Linux distribution (e.g., `Debian`) from the Start menu or by running `wsl` in a Windows Terminal.
      2.  Install Zsh:

          ```
          apt update && apt install zsh
          ```

      Using Oh My Zsh makes it much easier to get started with customizations.

      3.  Install Oh My Zsh:

          ```
          sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
          ```

      This will install Oh My Zsh and change your shell configuration to use it.

      4.  Set Zsh as the default shell:

          ```
          chsh -s $(which zsh)
          ```

      5.  Modify the Zsh prompt to look like Bash:
          1.  Open .zshrc for editing:

              ```
              nano ~/.zshrc
              ```

          2.  Set the prompt to mimic Bash:

              ```
              PROMPT='%n@%m:%~%# '
              ```

          3.  Save, exit, and apply the changes.

  3.  Enable Access to Zsh from Windows Command Prompt and PowerShell
      -   For Command Prompt:
          -   Create a batch file for `zsh`:
              Open PowerShell as Administrator:

              ```
              echo @wsl zsh > C:\Windows\System32\zsh.bat
              ```

      -   For PowerShell:
          1.  Open PowerShell as Administrator.
          2.  First you should run the following command to change the execution policy to allow scripts or you'll get an error on the next steps:

              ```
              Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
              ```

              > RemoteSigned: This allows local scripts to run without being signed, but scripts downloaded from the internet will need to be signed.<br>
              > CurrentUser: This only changes the execution policy for the current user (which will be Admin), not globally (which is useful).

          3.  When prompted, type `Y` and press `Enter` to confirm.
          4.  Open your profile:

              ```
              notepad $PROFILE
              ```

          5.  Add the following function to the file, save it, and restart PowerShell.

              ```
              function zsh { wsl zsh }
              ```

  4.  Switch between shells
      -   Return the name of the current shell:

          ```
          echo $0
          ```

      -   Check currently logged in user:

          ```
          whoami
          ```

      -   Switch to Bash:

          ```
          bash
          ```

      -   Switch to Zsh:

          ```
          zsh
          ```

      -   Exit WSL to return to Windows Terminal (it may take a few tries as you might have more than one shell open):

          ```
          exit
          ```

  <br>
  </details>

  ### 3.  Download and install [**Visual Studio Code**](https://code.visualstudio.com/Download)
  ### 4.  Download and install [**Docker Desktop**](https://www.docker.com/products/docker-desktop/)
  ### 5.  Download and install [**PuTTY**](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) [*Windows only*]
  ### 6.  Download and install [**WinSCP**](https://winscp.net/eng/index.php) [*Windows only*]
  ### 7.  Download and install [**Cyberduck**](https://cyberduck.io/download/) [*macOS only*]

  <br>
</details>

***

<details>
  <summary>
    <h3><em>Environment</em></h3>
  </summary>

  ### Configure Docker to run essential services, such as the web server and database

  Passaggi tecnici e installazioni:

  Andre dice che con Laravel non si può lavorare in locale a meno che ognuno non installi sul suo computer un tool che gli permetta di avviare MySQL localmente, il PHP e il server Apache. Che probabilmente sono tools differenti da Mac o Windows. Per Windows c'è Lara. Per windows, Andre sa di XAMPP (ma non va bene) e un altro apposta per Laravel, chiamato Laragon per Windows. Per Mac si usa Laravel Valet (da studiarsi).

  Macrotasks - Tasks e subtasks (da organizzare e definire priorita)

  Creare e un repository per il progetto “ricerca e sviluppo”
  Scaricare VSCode
  Scaricare Github Desktop e installarla
  Scaricare e installare Laravel Valet
  Creare un project per il progetto “ricerca e sviluppo”
  Creare milestones
  Chiamare le milestones dentro al repository

  Blade: linguaggio di compilazione che usa Laravel, basato su php, analogo a xsl.

  Siamo partiti dall usare le pagine xsl e renderli utilizzabili da laravel attraverso blade. Abbiamo deciso che non ha più senso procedere con questa traduzione, ma prendiamo solo le parti grafiche del template e invece la blade la facciamo da capo senza tradurla letteralmente dall xsl, ma al limite solo prendendo spunto.

  Va capito come portare le logiche scc e Js sui nuovi progetti: dove vanno messe le cose, perchè l’alberatura di Laravel rispetto a Simfony è molto diversa. Da vedere insieme.

  Capire come far funzionare il watch su Laravel (non dovrebbero esserci problemi)

  Capire come far comunicare le cose, cominciando dal versioning.

  Specificare e definire subtask inerenti allo sviluppo ecommerce, con un occhio a ciò che era già da mettere a posto e non funzionava nel vecchio template.

  Analizzare e fare una lista di ciò che ora non funziona a livello codice (non non di data source mancanti per es o di back end) sul vecchio template, in modo da sapere che non ci si deve ispirare a quelle. E indicare se le stesse funzioni funzionano in altri siti nostri e ispirarsi in quel caso a quelle. Facendo pulizia del codice. Per esempio sul JS.

  Organizzare i nostri JS in un alberatura più funzionale e organizzata, in modo analogo a come abbiamo fatto per il SCSS.

  Come faccio a controllare due codici nel pull se sono codici gicanti?

  Ambiente di sviluppo

  Per svilppare i progetti, ottenendo il massimo da github e dal versionamento, è necessario lavorare su un ambiente di sviluppo condiviso, indipendente dalla macchina con cui lavoriamo. Non è possibile (e nemmeno consigliato) lavorare direttamente sui nostri server linode, e questo per due motivi principali:

    facendo così non avremmo la possibilità di lavorare contemporaneamente sullo stesso file;
    questo approccio significherebbe lavorare direttamente in produzione, o comunque bypassando github, e non è ciò che vogliamo;

  Per ottenere questo flusso, anche considerando il panorama attuale e la necessità di utilizzare tecnologie innovative, abbiamo pensato di utilizzare docker.

  Cos'è docker? Dal sito ufficiale:

  "Docker is an open platform for developing, shipping, and running applications. Docker enables you to separate your applications from your infrastructure so you can deliver software quickly. With Docker, you can manage your infrastructure in the same ways you manage your applications. By taking advantage of Docker's methodologies for shipping, testing, and deploying code, you can significantly reduce the delay between writing code and running it in production."

  Quando si parla di docker, è fondamentale avere coscienza di che cosa sono le seguenti componenti:

    Container -> A container is an isolated environment for your code. This means that a container has no knowledge of your operating system, or your files. It runs on the environment provided to you by Docker Desktop. Containers have everything that your code needs in order to run, down to a base operating system.
    Image -> Same as a container, but not running. You can share images on Docker Hub or your organization, and then run a container based on the image.
    Volumes -> They are used to store and persist data, even after you delete a container.

  Per creare i container, utilizziamo i seguenti file:

    docker-compose.yml -> defines services, networks, and volumes for a multi-container docker application, allowing you to manage multiple containers as a single application
    Dockerfile -> defines the instructions for building a Docker image, specifying the base image, enviroment setup and dependencies installation (which is our use case) and runtime configuration.

  Step by step

  Prima di utilizzare docker, per i sistemi windows è necessario installare e abilitare il sottositema WSL2, poiché verrè utilizzato da docker successivamente per la virtualizzazione.

  Il procedimento è il seguente:

    aprire cmd come amministratore
    inserire il comando "dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart" per installare wsl2
    inserire il comando "dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart" per installare la piattaforma VM
    riavviare il computer
    scaricare e installare l'update per wsl che si trova qui: https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi
    aprire cmd e inserire il comando "wsl --set-default-version 2" per settare come versione di wsl default la versione wsl2
    aprire microsoft store, cercare ubuntu e fare launch
    seguire il prompt inserendo le informazioni quando richieste
    inserire il comando "wsl --list --verbose" per controllare se la versione di wsl è corretta

  fatto ciò è possibile installare docker desktop dal sito ufficiale: https://docs.docker.com/get-docker/?_gl=1*1dgkc9d*_ga*MTc5OTIxNDkxMi4xNzEyMTQxOTc1*_ga_XJWPQMJYHQ*MTcxMjc1MzQxNC4xNC4xLjE3MTI3NTM0MTUuNTkuMC4w

  Fatto ciò, definiamo all'interno del file docker-compose.yml i servizi che abbiamo intenzione di utilizzare:

  version: '8.3' //versione di docker

  services:

    php-apache:
        container_name: php-apache // nome del container
        build: . //per questo servizio utilizziamo il file Dockerfile poiché abbiamo necessità di configurare librerie e pacchetti aggiuntivi
        volumes:
            ./src:/var/www/html // andiamo a definire un volume che crea un collegamento tra la nostra directory src locale e la directory /var/www/html all'interno del container, in questo modo non perderemo i dati
        ports:
            8080:80 //mettiamo in ascolto il servizio sulla porta 8080
    db:
        container_name: db
        image: mysql:latest //andiamo a fare il pull dell'immagine ufficiale di mysql, con la direttiva latest in modo da avere quella più aggiornata
        enviroment:
            MYSQL_ROOT_PASSWORD: *** //definiamo la password di root
            MYSQL_USER: webuser //creiamo l'utenza webuser a cui poi potremo successivamente assegnare i privilegi
            MYSQL_PASSWORD: *** //definiamo la password per l'utenza webuser
        volumes:
            ./db-data:/var/lib/mysql
    phpmyadmin:
        container_name: phpmyadmin
        image: phpmyadmin/phpmyadmin:latest
        enviroment:
            PMA_HOST: db //definiamo l'host del servizio db (ovvero db)
            PMA_POST: 3306 //la porta utilizzata da db
        ports:
            8079:80
        depends_on:
            db //questo servizio dipende dal servizio db

  Come specificato prima, per il servizio php-apache adoperiamo Dockerfile per aggiungere delle dipendenze e configurare correttamente il container:

    Facciamo un apt-update e installiamo le librerie libicu-dev, unzip, zip, curl, ca-certificates, build-essential, software-properties-common e gnupg
    Installiamo nodejs e npm
    Installiamo come pacchetto node globale prettier, per la formattazione dei file, con il relativo plugin per php, e il pacchetto onchange per renderlo automatico
    Installiamo dei pacchetti docker per php, gettext, intl, pdo_mysql per far funzionare correttamente mysql con laravel
    Installiamo composer
    Installiamo sass

  una volta definiti i file, per costruire le immagini e i relativi container, si esegue il comando "docker-compose up -d", dove -d sta per "detached", ovvero che funziona in background. Finito le operazioni di compose, il container sarà gia pronto per essere utilizzato, e per operare al suo interno basta usare il comando "docker exec -it {id_container} bash", dove al posto di {id_container}, senza parentesu graffe, ci va l'id del container a cui si vuole accedere.

  Da qui in poi è possibile creare un progetto laravel con il comando "composer create-project laravel/laravel project_name", o utilizzare github come specificato nella parte iniziale della documentazione.

  A quel punto, dopo il clone (solo dopo il clone, quindi nella fase iniziale), basterà eseguire il comando "composer install" per installare le dipendenze necessarie a laravel e inizializzare il progetto.

  Successivamente il comando "npm install" per installare le dipendenze di node.

  Poi "cp .env.example .env" per copiare la configurazione di esempio e settare i parametri del db.

  Anche "php artisan key:generate" per generare le chiavi dell'applicazione.

  Poi "php artisan migrate" per creare le tabelle nel db.

  Infine "php artisan db:seed" per effettuare il seed all'interno del db, in modo da popolarlo con dati fittizzi.

  PRETTIER

  copiare i file .prettierignore e .prettierrc.json nella directory del progetto, eseguire il comando npm install --save-dev prettier onchange @prettier/plugin-php e all'interno del package.json definire il seguente script prettier-watch": "onchange \"**/*\" --poll 1000 -- prettier --write --ignore-unknown {{changed}}, così da poter eseguire poi npm run prettier-watch per catturare le modifiche dei file e quindi eseguire la loro formattazione

  <br>
</details>

***

<details>
  <summary>
    <h3><em>Application</em></h3>
  </summary>

  ### Install dependencies, configure environment variables, and initialize the **Next.js** frontend

  1.  clone repo

  2.  `composer install` nella root

  3.  copy `.env` from progetti apperti (drive)

  4.  `php artisan key:generate`

  5.  `cd frontend/`

  6.  `pnpm install`

  7.  `pnpm dev`

  ### Utility commands (used after modifying configuration or route files)

  1.  `php artisan cash:clear`

  2.  `php artisan route:clear`

  3.  `php artisan config:clear`

  ### Install Backpack for Laravel (Database utility)

  1.  Since we are inside Docker, the application's port 80, internally, is already exposed on port 80, not port 8080 (which is used to access the container externally). We must therefore temporarily modify the `.env` file as follows: `APP_URL=http://localhost:80/templates/public`

  2.  `composer require backpack/crud`

  3.  `php artisan backpack:install` following the prompt

  4.  `chmod -R 775 storage/` and `chown -R www-data:www-data storage`

  5.  The admin panel will now be accessible here: `http://localhost:8080/templates/public/admin`

  <br>
</details>

***

<details>
  <summary>
    <h3><em>Version control</em></h3>
  </summary>

  ### Manage code changes and track revisions with GitHub

  Flusso di Versioning Github NB Prima di tutto bisogna, dal repository del template crearne uno con il nome del progetto che si sta per iniziare. Ogni progetto avrà un repositorio.

  Branch: Un ramo. Va creato per cambiamenti molto grossi, come una feature grossa ancora in sviluppo (tipo la form o la navbar ecc). Mentre si usa ancora quella precedente fino a che è ultimata. Quando il branche è stabile va “mergiato” con la versione precedente. Può essere usato per un repository intero o per una parte del repository.

  Metodo di lavoro parallelo per qualunque dipo di progetto: a) clone: trasportare su locale pari pari il repository. All’inizio del lavoro quando ancora non si è è lavorato sul progetto. Code ---- > “Open with git hub desktop” significa che aprirà l app desk e lo clona li. SI può fare anche dall app desk.

  Lavora in locale e salva. Appena salvato in locale vado sull app e vedo che mi appaiono i due codici vecchio e nuovo, vicino.

  Commit: letterlmente chiudere il “pacchetto” e do il nome al pacchetto (quando c’è un cambiamento rilevante, non se è un micro aggiustamento. Farlo sempre in inglese, sia titolo che descrizione) prima di fare il pusch. In questo commit c’è anche la parte di scrivere il mcommit: dargli un titolo e una spiegazione di ciò che ho fatto. Se ho fatto qualcosa di minimamente rilevante. Decideremo insieme il grado di rolevanza

  Fetch: in questo passaggio github mi mostra se ci sono state modifiche da qualch ealtro utente rispoetto all’ultima versione del repositorhy che ho io sul mio locale (rispetto all ultimo clone o al mio pull precedente). Lì guardo il codice manualmente. I fetch ti prende le cose ma non sovrappone le differenze. Quindi non c’è rischio, in questo step, di sputtanare le cose. E’ solo un controllo (non sempre c’è questo passaggio. Da vedere in seguito quando si e quando no) cherry picking: controllo manuale dei due codici per verificare che nessuno abbia fatto in locale e pushato mofiche in contrasto con modifiche fatte da altri. Questo controllo deve essere fatto da tutti, e da ognuno nel momento immediatamente seguente a quando fa il proprio pussh. Se uno sa che è l ynico ad aver fatto modiiche, questo passaggio diventa superfluo. Va approfondito nel caso le modifiche non siano in armonia (per esempio condice front end statico con cicli dinamici fatti da Borreca), va armonizzato il codice, come facciamo adesso. Githubb ti nostra che c’è qualcosa da controllare solo se verifica che ci sono incongruenze.

  Push (trasferisce modifiche fatte in locale su repository di github). Prima di tutto ciò ho solo fatto chiuso e nominato il pacchetto e verificato se c erano incogruenza. Il push è il passaggio in cui fisicamente il pacchetto appena chiuso viene caricato su github al sostituendo precedente, che però rimane sulla history (questo è il concetto di versioning) - faccio FEch e vedo il pacchetto nuovo. merge: unire le modifiche fatte da tutti in locale, pullate , controllate col cherry pick, e pushate. Questo diventa il nostro repository aggiornato, che verrà preso dal prossimo che farà il pull. Pull (deploy) mettere tutto quello che c’è su github sul servere. Non c’è più bisogno di controllare nulla, perchè è stato controllato tutto da tutti negli step precedenti. Ad Check: aprire la pagina inerente alle modifiche fatte e verificare che nel deploy non si sia sputtanato nulla. Se si è sputtanato qualcosa, si torna su github e si fa un “rollback”, tipo un Undu, ma non così immediato, c’è da studiarselo.

  N.B.: Mai fare commit direttamente sulla sorgente (cioè sul sito) se lo faccio dall app è sincronizzato sul mio locale. E così va bene e si evitano casino.

  <br>
</details>