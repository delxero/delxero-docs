---
title: Getting Started
---

# Getting Started

## Installation
Steps to install Delxero Engine v1.x...

```cmd
git clone https://github.com/delxero/delxero-engine.git delxero
```

```cmd
cd delxero
```

```cmd
composer install
```

## Configurations

All configuration values are stored in the `.env` file. Below are the key settings:

##### Application Settings

```php
APP_NAME="Delxero"
APP_SHORTNAME="Delx"
```

- `APP_NAME`: Full name of the application.
- `APP_SHORTNAME`: Short alias used in logs and notifications

##### Database Settings

```php
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=delxero
DB_USERNAME=root
DB_PASSWORD=
```

##### SMS Gateway Settings

Delxero supports multiple SMS gateways for sending notifications. Configure the gateway in your `.env` file.

```php
DELXERO_SMS_GATEWAY=egosms
```

Supported SMS Gateways

- EgoSMS - Integration Guide.

> ⚡ Note: Only one gateway can be active at a time. Make sure you set the correct credentials for the chosen provider in your .env file