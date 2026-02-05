# Start a new Laravel Project with Sail on WSL
This guide will help you set up a new Laravel project using Laravel Sail on Windows Subsystem for Linux (WSL). It covers the installation of Docker, PHP, Composer, and Laravel, as well as configuring Xdebug for debugging.

## Install WSL
Install WSL by following the official Microsoft documentation: https://docs.microsoft.com/en-us/windows/wsl/install

## Install Docker on WSL
### Update package lists
```sh
sudo apt update
sudo apt upgrade
```
### Install required packages
```sh
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```
### Add Docker’s official GPG key
```sh
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```
### Add Docker repository to APT sources
```sh
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
### Update package lists again
```sh
sudo apt update
```
### Install Docker
```sh
sudo apt install docker-ce
```
### Start and enable Docker service
```sh
sudo systemctl start docker
sudo systemctl enable docker
```
### Add your user to the docker group
```sh
sudo usermod -aG docker $USER
```


## Create custom alias for Laravel
### create or edit the file ~/.bash_aliases
```sh 
nano ~/.bash_aliases
```
### add the following line
```sh
alias sail='[ -f sail ] && sh sail || sh vendor/bin/sail'
```
### Reload bash configuration
```sh
source ~/.bashrc
```
## Install PHP and required extensions
```sh 
sudo apt install php php-cli php-mbstring php-xml php-bcmath php-curl php-mysql php-sqlite3 php-zip php-intl php-xdebug unzip git
```


## Install Composer
```sh
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
```

### Install Laravel Installer globally
```sh
/bin/bash -c "$(curl -fsSL https://php.new/install/linux/8.4)"
```
```sh
composer global require laravel/installer
```
Restart your terminal!

## Create a new project directory
```sh
mkdir ~/laravel-projects
cd ~/laravel-projects
```

### Create a new Laravel project
```sh
laravel new example-app
```
### Change to the project directory
```sh
cd example-app
```
### Install Laravel Sail if not already installed
```sh
composer require laravel/sail --dev
```
### Publish Sail's Docker files
```sh
php artisan sail:install
```
### Start Laravel Sail
```
sail up -d
```
### Migrate the database
```sh
sail artisan migrate
```
### NPM Run Dev
```sh
sail npm run dev
```
### Set file permissions in local environment if needed
```sh
sudo chown -R $USER:www-data .
sudo chmod -R 775 storage
sudo chmod -R 775 bootstrap/cache
```

### Access the application in your web browser
Open your web browser and navigate to `http://localhost` or 'example-app.test' to see your new Laravel application running


## Activate Xdebug
### change the file docker-compose.yml
```yml
    environment:
        WWWUSER: '${WWWUSER}'
        LARAVEL_SAIL: 1
        XDEBUG_MODE: '${SAIL_XDEBUG_MODE:-off}'
        XDEBUG_CONFIG: '${SAIL_XDEBUG_CONFIG:-client_host=host.docker.internal}'
```
### add to your .env file
```env
SAIL_XDEBUG_MODE=develop,debug,coverage
```

### rebuild the Sail containers
```sh
sail build --no-cache
```
## Additional setup for VSCode
### Create a launch.json file
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Listen for Xdebug",
            "type": "php",
            "request": "launch",
            "port": 9003,

            "pathMappings": {
                "/var/www/html": "${workspaceFolder}"
            },
            "exclude": [
                "**/vendor/**/*.php",
                "**/node_modules/**/*.php"
            ]

        }
    ]
}
```
#### Set a breakpoint in your code and start debugging
#### Start listening for XDebug in VSCode


