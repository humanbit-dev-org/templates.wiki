# Creating a *Next.js* app with a *Laravel* backend API using Docker

Bootstrap a boilerplate for new projects.

<details>
  <summary>
    <h2>Setup (VIRTUALIZATION / WSL / SHELLS / APPS)</h2>
  </summary>

  ### 1.  Steps to Enable *Virtualization (VT-x/AMD-V)* in *BIOS/UEFI* [*macOS excluded*]

  Enabling **Virtualization (VT-x/AMD-V)** in the **BIOS/UEFI** interface is mandatory for **WSL 2** because it relies on virtualization technology to run the **Linux** kernel.<br>
  Without it, **WSL 2** will fail to start, restricting the system to **WSL 1** or leading to error messages.<br>
  Although **WSL 1** can function without this, enabling virtualization ensures compatibility with **WSL 2** for better performance and features.

  1.  Restart your computer and press the relevant **BIOS/UEFI** interface key.
  1.  During startup, press the **BIOS/UEFI** interface key (typically [`Delete`][Delete], [`F2`][F2], [`F10`][F10], or [`F1`][F1], depending on your motherboard/brand).
  1.  Once in the **BIOS/UEFI** interface, navigate to the **Advanced or CPU Configuration** settings (*this varies by manufacturer*).
  1.  Look for an option called **Intel VT-x** (*for **Intel***) or **AMD-V** (*for **AMD***) and enable it.
  1.  Save your changes and exit the **BIOS/UEFI** interface (*usually* by pressing `F10` and confirming).

      > <sub>After rebooting, virtualization will be enabled.</sub>

  [Delete]: # "Used by 𝗔𝗦𝗨𝗦, 𝗠𝗦𝗜, 𝗚𝗶𝗴𝗮𝗯𝘆𝘁𝗲, and 𝗔𝗰𝗲𝗿 (𝑜𝑐𝑐𝑎𝑠𝑖𝑜𝑛𝑎𝑙𝑙𝑦)."
  [F2]:     # "Commonly used by 𝗔𝗰𝗲𝗿, 𝗔𝗦𝗨𝗦 (pre-built systems), 𝗗𝗲𝗹𝗹, 𝗟𝗲𝗻𝗼𝘃𝗼 (𝑙𝑎𝑝𝑡𝑜𝑝𝑠), 𝗧𝗼𝘀𝗵𝗶𝗯𝗮, and 𝗦𝗮𝗺𝘀𝘂𝗻𝗴."
  [F10]:    # "Used by 𝗛𝗣 for direct 𝗕𝗜𝗢𝗦/𝗨𝗘𝗙𝗜 interface access (𝙴𝚜𝚌 opens the startup menu)."
  [F1]:     # "Used by 𝗟𝗲𝗻𝗼𝘃𝗼 for direct 𝗕𝗜𝗢𝗦/𝗨𝗘𝗙𝗜 interface access on 𝑑𝑒𝑠𝑘𝑡𝑜𝑝𝑠."

  ### 2.  Activate [*Windows Subsystem for Linux* (*WSL*)](https://learn.microsoft.com/en-us/windows/wsl/) [*Windows only*]

  **WSL** enables the feature that allows [**Linux**](https://www.linux.org/) to run on [**Windows**](https://www.microsoft.com/).<br>
  You'll need a [**Linux** distribution](https://distrowatch.com/) to access the command line, where the [kernel](https://en.wikipedia.org/wiki/Kernel_(operating_system)) (the operating system's core) operates.<br>

  1.  Open **Windows Terminal** (**PowerShell** or **Command Prompt**) <u>as administrator</u> (and leave it open for subsequent steps).
  2.  Install **WSL**:

      For this setup, *where only CLI access is needed*, [**Debian**](https://www.debian.org/) is a good lightweight option with standard features. [#](https://www.microsoft.com/store/productId/9MSVKQC78PK6?ocid=pdpshare)<br>
      It's minimal, fast, and consumes fewer resources, perfect for just using **WSL** features without needing a full OS.

      Run the following streamlined command: [#](https://learn.microsoft.com/en-us/windows/wsl/install-manual)

      ```
      wsl --install --distribution Debian
      ```

      > <sub>At the end of this step, you'll be prompted to create your **UNIX** user.</sub>

  3.  Set default distribution for **WSL**:

      -   **WSL** integration

          Set Debian (or desired distro) as the default.

          ```
          wsl --setdefault Debian
          ```

          > <sub>This ensures that Docker Desktop does not override the default distro with its own.
          [#](https://stackoverflow.com/questions/76817989/3wsl-358-error-createprocessparsecommon789-failed-to-translate-z/77000249#77000249)</sub>

  <br>
  <details>
    <summary>
      4.  <b>WSL</b> version [<em>REFERENCE</em>]
    </summary>
    <br>

  **Windows Subsystem for Linux** (**WSL**) provides the infrastructure to run **Linux** binaries directly on **Windows**.<br>

  > <sub>**WSL 1**: Translates **Linux** system calls into **Windows** system calls.</sub><br>
  > <sub>**WSL 2**: Runs a full **Linux** kernel in a lightweight virtual machine (offering improved performance and compatibility).</sub>

  -   To check which versions are installed, run:

      ```
      wsl --list --verbose
      ```

      > <sub>This will display all installed **WSL** distributions along with their status and version (**WSL 1** or **WSL 2**).</sub><br>
      > <sub>If no distributions are installed, the list will be empty.</sub>

  -   Convert an existing installation to **WSL 2**:

      ```
      wsl --set-version <distribution> 2
      ```

  -   Default future installations to **WSL 2**:

      ```
      wsl --set-default-version 2
      ```

      > <sub>Since **Windows 10 version 2004**, and **Windows 11**, **WSL 2** is the default version for new installations.</sub>

  <br>
  </details>


  ### 3.  Suggested Shell Adjustments for Simplified Navigation [<em>OPTIONAL</em>]

  <details>
    <summary>
      <b>Configuration for Root, <i>Zsh</i>, and Shell Access</b>
    </summary>
    <br>

  To streamline this setup and avoid repeated password prompts, first configure root access and passwordless sudo.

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

  2.  Install **Zsh** and **Oh My Zsh**, and Make **Zsh** Like **Bash** [*Windows only*]

      If you're looking for a stable, standard shell for scripting and don’t need advanced features, Bash is great.<br>
      If you want advanced customization, powerful features, and an enhanced user experience, Zsh is worth exploring.<br>

      1.  Open your Linux distribution (e.g., `Debian`) from the Start menu or by running `wsl` in a Windows Terminal.
      2.  Install Zsh:

          ```
          apt update && apt install zsh
          ```

      Using **Oh My Zsh** makes it much easier to get started with customization.

      3.  Install **Oh My Zsh**:

          ```
          sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
          ```

      This will install Oh My Zsh and change your shell configuration to use it.

      4.  Set **Zsh** as the default shell:

          ```
          chsh -s $(which zsh)
          ```

      5.  Modify the **Zsh** prompt to look like **Bash**:
          1.  Open .zshrc for editing:

              ```
              nano ~/.zshrc
              ```

          2.  Set the prompt to mimic **Bash**:

              ```
              PROMPT='%n@%m:%~%# '
              ```

          3.  Save, exit, and apply the changes.

  3.  Enable Access to **Zsh** from **Windows Command Prompt** and **PowerShell** [*Windows only*]

      -   For Command Prompt:
          -   Create a batch file for `zsh`:
              Open **PowerShell** <u>as administrator</u>:

              ```
              echo @wsl zsh > C:\Windows\System32\zsh.bat
              ```

      -   For **PowerShell**:
          1.  Open **PowerShell** <u>as administrator</u>.

          2.  First you should run the following command to change the execution policy to allow scripts or you'll get an error on the next steps:

              ```
              Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
              ```

              > RemoteSigned: This allows local scripts to run without being signed, but scripts downloaded from the internet will need to be signed.<br>
              > CurrentUser: This only changes the execution policy for the current user (which will be "admin"), not globally (which is useful).

          3.  When prompted, type `Y` and press `Enter` to confirm.

          4.  Open your profile:

              ```
              notepad $PROFILE
              ```

          5.  Add the following function to the file, save it, and restart **PowerShell**.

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

      -   Switch to **Bash**:

          ```
          bash
          ```

      -   Switch to **Zsh**:

          ```
          zsh
          ```

      -   Exit **WSL** to return to **Windows Terminal** (it may take a few tries as you might have more than one shell open): [*Windows only*]

          ```
          exit
          ```

  <br>
  </details>

  >  <sub>**NOTE**: Initial commands here require sudo access to install packages. After completing the setup, you can configure root access to run commands without sudo in the steps below.</sub>


  ### 4.  Download and install [**Visual Studio Code**](https://code.visualstudio.com/Download)

  **Extensions** (check extensions):
  -   https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl
  -   https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack
  -   https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers
  -   https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker


  ### 5.  Download and install [**Docker Desktop**](https://www.docker.com/products/docker-desktop/)


  ### 6.  Download and install <span title="Convenient for everyday GitHub tasks.">[**GitHub Desktop**](https://desktop.github.com/download/)</span> ([GUI](https://docs.github.com/en/desktop)) and <span title="Useful for advanced GitHub procedures.">[GitHub CLI](https://cli.github.com/)</span> ([CLI](https://cli.github.com/manual/gh))


  ### 7.  Download and install [**PuTTY**](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) [*Windows only*]


  ### 8.  Download and install [**WinSCP**](https://winscp.net/eng/index.php) [*Windows only*]


  ### 9.  Download and install [**Cyberduck**](https://cyberduck.io/download/) [*macOS only*]

  <br>
</details>

***

<details>
  <summary>
    <h2>Environment (DOCKER / DB INFRA)</h2>
  </summary>

  ### Configure Docker to run essential services, such as the web server and database

  Check extensions:
  [#](https://hots.dev/setup-wsl-and-docker-on-windows/) · 
  [#](https://docker-docs.uclv.cu/docker-for-windows/wsl/)

  **Docker** is a platform for building, shipping, and running applications in containers.

  -   **Key Concepts**:

      +   *Containers*: Lightweight, isolated environments that include everything needed to run an app.
      +   *Images*: Read-only templates used to create containers. They can be shared via **Docker Hub**.
      +   *Volumes*: Store persistent data that remains even after a container is deleted.

  <details>
    <summary>
      •&nbsp;&nbsp;<b>Docker Hub</b>:
    </summary>
    <br>

  This process doesn't involve a GUI on the **Docker Hub** interface; it's all done via the terminal.

  1.  Log in to **Docker Hub** from the terminal:

      ```
      docker login
      ```

      > <sub>Enter your Docker Hub username and password when prompted.</sub>

  2.  Tag your image with your Docker Hub username:

      ```
      docker tag <image-name> <your-dockerhub-username>/<repository-name>:<tag>
      ```

      Example:

      ```
      docker tag my-app:latest yourusername/my-app:latest
      ```

  3.  Push the image to Docker Hub:

      ```
      docker push <your-dockerhub-username>/<repository-name>:<tag>
      ```

      Example:

      ```
      docker push yourusername/my-app:latest
      ```

  > <sub>Your image will now be available on **Docker Hub** under your account.</sub>

  <br>
  </details>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#9702;&nbsp;&nbsp;A public repository for storing and sharing Docker images. Free accounts have limitations (e.g., 1 private repo, 100 GB storage, pull rate limits).

  -   **Limits**:

      +   No fixed container limit, but resource use depends on your system (CPU, RAM).
      +   Docker's free tier limits anonymous image pulls to 100 every 6 hours.

  When you run `docker-compose.yml`, each *service* (such as `php-apache`, `db`, `phpmyadmin`) is started as an individual *container*, and they are grouped together under a label based on the folder name where `docker-compose.yml` is located.

  ### Step by step

  1.  Before using Docker on Windows, install and enable **WSL2**, as Docker relies on it for virtualization (as explained in the [Setup](./Setup) section).
  2.  Bisogna creare una directory dove contenere le configurazioni e i dati dei container virtualizzati (è essenziale che `docker-compose.yml` e `Dockerfile` siano nella stessa directory). Per creare i container, utilizziamo i seguenti file:
  3.  Fatto ciò, definiamo all'interno del file [`docker-compose.yml`](https://drive.google.com/file/d/1buYeS4CSI2Bzsi5m5nuRwUTHhgrBR_yD/view?usp=drive_link) i servizi che abbiamo intenzione di utilizzare.

      <details>
        <summary>
          <code><b>docker-compose.yml</b></code>
        </summary>
        <br>

        ```
        version: '3.9'  # Optional, used for backward compatibility
        ```

        ```
        services:
          php-apache:
            container_name: php-apache  # Name of the container
            build: .  # Build using the Dockerfile in the current directory
            volumes:
              - ./src:/var/www/html  # Map local `src` to `/var/www/html` in the container
            ports:
              - 8080:80  # Expose container port 80 on host port 8080
          db:
            container_name: db  # Name of the container
            image: mysql:latest  # Use the latest MySQL image
            environment:
              MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}  # Set MySQL root password
              MYSQL_USER: webuser  # Create MySQL user `webuser`
              MYSQL_PASSWORD: ${MYSQL_PASSWORD}  # Password for `webuser`
            volumes:
              - ./db-data:/var/lib/mysql  # Persist database data
            ports:
              - 3306:3306  # Expose MySQL port
          phpmyadmin_global:
            container_name: phpmyadmin_global  # Name of the container
            image: phpmyadmin/phpmyadmin:latest  # Use the latest phpMyAdmin image
            platform: linux/amd64  # Specify platform architecture
            environment:
              PMA_HOST: ${PMA_HOST}  # Remote database host
              PMA_USER: webuser  # Database user
              PMA_PASSWORD: ${PMA_PASSWORD}  # Password for `webuser`
              PMA_PORT: 3306  # Database port
            ports:
              - 8078:80  # Expose container port 80 on host port 8078
          phpmyadmin_local:
            container_name: phpmyadmin_local  # Name of the container
            image: phpmyadmin/phpmyadmin:latest  # Use the latest phpMyAdmin image
            platform: linux/amd64  # Specify platform architecture
            environment:
              PMA_HOST: db  # Connect to the `db` service
              PMA_USER: webuser  # Database user
              PMA_PASSWORD: ${PMA_PASSWORD}  # Password for `webuser`
              PMA_PORT: 3306  # Database port
            ports:
              - 8079:80  # Expose container port 80 on host port 8079
            depends_on:
              - db  # This service depends on `db`
        ```
        </details>

      > `docker-compose.yml` -> defines services, networks, and volumes for a multi-container docker application, allowing you to manage multiple containers as a single application.<br>
      > <sub>**NOTE**: In [**YAML**](https://yaml.org/) files (like `docker-compose.yml`), a hyphen indicates an item in a list.</sub>

  4.  Come specificato prima, per il servizio `php-apache` utilizziamo [`Dockerfile`](https://drive.google.com/file/d/1J8UCHyKfUe_MORMjPuTXsysDpBpYgEe4/view?usp=drive_link) per aggiungere delle dipendenze e configurare corretamente il container.<br>

      <details>
        <summary>
          <code><b>Dockerfile</b></code>
        </summary>
        <br>

        ```
        # Base image for the PHP and Apache environment
        FROM php:8.3-apache
        # FROM php:apache  # Use to always pull the latest Apache version

        # Set the working directory for Apache
        WORKDIR /var/www/html

        # Update package lists and install required libraries for system utilities
        RUN apt update -y && \
            apt install -y libicu-dev unzip zip curl ca-certificates build-essential software-properties-common gnupg && \
            apt clean && \
            rm -rf /var/lib/apt/lists/*

        # Install Node.js, npm, and pnpm from NodeSource for the latest versions
        RUN curl -fsSL https://deb.nodesource.com/setup_18.x | bash - && \
            apt install -y nodejs npm && \
            npm install -g pnpm && \
            rm -rf /var/lib/apt/lists/*

        # Install PHP extensions for database and internationalization support
        RUN docker-php-ext-install gettext intl pdo_mysql mysqli && \
            docker-php-ext-enable mysqli

        # Copy Composer from its latest version image
        COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

        # Add Sass to the environment path for easy access
        ENV PATH=$PATH:/usr/local/dart-sass

        # Enable Apache's `mod_rewrite` module for URL rewriting
        RUN a2enmod rewrite

        # Install Sass for CSS preprocessing
        WORKDIR /usr/local
        ARG SASS_VERSION=1.74.1
        ARG SASS_URL="https://github.com/sass/dart-sass/releases/download/${SASS_VERSION}/dart-sass-${SASS_VERSION}-linux-x64.tar.gz"
        RUN curl -OL $SASS_URL && \
            tar -xzf dart-sass-${SASS_VERSION}-linux-x64.tar.gz && \
            rm -rf dart-sass-${SASS_VERSION}-linux-x64.tar.gz

        # Add Sass to the environment `PATH` again to ensure it's properly set
        ENV PATH=$PATH:/usr/local/dart-sass

        # Reset the working directory back to the default
        WORKDIR /var/www/html
        ```
      </details>

      > `Dockerfile` -> defines the instructions for building a Docker image, specifying the base image, environment setup and dependencies installation (which is our use case) and runtime configuration.

  5.  Once the files for building the images and containers are defined, run the command `docker-compose up -d`. The `-d` stands for "detached," meaning it runs in the background. This command should be executed in the terminal from the directory where the previous files were placed.
      1.  Use this command (`docker-compose up -d`) the first time.
      2.  For subsequent runs, you can start the container directly from the **Docker Desktop** interface.
  
  6.  Switch to **VS Code**, open the **Remote Explorer** extension on the left (using the **Dev Containers** extension, which shows the created containers), and select the `php-apache` container. This will be used for working on the code.
      -   To operate inside a container *from the CLI*, use the command `docker exec -it {container_id} bash`. [*OPTIONAL*]
          > <sub>Replace `{container_id}` with the ID of the container you want to access.</sub>

  <br>

  ### Database

  <details>
    <summary>
      Global
    </summary>
    <br>

  **All of the following operations are run *only once* <u>per server</u>.**

  1.  Enable database connection from any IP: [#](https://www.digitalocean.com/community/tutorials/how-to-allow-remote-access-to-mysql)
      -   Open the `mysqld.cnf` file (either on the database server [NOT THE CONTAINER], or with `sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf`) and set `bind-address` to one of the following:

          ```
          bind-address            = *
          ```

          ```
          bind-address            = ::
          ```

          ```
          bind-address            = 0.0.0.0
          ```

  2.  Create a MySQL user `'webuser'@'%'` (indicating a webuser account with no specified host): [#](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql)
      1.  Log into MySQL as root using the OS password:

          ```
          sudo mysql
          ```

      2.  Log into MySQL as root using the MySQL password:

          ```
          mysql -u root -p
          ```

      3.  Create the user with a password:

          ```
          CREATE USER 'webuser'@'%' IDENTIFIED BY '<password>';
          ```

          > <sub>Replace `<password>` with the desired password.</sub>

  **All of the following operations are run *only once* <u>per project</u>.**

  3.  Create the database with UTF-8 encoding: [#](https://dba.stackexchange.com/questions/76788/create-a-mysql-database-with-charset-utf-8/76789#76789)

      ```
      CREATE DATABASE <database-name> CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
      ```

      > <sub>Replace `<database-name>` with the actual database name (use lowercase with no spaces nor hyphens for best practice).</sub>

  4.  Grant the user privileges to operate on the database:

      ```
      GRANT ALL PRIVILEGES ON <database-name>.* TO 'webuser'@'%';
      ```

      > <sub>Replace `<database-name>` with the name you set on the previous step.</sub>

  5.  Refresh privileges: [#](https://www.atlassian.com/data/admin/how-to-grant-all-privileges-on-a-database-in-mysql)

      ```
      FLUSH PRIVILEGES;
      ```

  6.  Exit **MySQL**:


      ```
      EXIT;
      ```

      > <sub>This closes the connection and completes the process.</sub>

  <br>
  </details>

  <details>
    <summary>
      Local [<i>OPTIONAL</i>]
    </summary>
    <br>

  **All of the following operations are run *only once* <u>per project</u>.**

  1.  Switch to **VS Code**, open the **Remote Explorer** extension on the left (using the **Dev Containers** extension, which shows the created containers), and select the "db" container. This will also be used for working on the code.
      -   To operate inside a container *from the terminal*, use the command `docker exec -it {container_id} bash`. [*OPTIONAL*]
          > <sub>Replace `{container_id}` with the ID of the container you want to access.</sub>

  2.  Log into **MySQL** as root using the OS password: (TODO: TESTING)

      ```
      sudo mysql
      ```

  3.  Log into **MySQL** as root using the **MySQL** password:

      ```
      mysql -u root -p
      ```

  4.  Create a user with a password:

      ```
      CREATE USER 'webuser'@'localhost' IDENTIFIED BY '<password>';
      ```

      > <sub>Replace `<password>` with the desired password.</sub>

  5.  Create the database with **UTF-8** encoding:

      ```
      CREATE DATABASE <database-name> CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
      ```

      > <sub>Replace `<database-name>` with the actual database name (use lowercase with no spaces nor hyphens for best practice).</sub>

  6.  Grant the user privileges to operate on the database:

      ```
      GRANT ALL PRIVILEGES ON <database-name>.* TO 'webuser'@'localhost';
      ```

      > <sub>Replace `<database-name>` with the name you set on the previous step.</sub>

  7.  Refresh privileges:

      ```
      FLUSH PRIVILEGES;
      ```

  8.  Exit **MySQL**:


      ```
      EXIT;
      ```

      > <sub>This closes the connection and completes the process.</sub>

  <br>
  </details>

  <br>
</details>

***

<details>
  <summary>
    <h2>Application (NEXT.JS / DB INIT / BACKPACK / SASS / PRETTIER / ESLINT)</h2>
  </summary>

  ### Install dependencies, configure environment variables, and initialize the **Next.js** frontend

  A quel punto, dopo il clone, basterà eseguire il comando "composer install" per installare le dipendenze necessarie a laravel e inizializzare il progetto.
  Successivamente il comando "npm install" per installare le dipendenze di node.
  Anche "php artisan key:generate" per generare le chiavi dell'applicazione.

  X. FARE TUTTI I PROSSIMI STEP SUL TERMINAL DE VS CODE
  Nota: quando si fa partire il terminal di php-apache da VS Code, si parte dalla directory var/www/html di default perché è stato impostato in questo modo sul `docker-compose.yml`:

  ```
  volumes:
      - ./src:/var/www/html
  ```

  1.  Da root.
  1.  Da qui in poi è possibile inizializzare un progetto Laravel con:
      -   Il comando `composer create-project laravel/laravel <project_name>` [SE VUOI PARTIRE DAL ZERO E NON DA UN CLONE DI GITHUB]
      -   Il clone repo, "git clone <nome-repo>", come specificato nella parte iniziale della documentazione
          1.  Go to the repo [templates](https://github.com/humanbit-dev-org/templates).
          2.  Create a new project by clicking "Use this template" > "Create a new repository" (top right).
          3.  Configuration/Settings:
          -   Set it to "Private".
          -   Under "Owner": "humanbit-dev-org".
          -   Leave "Include all branches" unchecked.
  2.  `composer install` nella root [che è il nome del progetto]
  3.  copy `.env` from [`progetti aperti`](https://drive.google.com/file/d/1lha9WB1R3hQXlfBRMkeuujK6zAkNjIeQ/view?usp=drive_link) e lo incolli sulla root (nome del progetto).
      -   Se vuoi utilizzare il db globale, va impostato come host l'IP del server.
      -   Se vuoi utilizzare il db locale, va impostato come host il nome del container (nel nostro caso è `db`).

      ```
      db:
        container_name: db
      ```

  >  Poi "cp .env.example .env" per copiare la configurazione di esempio e settare i parametri del db.

  4.  `php artisan key:generate`
  5.  Poi `php artisan migrate` per creare le tabelle nel db.
  6.  Infine `php artisan db:seed` per effettuare il seed all'interno del db, in modo da popolarlo con dati fittizzi. [*OPTIONAL*]
  > Per i punti 5 e 6 è necessario fare delle considerazioni.<br>
  > Queste operazioni vanno eseguite solo la prima volta all'installazione del progetto, e "n" volte per modifiche di Migrations, Factories, Seeders.<br>
  >> DATABASE GLOBALE (va fatto da un solo componente del team)<br>
  >> DATABASE LOCALE (va fatto per ogni componente del team)

  7.  `cd frontend/` -> far sempre (ogni volta che parte il container)
  8.  `pnpm install`
      -   If you encounter an error for lack of npm installation, resort to following command: `npm install -g pnpm`.
  9.  `pnpm dev` -> far sempre (ogni volta che parte il container)
  10. Per installare pacchetti? New plugins? New libraries?

  ### Prettier

  Siccome siamo su un'ambiente virtualizzato che memorizza i file sul OS, non vengono catturati cambiamenti all salvataggio dei file.<br>
  Quindi forziamo il container a catturare gli eventi.<br>
  Copiare i file `.prettierignore` e `.prettierrc.json` nella directory del progetto, eseguire il comando `npm install --save-dev prettier onchange @prettier/plugin-php` e all'interno del `package.json` definire il seguente script `prettier-watch": "onchange \"**/*\" --poll 1000 -- prettier --write --ignore-unknown {{changed}}`, così da poter eseguire poi `pnpm run prettier-watch` per catturare le modifiche dei file e quindi eseguire la loro formattazione.

  ### Sass

  ```
  sass --watch assets/sass:assets/css --poll
  ```

  ### Install Backpack for Laravel (database utility)

  Va fatto nella root.

  1.  Since we are inside Docker, the application's port 80, internally, is already exposed on port 80, not port 8080 (which is used to access the container externally). We must therefore temporarily modify the `.env` file as follows: `APP_URL=http://localhost:80/templates/public`
  2.  `composer require backpack/crud`
  3.  `php artisan backpack:install` following the prompt.
  4.  `chmod -R 775 storage/` and `chown -R www-data:www-data storage`
  5.  We must revert the `.env` file as follows: `APP_URL=http://localhost:8080/templates/public`
  5.  The admin panel will now be accessible here: `http://localhost:8080/templates/public/admin`

  ### Utility commands (used after modifying configuration or route files) [*TROUBLESHOOTING*]

  1.  `php artisan cache:clear`
  2.  `php artisan route:clear`
  3.  `php artisan config:clear`

  <br>
</details>

***

<details>
  <summary>
    <h2>Version Control (GITHUB)</h2>
  </summary>

  Per sviluppare i progetti, ottenendo il massimo da github e dal versionamento, è necessario lavorare su un ambiente di sviluppo condiviso, indipendente dalla macchina con cui lavoriamo. Non è possibile (e nemmeno consigliato) lavorare direttamente sui nostri server linode, e questo per due motivi principali:

  facendo così non avremmo la possibilità di lavorare contemporaneamente sullo stesso file;
  questo approccio significherebbe lavorare direttamente in produzione, o comunque bypassando github, e non è ciò che vogliamo;

  Per ottenere questo flusso, anche considerando il panorama attuale e la necessità di utilizzare tecnologie innovative, abbiamo pensato di utilizzare docker.

  ### Start a new project

  1.  Go to the repo [templates](https://github.com/humanbit-dev-org/templates).
  2.  Create a new project by clicking "Use this template" > "Create a new repository" (top right).
  3.  Configuration/Settings:
      -   Set it to "Private".
      -   Under "Owner": "humanbit-dev-org".
      -   Leave "Include all branches" unchecked.

  ### *GitHub* Basics

  [**GitHub**](https://github.com/) is one of the most popular and fully-featured [**Git**](https://git-scm.com/) clients.<br>

  > <sub>The hyperlinks in the following section contain a basic explanation upon `hover`.</sub>

  1.  **Local access**
      -   Use [`clone`][clone] in **GitHub Desktop** to make the [*repository*][repository] available locally if it's your *first time* with a new project.
          > <sub>Operating locally allows each team member to develop independently without affecting the main project until changes are reviewed and *merged*.</sub>

  2.  **Work on your local installation**
      -   Continue coding and saving locally.<br>
          After saving, you'll see both the old and new code side by side in **GitHub Desktop**, allowing you to compare the discrepancies from the *cloned* files to your changed ones.

  3.  **Sync with the latest changes**
      -   If you're collaborating with other team members and need their latest adjustments <u>before</u> [*committing*][commit], perform [`fetch`][fetch] to check for updates:
          -   If no variations are found after [`fetch`][fetch], you're up-to-date.
          -   If differences are found, you'll need to solve them so you can proceed to perform [`pull`][pull] and integrate the latest changes into your local [`branch`][branch].

  4.  **[`commit`][commit] or [`stash`][stash] your changes**:
      -   *If you have unfinished tasks* and need to switch [*branches*][branch] or [*repositories*][repository], [`stash`][stash] your modifications; <u>otherwise, your progress will be lost</u>.
      -   *Once you're ready*, create a [`commit`][commit] to save your local activity.
          > <sub>*Changes should always be [**committed**][commit] in the local environment* as doing so directly on **GitHub** website's interface <u>may lead to conflicts or unintended errors</u>.</sub><br>
      -   *After [**committing**][commit]*, always [`fetch`][fetch] and [`pull`][pull] to ensure you have the latest changes made by others and avoid conflicts.
          -   If there are no conflicts, the changes will be [*merged*][merge] automatically.
          -   If conflicts occur, you'll need to resolve them manually.

  5.  **[`push`][push] your changes to *GitHub***:
      -   After [*committing*][commit], [`push`][push] your changes to the remote [*repository*][repository] to make them available to other team members.
      -   Applying specific [*commits*][commit] from one [`branch`][branch] to another can be achieved by [*cherry-picking*][cherry-picking].
      -   Should any issues arise after changes are [*pushed*][push] and [*merged*][merge], **GitHub** allows you to rollback ([`reset`][reset]/[`revert`][revert]) and undo the changes.

  [repository]:     # "A 𝑟𝑒𝑝𝑜𝑠𝑖𝑡𝑜𝑟𝑦 stores your project's files and history, usually on platforms like 𝗚𝗶𝘁𝗛𝘂𝗯."
  [clone]:          # "𝐶𝑙𝑜𝑛𝑖𝑛𝑔 brings a full copy of a 𝑟𝑒𝑝𝑜𝑠𝑖𝑡𝑜𝑟𝑦 from 𝗚𝗶𝘁𝗛𝘂𝗯 to your local machine."
  [branch]:         # 'A 𝚋𝚛𝚊𝚗𝚌𝚑 is a separate "line" of development that you can create for working on large changes, like a new feature.'
  [stash]:          # "𝑆𝑡𝑎𝑠ℎ𝑖𝑛𝑔 allows you to keep your changes temporarily without 𝑐𝑜𝑚𝑚𝑖𝑡𝑡𝑖𝑛𝑔."
  [commit]:         # "A 𝚌𝚘𝚖𝚖𝚒𝚝 records a snapshot of your changes."
  [fetch]:          # "𝐹𝑒𝑡𝑐ℎ𝑖𝑛𝑔 checks if there are any changes in the remote 𝑟𝑒𝑝𝑜𝑠𝑖𝑡𝑜𝑟𝑦 (on 𝗚𝗶𝘁𝗛𝘂𝗯) compared to your local copy."
  [pull]:           # "𝑃𝑢𝑙𝑙𝑖𝑛𝑔 integrates updates from the remote 𝑟𝑒𝑝𝑜𝑠𝑖𝑡𝑜𝑟𝑦 into your local 𝑟𝑒𝑝𝑜𝑠𝑖𝑡𝑜𝑟𝑦."
  [push]:           # "𝑃𝑢𝑠ℎ𝑖𝑛𝑔 transfers your 𝑐𝑜𝑚𝑚𝑖𝑡𝑡𝑒𝑑 changes from your local machine to the 𝗚𝗶𝘁𝗛𝘂𝗯 𝑟𝑒𝑝𝑜𝑠𝑖𝑡𝑜𝑟𝑦."
  [merge]:          # "𝑀𝑒𝑟𝑔𝑖𝑛𝑔 is the process of integrating changes from one 𝚋𝚛𝚊𝚗𝚌𝚑 into another."
  [cherry-picking]: # "𝐶ℎ𝑒𝑟𝑟𝑦-𝑝𝑖𝑐𝑘𝑖𝑛𝑔 allows you to manually select specific 𝑐𝑜𝑚𝑚𝑖𝑡𝑠 to integrate into another 𝚋𝚛𝚊𝚗𝚌𝚑."
  [reset]:          # "Moves your project back to an earlier 𝚌𝚘𝚖𝚖𝚒𝚝, erasing later changes. It's like undoing work."
  [revert]:         # "Makes a new 𝚌𝚘𝚖𝚖𝚒𝚝 that undoes changes from a previous 𝚌𝚘𝚖𝚖𝚒𝚝, without erasing history."

</details>