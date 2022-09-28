## Initial configuration
Edit /etc/netplan/00-installer-config.yml. Under the interface you are configuring:
* Change:
  * ```dhcp4: true``` to ```dhcp4: false```
* Add:
  * ```bash
    addresses: 
      - 10.0.5.12
    ```
  * ```bash
    routes:
      - to: default
        via: 10.0.5.2
    ```
  * ```bash
    nameservers:
      addresses:
        - 10.0.5.10
    ```

Also, edit /etc/cloud/cloud.cfg and /etc/hostname:
* In cloud.cfg, change:
  * ```disable_root: false``` to ```disable_root: true```
* In hostname, change:
  * ```ubuntu``` to the FQDN ```docker01-joseph.joseph.local```

Finally, create a new user and add them to the sudo group:
  * ```bash
    useradd -m -s /bin/bash joseph.fustolo
    passwd joseph.fustolo
    usermod -aG sudo joseph.fustolo
    ```
## Installing Docker
Before installing, ensure the list of apt packages are up-to-date with ```sudo apt update```
1. Install prerequisites
    * ```sudo apt install apt-transport-https ca-certificates curl software-properties-common```
2. Add the official Docker GPG key:
    * ```curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -```
3. Add Docker to the repository sources:
    * ```sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"```
4. Install Docker and ensure it is running:
    * ```sudo apt install docker-ce```
    * ```sudo systemctl status docker```
### Initializing Docker
Docker is technically ready to use at this point. However, it can only be run as sudo. We will add our user to the docker group to be able to run commands without sudo permissions.
```bash
sudo usermod -aG docker <username>
```
Test that docker is running using the sample container:
```bash
docker run hello-world
```
### Installing Docker Compose
Docker Compose is an extension of Docker that allows for multi-container environments. Docker Compose controls the synchronized start and stop of these containers and allows them to communicate. It can be installed with the following.
1. Download and save the executable:
    * ```sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose```
2. Change its permissions and verify the installation worked:
    * ```sudo chmod +x /usr/local/bin/docker-compose```
    * ```docker-compose --version```

## WordPress and Docker
Creating a WordPress project with Docker:
1. Create an empty project directory and move into it.
2. Copy the following text into docker-compose.yml, changing entries as needed:
```bash
services:
  db:
    # We use a mariadb image which supports both amd64 & arm64 architecture
    image: mariadb:10.6.4-focal
    # If you really want to use MySQL, uncomment the following line
    #image: mysql:8.0.27
    command: '--default-authentication-plugin=mysql_native_password'
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      - MYSQL_ROOT_PASSWORD=somewordpress
      - MYSQL_DATABASE=wordpress
      - MYSQL_USER=wordpress
      - MYSQL_PASSWORD=wordpress
    expose:
      - 3306
      - 33060
  wordpress:
    image: wordpress:latest
    volumes:
      - wp_data:/var/www/html
    ports:
      - 80:80
    restart: always
    environment:
      - WORDPRESS_DB_HOST=db
      - WORDPRESS_DB_USER=wordpress
      - WORDPRESS_DB_PASSWORD=wordpress
      - WORDPRESS_DB_NAME=wordpress
volumes:
  db_data:
  wp_data:
```
3. Run ```docker compose up -d``` from the directory.
4. Access the WordPress site from a web browser.