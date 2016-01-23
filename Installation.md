## Requirements 

* Apache / NginX webserver
* PHP 5.5+
* MySQL 5+
* Composer 
* mod_rewrite enabled for Apache 

## Installation

In order to install the framework, clone the git repo to your DOCROOT folder. CD to the DOCROOT. Run composer update to install the dependency modules. Configure the database details. And you will be able to start using the framework. 

## Configurations 

DB configs are stored in a YAML file named db.yml. 

```
   Database:
     host: 'localhost'
     user: 'root'
     password: 'root'
     db: ''
```