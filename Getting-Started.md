# Getting Started

## Requirements

- [Git](https://git-scm.com/)
- [Composer](https://getcomposer.org)
- [WP-CLI](http://wp-cli.org)

### PATH environment variable

**Note: You must add `php`,` mysql` bin to the `PAHT` environment variable.**

#### Linux / Unix / OSX

Add the following line to your `.bashrc` or `.zshrc`

```bash
export PATH=$PATH:/Applications/XAMPP/xamppfiles/bin/
```

Reload source

```bash
source .bashrc
# source .zshrc
```

#### Windows

```bash
setx PATH "%PATH%;C:\xampp\php;C:\xampp\mysql\bin"
```


### Install Composer/WP-CLI

- [`composer.phar`](https://getcomposer.org/download/1.2.4/composer.phar)
- [`wp-cli.phar`](https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar)

```bash
# PATH
cd /usr/bin 

# Download
curl -O https://getcomposer.org/download/1.2.4/composer.phar
curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar

# Installation - Linux / Unix / OSX
mv composer.phar composer
mv wp-cli.phar wp

# Installation - Windows
echo @php "%~dp0composer.phar" %*>composer.bat
echo @php "%~dp0wp-cli.phar" %*>wp.bat
cp composer.phar composer 
cp wp-cli.phar wp
```

### Install [DotEnv](https://github.com/aaemnnosttv/wp-cli-dotenv-command) package

```bash
wp package install aaemnnosttv/wp-cli-dotenv-command
```

## Install scripts

Copy the following line to `install.sh`

```bash
#### ↓↓↓↓ environment variables ↓↓↓↓ ####

# ACF PRO Key (required)
ACF_PRO_KEY= 

# Project

PROJECT_NAME=$1
PROJECT_DIR=/c/xampp/htdocs/$PROJECT_NAME

# Database

DB_NAME=$PROJECT_NAME
DB_USER=root
DB_PASSWORD=""
DB_HOST=localhost
DB_PREFIX=wp_

# WordPress Info
HOME_URL="http://127.0.0.1/${PROJECT_NAME}"
SITE_TITLE=$PROJECT_NAME
ADMIN_USER=admin
ADMIN_PASSWORD=admin123
ADMIN_EMAIL=admin@example.com

#### ↑↑↑↑ environment variables ↑↑↑↑ ####

# PROJECT_NAME=$(basename $PROJECT_DIR)

echo "Creating ${PROJECT_NAME} database..."

mysql -u root -e "DROP DATABASE IF EXISTS \`${PROJECT_NAME}\`"
mysql -u root -e "CREATE DATABASE IF NOT EXISTS \`${PROJECT_NAME}\` DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"

echo "Creating project ${PROJECT_NAME}..."

export ACF_PRO_KEY=$ACF_PRO_KEY

# Installing via Composer
# composer create-project wplusplus/wp-starter-kit -s dev --prefer-dist $PROJECT_DIR
# cd $PROJECT_DIR

# Installing via Git
git clone https://github.com/chenos/wp-starter-kit.git $PROJECT_DIR
cd $PROJECT_DIR
composer install

echo "Set environment variables."

wp dotenv init --template=.env.example --with-salts
wp dotenv set DB_NAME $DB_NAME
wp dotenv set DB_USER $DB_USER
wp dotenv set DB_PASSWORD $DB_PASSWORD
wp dotenv set DB_HOST $DB_HOST
wp dotenv set DB_PREFIX $DB_PREFIX
wp dotenv set ACF_PRO_KEY $ACF_PRO_KEY
wp dotenv salts regenerate

echo "Install WordPress..."

wp core install --url=$HOME_URL --title=$SITE_TITLE --admin_user=$ADMIN_USER --admin_password=$ADMIN_PASSWORD --admin_email=$ADMIN_EMAIL

echo "Activate plugins"

wp plugin activate advanced-custom-fields-pro

echo "Project Path: $PROJECT_DIR"
echo "Home url: $HOME_URL"
```

```
chmod +x install.sh
```

```
./install.sh your-project
```
