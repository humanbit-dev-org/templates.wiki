# Create a *Next.js* application with an API-only *Laravel* backend using *Docker*

This guide aims to bootstrap a boilerplate for new projects in a practical fashion.

It follows a step-by-step progression from top to bottom.

See each dedicated section for reference details.

<details>
  <summary>
    <h2>Setup (VIRTUALIZATION / WSL / SHELLS / APPS)</h2>
  </summary>

  <br>

  Since **Docker** relies on the real **Linux** kernel virtualization provided by **WSL 2** to run containers on **Windows**,<br>
  all related procedures are covered before moving forward with processes involving external applications.

  ### 1.  Steps to Enable *Virtualization (VT-x/AMD-V)* in *BIOS/UEFI* [*macOS excluded*]

  Enabling **Virtualization (VT-x/AMD-V)** in the **BIOS/UEFI** interface is mandatory for **WSL 2** because it relies on virtualization technology to run the **Linux** kernel.<br>
  Without it, **WSL 2** will fail to start, restricting the system to **WSL 1** or leading to error messages.<br>
  Although **WSL 1** can function without this, enabling virtualization ensures compatibility with **WSL 2** for better performance and features.

  > <sub>**NOTE**: The **BIOS/UEFI** interface is independent of the operating system and won't be affected by formatting the computer.</sub>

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

  <br>

  ### 2.  Activate [*Windows Subsystem for Linux* (*WSL*)](https://learn.microsoft.com/en-us/windows/wsl/) [*Windows only*]

  **WSL** enables the feature that allows [**Linux**](https://www.linux.org/) to run on [**Windows**](https://www.microsoft.com/).<br>
  You'll need a [**Linux** distribution](https://distrowatch.com/) to access the command line, where the [kernel](https://en.wikipedia.org/wiki/Kernel_(operating_system)) (the operating system's core) operates.<br>

  1.  Open **Windows Terminal** (**PowerShell** or **Command Prompt**) <u>as administrator</u> (and leave it open for subsequent steps).
      (<u>**TODO**: TEST STEPS IN POWERSHELL<u>)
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

          > <sub>This ensures that *Docker Desktop* does not override the default distro with its own.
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

  <br>

  ### 3.  Suggested Shell Adjustments for Simplified Navigation [<em>OPTIONAL</em>]

  Many commands require `sudo` access to install packages.<br>
  Completing the procedure below allows these commands to run without needing a password.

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

      If you're looking for a stable, standard shell for scripting and don't need advanced features, Bash is great.<br>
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

  <br>

  ### 4.  Download and install [**Visual Studio Code**](https://code.visualstudio.com/Download)

  **Extensions**:

  -   [Remote Explorer](https://marketplace.visualstudio.com/items?itemName=ms-vscode.remote-explorer)
  -   [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
      > <sub>Although Docker's official [extension](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker) remains a solid option, the combination above offers greater flexibility in the long run.</sub>

  <br>

  ### 5.  Download and install [**Docker Desktop**](https://www.docker.com/products/docker-desktop/)

  <br>

  ### 6.  Download and install <span title="Convenient for everyday GitHub tasks.">[**GitHub Desktop**](https://desktop.github.com/download/)</span> ([GUI](https://docs.github.com/en/desktop)) and <span title="Useful for advanced GitHub procedures.">[GitHub CLI](https://cli.github.com/)</span> ([CLI](https://cli.github.com/manual/gh))

  <br>

  ### 7.  Download and install [**PuTTY**](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) [*Windows only*]

  <br>

  ### 8.  Download and install [**WinSCP**](https://winscp.net/eng/index.php) [*Windows only*]

  <br>

  ### 9.  Download and install [**Cyberduck**](https://cyberduck.io/download/) [*macOS only*]

  <br>
</details>

***

<details>
  <summary>
    <h2>Environment (DOCKER / DB INFRA)</h2>
  </summary>

  <br>

  ### Docker

  **Docker** is a platform for building, shipping, and running applications in *containers*.

  **Docker** containers create *isolated environments*, allowing applications to run with all dependencies and configurations encapsulated.

  The **Docker** setup and environment configuration aims to keep both parts of the application functioning smoothly together,
  with **Docker** containers separating **Laravel** and **Next.js** environments for flexibility and ease of deployment.

  -   **Key Concepts**:

      +   *Containers*: Lightweight, isolated environments that include everything needed to run an app.
      +   *Images*: Read-only templates used to create containers. They can be shared via **Docker Hub**.
      +   *Volumes*: Store persistent data that remains even after a container is deleted.

  -   **Limits**:

      +   No fixed container limit, but resource use depends on your system (CPU, RAM).
      +   Docker's free tier limits anonymous image pulls to 100 every 6 hours.

  <details>
    <summary>
      <b>Docker Hub</b> is a public repository for storing and sharing Docker images.<br>
&nbsp;&nbsp;&nbsp;&nbsp;Free accounts have limitations (e.g., 1 private repo, 100 GB storage, pull rate limits).
    </summary>
    <br>

&nbsp;&nbsp;&nbsp;&nbsp;This process doesn't involve a [*GUI*][GUI] on the **Docker Hub** interface; it's all done via the terminal.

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

&nbsp;&nbsp;&nbsp;&nbsp;Your image will now be available on **Docker Hub** under your account.

  <br>
  </details>

  <br>

  ### Configure Docker to run essential services

  1.  Enabling **WSL 2** is a prerequisite to use **Docker**'s **Linux** kernel environment for containerization on **Windows** (covered in the [Setup](#setup-virtualization--wsl--shells--apps) section).
      [#](https://docker-docs.uclv.cu/docker-for-windows/wsl/) · [#](https://hots.dev/setup-wsl-and-docker-on-windows/)

  2.  Create a directory to store configuration files and data for the virtualized containers, ensuring both `docker-compose.yml` and `Dockerfile` are placed in it, as these will be used to set up the containers.

      <details>
        <summary>
          <code><b>docker-compose.yml</b></code>
        </summary>
        <br>

        Next, define the services you intend to use within the [`docker-compose.yml`](https://drive.google.com/file/d/1buYeS4CSI2Bzsi5m5nuRwUTHhgrBR_yD/view?usp=drive_link) file.

        > <sub>Each `container_name` <u>must</u> be unique.</sub>

        ```yaml
        version: '3.9'  # Optional, used for backward compatibility
        ```

        ```yaml
        services:
          php-apache:  # PHP and Apache web server
            container_name: php-apache  # Name of the container
            build: .  # Build using the Dockerfile in the current directory
            volumes:
              - ./src:/var/www/html  # Map local `src` to `/var/www/html` in the container
            ports:
              - 8080:80  # Expose container port 80 on host port 8080
          db:  # MySQL database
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
          phpmyadmin_global:  # phpMyAdmin for remote database access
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
          phpmyadmin_local:  # phpMyAdmin for local database access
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

        > `docker-compose.yml` -> defines services, networks, and volumes for a multi-container docker application, allowing you to manage multiple containers as a single application.<br>
        > <sub>**NOTE**: In [**YAML**](https://yaml.org/) files (like `docker-compose.yml`), a hyphen indicates an item in a list.</sub>

      <br>
      </details>

      > <sub>When you run `docker-compose.yml`, each *service* (such as `php-apache`, `db`, `phpmyadmin`) is started as an individual *container*,<br>
      and they are grouped together under a label based on the folder name where `docker-compose.yml` is located.</sub>

      <details>
        <summary>
          <code><b>Dockerfile</b></code>
        </summary>
        <br>

        As previously mentioned, use the [`Dockerfile`](https://drive.google.com/file/d/1J8UCHyKfUe_MORMjPuTXsysDpBpYgEe4/view?usp=drive_link) for the `php-apache` service to add dependencies and properly configure the container.

        ```dockerfile
        # Base image for the PHP and Apache environment
        FROM php:8.3-apache
        # FROM php:apache  # Pull the latest Apache version

        # Set the working directory for Apache
        WORKDIR /var/www/html

        # Update package lists and install required libraries for system utilities
        RUN apt update -y && \
            apt install -y libicu-dev unzip zip curl ca-certificates build-essential software-properties-common gnupg && \
            apt clean && \
            update-ca-certificates

        # Install Node.js, npm, and pnpm from NodeSource for the latest versions
        RUN curl -fsSL https://deb.nodesource.com/setup_18.x | bash - && \
            apt update -y && \
            apt install -y nodejs && \
            npm install -g pnpm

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

        # Reset the working directory back to the default
        WORKDIR /var/www/html
        ```

        > `Dockerfile` -> defines the instructions for building a **Docker** image, specifying the base image, environment setup and dependencies installation (which is our use case) and runtime configuration.

      <br>
      </details>

  5.  Once the files for building the images and containers are defined, run the command `docker compose up -d`, where `-d` stands for "detached", meaning that it runs in the background (will not show any output from them in the console and run them in the background).
      [#](https://stackoverflow.com/a/39988980/24345277)<br>
      <u>This command should be executed in the terminal from the directory where the previous files were placed.</u>
      -   First time run: Use the `docker compose up -d` command.
      -   Subsequent runs: You can start the container directly from the **Docker Desktop** interface.
      > <sub>Run `docker compose down --remove-orphans && docker compose build --no-cache && docker compose create` after updating the `Dockerfile` or to rebuild the image and apply configuration changes (<u>volumes are preserved</u>).</sub>

  <br>

  ### Database

  <details>
    <summary>
      <b>Global (<u>shared</u>)</b>
    </summary>
  <br>

  **THE FOLLOWING OPERATIONS ARE RUN *ONLY ONCE* <u>PER SERVER</u>.**

  1.  Enable database connection from any IP. [#](https://www.digitalocean.com/community/tutorials/how-to-allow-remote-access-to-mysql)
      -   Open the `mysqld.cnf` file either "physically" via [*GUI*][GUI] on the database server (that is <u>NOT</u> in the container) or<br>
          by running `sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf` from the terminal (can be executed anywhere).<br>
          Then, set `bind-address` to whichever *one out of the three* following options:

          <details>
            <summary>
              <code>mysqld.cnf</code>
            </summary>
          <br>

          ```
          bind-address            = *
          ```

          ```
          bind-address            = ::
          ```

          ```
          bind-address            = 0.0.0.0
          ```

          <br>
          </details>

  2.  Create a **MySQL** user `'webuser'@'%'` (indicating a `webuser` account accessible from any host). [#](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql)

      <details>
        <summary>
          i.  Choose a login option.
        </summary>

      -   Log into **MySQL** as root using the OS password.

          ```
          sudo mysql
          ```

      -   Log into **MySQL** as root using the **MySQL** password.

          ```
          mysql -u root -p
          ```

      <br>
      </details>

      2.  Create a user with a password.

          ```
          CREATE USER 'webuser'@'%' IDENTIFIED BY '<password>';
          ```

          > <sub>Replace `<password>` with the desired password.</sub>

  **THE FOLLOWING OPERATIONS ARE RUN *ONLY ONCE* <u>PER PROJECT</u>.**

  3.  Create the database with **UTF-8** encoding. [#](https://dba.stackexchange.com/questions/76788/create-a-mysql-database-with-charset-utf-8/76789#76789)

      ```
      CREATE DATABASE <database-name> CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
      ```

      > <sub>Replace `<database-name>` with the actual database name (use lowercase with no spaces nor hyphens for best practice).</sub>

  4.  Grant the user privileges to operate on the database.

      ```
      GRANT ALL PRIVILEGES ON <database-name>.* TO 'webuser'@'%';
      ```

      > <sub>Replace `<database-name>` with the name you set on the previous step.</sub>

  5.  Refresh privileges. [#](https://www.atlassian.com/data/admin/how-to-grant-all-privileges-on-a-database-in-mysql)

      ```
      FLUSH PRIVILEGES;
      ```

  6.  Exit **MySQL**.


      ```
      EXIT;
      ```

      > <sub>This closes the connection and completes the process.</sub>

  <br>
  </details>

  <details>
    <summary>
      <b>Local (<u>individual</u>) [<i>OPTIONAL</i>]</b>
    </summary>
  <br>

  **THE FOLLOWING OPERATIONS ARE RUN *ONLY ONCE* <u>PER PROJECT</u>.**

  1.  At this point, switch to **VS Code**.
      1.  Open the [**Remote Explorer**](https://marketplace.visualstudio.com/items?itemName=ms-vscode.remote-explorer) extension on the left, and ensure "Dev Containers" is selected in the dropdown at the top.<br>
      2.  In the "DEV CONTAINERS" section just below (visible due to the [**Dev Containers**](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension installed [earlier](#4--download-and-install-visual-studio-code)), expand it to see a list of all containers.<br>
      3.  Select the `db` container — this is <u>NOT</u> the one used for working on the code.
          -   To operate inside a container *from the CLI*, use the command `docker exec -it {container_id} bash`<br>
              from the directory containing the **Docker** setup files. [*OPTIONAL*]
              > <sub>Replace `{container_id}` with the ID of the container you want to access.</sub>

  2.  Create a **MySQL** user `'webuser'@'localhost'` (indicating a `webuser` account accessible only from `localhost`).

      <details>
        <summary>
          i.  Choose a login option.
        </summary>

      -   Log into **MySQL** as root using the OS password. (<u>**TODO**: TESTING</u>)

          ```
          sudo mysql
          ```

      -   Log into **MySQL** as root using the **MySQL** password.

          ```
          mysql -u root -p
          ```

      <br>
      </details>

      2.  Create a user with a password.

          ```
          CREATE USER 'webuser'@'localhost' IDENTIFIED BY '<password>';
          ```

          > <sub>Replace `<password>` with the desired password.</sub>

  3.  Create the database with **UTF-8** encoding.

      ```
      CREATE DATABASE <database-name> CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
      ```

      > <sub>Replace `<database-name>` with the actual database name (use lowercase with no spaces nor hyphens for best practice).</sub>

  4.  Grant the user privileges to operate on the database.

      ```
      GRANT ALL PRIVILEGES ON <database-name>.* TO 'webuser'@'localhost';
      ```

      > <sub>Replace `<database-name>` with the name you set on the previous step.</sub>

  5.  Refresh privileges.

      ```
      FLUSH PRIVILEGES;
      ```

  6.  Exit **MySQL**.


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

  <br>

  **Laravel** handles the backend (API, database interactions, and server-side functionality),
  while **Next.js** is taking care of the frontend.<br>
  This combination allows **Laravel** to serve as the *API-only* backend while
  **Next.js** builds the user interface with [**React**](https://react.dev/).

  1.  If you haven't already, switch to **VS Code**.
      1.  Open the [**Remote Explorer**](https://marketplace.visualstudio.com/items?itemName=ms-vscode.remote-explorer) extension on the left, and ensure "Dev Containers" is selected in the dropdown at the top.<br>
      2.  In the "DEV CONTAINERS" section just below (visible due to the [**Dev Containers**](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension installed [earlier](#4--download-and-install-visual-studio-code)), expand it to see a list of all containers.<br>
      3.  Select the `php-apache` container — <u>this is the one used for working on the code</u>.
          -   To operate inside a container *from the CLI*, use the command `docker exec -it {container_id} bash`<br>
              from the directory containing the **Docker** setup files. [*OPTIONAL*]
              > <sub>Replace `{container_id}` with the ID of the container you want to access.</sub>

          <details>
            <summary>
              <sub><b>NOTE</b>: When starting the <code>php-apache</code> container, it defaults to the
              <code>var/www/html</code> directory because this is set in <code>docker-compose.yml</code>.</sub>
            </summary>
          <br>

          **ʀᴇꜰᴇʀᴇɴᴄᴇ**:

          ```yaml
          volumes:
            - ./src:/var/www/html
          ```
          </details>

  <br>

  ### Install dependencies and configure environment variables

  > <sub>The following steps should be done in the <u>`backend`</u> directory.</sub>

  1.  You can initialize a **Laravel** project with either:
      -   The command `composer create-project laravel/laravel <project_name>`, if you want to start from scratch rather than a from the **GitHub** [`clone`][clone].
      -   <u>Or</u> by [*cloning*][clone] the [*repository*][repository] from the [*CLI*][CLI] with `git clone <repo-name>` <u>or</u> (*and the following will be the preferred method for this project*):

          1.  Go to the [*repo*][repository] [templates](https://github.com/humanbit-dev-org/templates).
          2.  Create a new project by clicking "Use this template" > "Create a new [*repository*][repository]" (top right).
          3.  Configuration/Settings:
              -   Set it to "Private".
              -   Under "Owner": "humanbit-dev-org".
              -   Leave "Include all [*branches*][branch]" unchecked.

  2.  Run `composer install`:

      ```zsh
      composer install
      ```

  3.  Download the `.env` file from [`progetti aperti`](https://drive.google.com/file/d/1lha9WB1R3hQXlfBRMkeuujK6zAkNjIeQ/view?usp=drive_link) and paste it into the root directory.<br>
      `APP_URL` and `DB_DATABASE` <u>must</u> be changed according to the project's configuration.
      > <sub>**NOTE**: Make sure to re-add the initial dot, as **Google Drive** removes it.</sub>
      -   If you want to use the global database (<u>shared</u>), set the host to the *server's IP*.
      -   If you want to use the local database (<u>individual</u>), set the host to the *container name* (in this case, `db`).

          <details>
            <summary>
              <b>ʀᴇꜰᴇʀᴇɴᴄᴇ</b>
            </summary>
          <br>

          `docker-compose.yml`

          ```yaml
          db:
            container_name: db
          ```

          <br>
          </details>

          > <sub>**NOTE**: If starting from scratch, run <code>cp .env.example .env</code> to
            copy the example configuration file and set the database parameters accordingly.</sub>

  4.  Run this command to create a unique application key for security:

      ```zsh
      php artisan key:generate
      ```

  5.  Next, run this command to create the tables in the database:

      ```zsh
      php artisan migrate:safe
      ```

      > <sub>For table drop and recreation, run `php artisan migrate:fresh`.</sub>

      > <sub>For table drop, recreation and seeding (using <u>APP_ENV=production</u>), run `php artisan migrate:fresh:safe --seed --p="<APP_NAME>"`.</sub>

  6.  Finally, run this command to seed the database with sample data: [*OPTIONAL*]

      ```zsh
      php artisan db:seed
      ```

      <br>

      > <b>Note regarding steps <u>5</u> and <u>6</u> above</b>:
      >
      > These operations should be performed *only once* during <u>initial project setup</u>,<br>
      > and then *as needed* for <u>updates</u> to **Migrations**, **Factories**, or **Seeders**.
      >
      > > <sub>**Global database (<u>shared</u>)**: This should be done by *only one* team member.</sub>
      >
      > > <sub>**Local database (<u>individual</u>)**: This should be done by *each individual* team member.</sub>

  <br>

  ### Install *Backpack for Laravel* (database utility)

  [**Backpack for Laravel**](https://backpackforlaravel.com/) is a tool to quickly set up and manage admin panels ([**CRUD**][CRUD] interfaces) for database records in **Laravel** apps.

  > <sub>The following steps should be done in the <u>`backend`</u> directory.</sub>

  1.  Inside Docker, the application runs on internal port **80**, while the external port for accessing it is **8080**.<br>
      Temporarily update the `.env` file to match this setup:

      ```env
      APP_URL=http://localhost:80/templates/backend/public
      ```

      <details>
        <summary>
          <b>ʀᴇꜰᴇʀᴇɴᴄᴇ</b>
        </summary>
      <br>

      Placeholder.

      <br>
      </details>

  2.  Install **Backpack for Laravel** via **Composer**.

      ```zsh
      composer require backpack/crud
      ```

  3.  Run the **Backpack** installation command and follow the prompts.

      ```zsh
      php artisan backpack:install
      ```

  4.  Set the correct permissions for the storage directory.

      ```zsh
      chmod -R 775 ../*
      chown -R www-data:www-data ../*
      ```

  5.  Revert the `.env` file to use port **8080** like so:

      ```env
      APP_URL=http://localhost:8080/templates/backend/public
      ```

  6.  The admin panel will now be accessible at:

      ```plaintext
      http://localhost:8080/templates/backend/public/admin
      ```

  <br>

  ### Initialize the *Next.js* frontend (run each time the container starts)

  > <sub>The following steps should be done in the <u>`frontend`</u> directory.</sub>

  Follow these steps to set up and start the **Next.js** frontend within the container.<br>
  Make sure to execute these commands each time the container restarts:

  1.  Navigate to the `frontend` directory:

      Change into the `frontend` directory, where all the **Next.js** frontend code is located.

      ```zsh
      cd frontend/
      ```

      > **Next.js** telemetry management [link](https://nextjs.org/telemetry).

  2.  Install dependencies with `pnpm`: [*INITIAL INSTALL & DEPENDENCY UPDATES*]

      Run `pnpm install` to ensure all project dependencies are installed.

      ```zsh
      pnpm install
      ```

      -   If you encounter an error due to missing `pnpm`, install it globally with:

          ```zsh
          npm install -g pnpm
          ```

  3.  Start the development server:

      Run the **Next.js** development server, allowing you to view your application locally.

      ```zsh
      pnpm dev
      ```

  4.  Compile **Sass** files [DEPRECATED]:

      <details>
        <summary>
          Sass and Prettier Watch
        </summary>
      <br>

      Since this virtualized environment stores files on the host OS, file changes aren't detected on save.<br>
      To force the container to capture these events:

      1.  Copy the `.prettierignore` and `.prettierrc.json` files into the project directory.

      2.  Install the necessary packages:

          ```bash
          pnpm install --save-dev prettier onchange @prettier/plugin-php concurrently
          ```

      3.  In `package.json`, define the following script to watch both **Prettier** and **Sass** changes in parallel:

          ```json
          "watch-all": "concurrently \"onchange \\\"../**/*\\\" --poll 1000 -- prettier --write --ignore-unknown {{changed}}\" \"sass --watch src/static/scss/:src/static/css/ --poll\""
          ```

      4.  Run the combined watch script with:

          ```zsh
          pnpm run watch-all
          ```

      This setup will simultaneously watch for changes in both **Sass** and **Prettier**, automatically compiling and formatting as needed.

      <br>
      </details>

      Start Sass in watch mode to automatically compile Sass files to CSS whenever changes are made.<br>
      This command will keep the Sass compiler running and watching for changes in the `assets/sass` directory, outputting the CSS to `assets/css`.

      ```zsh
      sass --watch src/static/scss/:src/static/css/ --poll
      ```

  5.  Adding packages, plugins, or libraries: [*OPTIONAL*]

      To install new packages, plugins, or libraries, use `pnpm` with the appropriate package name. For example:

      ```zsh
      pnpm add <package-name>
      ```

  This will add the package to the project and make it available for use within your **Next.js** application.

  <br>

  ### Utility commands (used after modifying configuration or route files) [*TROUBLESHOOTING*]

  <details>
    <summary>
      <b>ʀᴇꜰᴇʀᴇɴᴄᴇ</b>
    </summary>
  <br>

  -   Clear problematic cache files:

  ```zsh
  pnpm store prune \
    && rm -rf .next .turbo .tsbuildinfo node_modules \
    && pnpm install \
    && pnpm build
  ```

  > <sub>Removes old caches and build artifacts.</sub><br>
  > <sub>Reinstalls dependencies and rebuilds the project fresh.</sub>

  -   Update dependencies after initial app build (once per project):

  ```zsh
  npm install -g pnpm \
    && pnpm exec next telemetry disable \
    && pnpm up \
    && pnpm build
  ```

  > <sub>Ensures all packages are updated to the latest minor/patch version.</sub>

  -   Bumps all packages (including breaking major versions) to the latest:

  ```zsh
  npm install -g pnpm@latest \
    && jq -r '.dependencies, .devDependencies | select(.) | to_entries[] | select(.value | test("^[^0-9]")) | .key' package.json | xargs pnpm up --latest \
    && pnpm build
  ```

  -   Restart **VS Code**'s **TypeScript** server:

  Press `Cmd + Shift + P` → **Restart TS Server**.
  
  > <sub>Refreshes TypeScript after major dependency changes.</sub>

  -   Reset the registry (safest default):

  ```zsh
  pnpm config get registry
  pnpm set registry https://registry.npmjs.org/
  ```

  -   Log the **Next.js** build:

  ```zsh
  pnpm build > build.log 2>&1
  ```

  > <sub>Captures all build logs (including errors and warnings) in `build.log` for debugging.</sub>

  GitHub

  ```zsh
  git rm -r --cached .
  git add .
  ```

  > <sub>Untrack and re-track all files in a Git repository.</sub>

  ```zsh
  rm -f .git/index.lock
  ```

  Prettier

  ```zsh
  pnpm prettier --check ../**/* --ignore-path .prettierignore
  ```

  Git

  That disables the "dubious ownership" check globally.

  ```zsh
  git config --global --add safe.directory '*'
  ```

  Docker

  Force a rebuild

  ```zsh
  docker compose build --no-cache
  ```

  Backpack?

  ```zsh
  php artisan cache:clear
  ```

  ```zsh
  php artisan config:clear
  ```

  ```zsh
  php artisan route:clear
  ```

  ```zsh
  php artisan optimize:clear
  ```

  </details>

  <br>
</details>

***

<details>
  <summary>
    <h2>Version Control (GITHUB)</h2>
  </summary>

  <br>

  ### Start a new project

  1.  Go to the [*repo*][repository] [templates](https://github.com/humanbit-dev-org/templates).
  2.  Create a new project by clicking "Use this template" > "Create a new [*repository*][repository]" (top right).
  3.  Configuration/Settings:
      -   Set it to "Private".
      -   Under "Owner": "humanbit-dev-org".
      -   Leave "Include all [*branches*][branch]" unchecked.

  <br>

  ### *GitHub* Basics

  [**GitHub**](https://github.com/) is arguably the most popular and fully-featured [**Git**](https://git-scm.com/) clients.<br>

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



  [GUI]:            # "Graphical User Interface"
  [CLI]:            # "Command-Line Interface"
  [CRUD]:           # "Create, Read, Update, Delete"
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