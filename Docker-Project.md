# Python x MySQL Docker Project
For this project, I decided to construct a docker environment that allowed both a python and MySQL container to operate and communicate.

## Initial Configuration
1. I created a directory for my project to run in. I called mine```python_docker_project```
2. Within this directory, I created another called ```python```
3. There were four files necessary to accomplish this. In the main directory, I placed my ```docker-compose.yml```. In the ```python``` directory, I added ```main.py, Dockerfile,``` and ```requirements.txt```

## [docker-compose.yml](https://github.com/jfustolojr/SYS-265/blob/main/docker-compose.yml)
1. Within my docker-compose.yml document, I built a MySQL server with the following settings:
    ```bash
    image: mysql:8.0.28
    MYSQL_DATABASE: docker_project
    MYSQL_ROOT_PASSWORD: <hidden>
    MYSQL_DB_USER: joe
    MYSL_DB_PASSWORD: <hidden>
    ```
2. For the python environment, I pointed docker to the subdirectory with:
    ```bash
    build: ./python
    links:
      - mysql:mysql
    depends on:
      - "mysql"
    ```

## [main.py](https://github.com/jfustolojr/SYS-265/blob/main/main.py)
I won't go into the specific lines of code here. They can be found using the link above. I will, however, describe the functionality of the code below.
* ```mydb = mysql.connect```
  * This section of code allows the program to connect to the MySQL server in the docker container. This section of code also gave me the most headache :(
* ```create_table()```
  * Creates a sample table on the MySQL server with the column titles "name," "city," and "state"
* ```insert_data()```
  * First, it populates two rows into the table with random data I provided
  * Second, it reads the current table and returns the data inside.
* ```if __name__ == "__main__":```
  * The main function that runs when the docker container starts.

## [requirements.txt](https://github.com/jfustolojr/SYS-265/blob/main/requirements.txt)
This is a simple text file including the names of all the dependencies of main.py (see Dockerfile below for its use).

## [Dockerfile](https://github.com/jfustolojr/SYS-265/blob/main/Dockerfile)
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
docker-compose up --abort-on-container-exit --quiet-pull
```
In order to make changes to any of the files, the following commands must be run:
```bash
docker-compose down
docker-compose build
```
Then re-run the ```docker-compose up``` command.