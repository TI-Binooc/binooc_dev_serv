# BInooc Development Services

BInooc Development Services is a development environment that enables BInooc applications to be run, providing Laravel support with Nginx, PHP and MySQL.

# Requirements

- Git
- Composer
- Docker CLI

# Download project files

1. Create a directory named `./binooc` on local machine
2. In `./binooc` directory, clone the BInooc Dev Serv repository: `$ git clone git@github.com:TI-BInooc/binooc_dev_serv.git`
3. Change the name of the `./binooc_dev_serv` directory to `./services`
4. In `./binooc`, clone the BInooc webapp project repository: `$ git clone git@github.com:TI-BInooc/binooc_app.git`
5. Change the name of the `./binooc_app` directory to `./webapp`

# Change the Development Services environment variables

1. On `./services` directory, do a copy from `.env.services.example` file and name it to `.env`
2. Open the `./services/.env` file and make necessary changes

# Creating the services

1. Open the terminal shell, go to BInooc services directory and type these command: `$ docker-compose up -d --build`

# Change the webapp environment variables

1. Open the terminal shell, go to BInooc services directory and access the PHP service bash: `$ docker-compose exec php_service bash`
2. In PHP service bash, runs these command to create the webapp `.env` file: `$ php -r "file_exists('.env') || copy('.env.development', '.env');"`
3. Exit the PHP service bash: `$ exit`
4. Open the `./webapp/.env` file and make necessary changes, in particular to define the database credentials.
   - Note: The `DB_HOST`variable must be set to: `mysql_service`

# Installing Laravel dependencies and run the project

1. Open the terminal shell, go to BInooc services directory and access the PHP service bash: `$ docker-compose exec php_service bash`
2. In PHP service bash, runs these command: `$ chmod +x install.sh && ./install.sh`
3. Exit the PHP service bash: `$ exit`
4. In your preferred browser, open the project URL: http://localhost:8080 (Note: the URL port can be differente than 8080 if you have set another on `NGINX_PORT` variable in `./services/.env` file)

# License

The BInooc is a private software. Copyright &copy; 2021 BInooc. All rights reserved.
