# Python x MySQL Docker Project
For this project, I decided to construct a docker environment that allowed both a python and MySQL container to operate and communicate.

## Initial Configuration
1. I created a directory for my project to run in. I called mine```python_docker_project```
2. Within this directory, I created another called ```python```
3. There were four files necessary to accomplish this. In the main directory, I placed my ```docker-compose.yml, Dockerfile``` and ```initialize.sql``` files. In the ```python``` directory, I added ```main.py, Dockerfile,``` and ```requirements.txt```

## [docker-compose.yml](https://github.com/jfustolojr/SYS-265/blob/main/docker01/docker-compose.yml)
1. Within my docker-compose.yml document, I configured some Docker settings and pointed it to the local directory for the full build:
    ```bash
    image: mysql:latest
    build: .
    ports:
      - "3306:3306"
    ```
2. For the python environment, I pointed docker to the subdirectory with:
    ```bash
    build: ./python
    links:
      - mysql:mysql
    depends on:
      - "mysql"
    ```
3. I also added some networking to both, which can be found in the main file linked above.
## [Dockerfile](https://github.com/jfustolojr/SYS-265/blob/main/docker01/Dockerfile)
The main configuration of the MySQL server is included here.
* ```FROM mysql```
  * Calls the MySQL image from ```docker-compose.yml```
* ```ENV```
  * Environment variables. The four I needed were:
    ```bash
    MYSQL_DATABASE docker_project #Database name
    MYSQL_ROOT_PASSWORD <hidden> #Root password for mysql server
    MYSQL_USER joe #User to later login to mysql server
    MYSQL_PASSWORD <hidden> #Password for the user "joe"
    ```
* ```VOLUME ["/etc/mysql", "/var/lib/mysql"]```
  * Where the MySQL databases/data will be stored
* ```WORKDIR /data```
  * Directory where the running (volatile) MySQL instance will run
* ```COPY ./initialize.sql /docker-entrypoint-initdb.d/```
  * This was the **most** confusing part of the project. I need a way to grant "joe" privileges to log into the server remotely, so we copy the SQL script (below) into an initializing directory, which automatically runs SQL scripts by default.
* ```EXPOSE 3306```
  * Publishes the MySQL port 3306 to remote connections.
## [initialize.sql](https://github.com/jfustolojr/SYS-265/blob/main/docker01/initialize.sql)
This simple one-line script gave me a lot of trouble, but it allows my named user to connect to the MySQL server and, more importantly, allows my python script to run.
```MySQL
GRANT ALL PRIVILEGES ON docker_project.* TO 'joe'@'%';
```
## [python\main.py](https://github.com/jfustolojr/SYS-265/blob/main/docker01/python/main.py)
I won't go into the specific lines of code here. They can be found using the link above. I will, however, describe the functionality of the code below.
* ```python
  While true:
    try:
      mydb = mysql.connect()
      break
    except mysql.Error:
      #some end-condition code so I don't infinitely loop
      time.sleep(5)
      continue
    break
  ```
  * This was the second trickiest part of the project. MySQL takes time to initialize while the python container starts up almost immediately. I needed to make a ```While true:``` loop so that I could give MySQL time to finish. I also gave it a max retry of 10 (~50 seconds) so the program wouldn't keep running if the initialization failed.
* ```create_table()```
  * Creates a sample table on the MySQL server with the column titles "name," "city," and "state"
* ```insert_data()```
  * First, it populates two rows into the table with random data I provided
  * Second, it reads the current table and returns the data inside.
* ```if __name__ == "__main__":```
  * The main function that runs when the docker container starts.
## [python\requirements.txt](https://github.com/jfustolojr/SYS-265/blob/main/docker01/python/requirements.txt)
This is a simple text file including the names of all the dependencies of main.py (see Dockerfile below for its use).
## [python\Dockerfile](https://github.com/jfustolojr/SYS-265/blob/main/docker01/python/Dockerfile)
This Dockerfile is called on by docker-config.yml and outlines how the python environment will run. The commands are:
* ```FROM python:3.7.13-slim```
  * Specifies which version/docker image of python I will be using
* ```WORKDIR /app```
  * Creates a temporary working directory to install dependencies into
* ```COPY requirements.txt ./```
  * Moves the file of required dependencies into the current working directory
* ```RUN pip install --no-cache-dir -r requirements.txt```
  * Installs all the necessary dependencies listed in requirements.txt
* ```COPY . .```
  * Moves all other files in the python directory to the working directory (/app)
* ```CMD [ "python", "./main.py" ]```
  * Executes the main.py python file.

### Execution / Making Changes
To prevent a lot of docker's verbosity, I execute the container with:
```bash
docker-compose up --quiet-pull
```
In order to make changes to any of the files, the following commands must be run:
```bash
docker-compose down
docker-compose build
```
Then re-run the ```docker-compose up``` command.