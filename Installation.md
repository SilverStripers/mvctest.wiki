## Requirements 

* Apache / NginX webserver
* PHP 5.5+
* MySQL 5+
* Composer 
* mod_rewrite enabled for Apache 

## Installation

Follow these steps to install this framework. 

1. Clone or [download source](https://github.com/SilverStripers/mvctest/archive/master.zip).
2. Place it in a folder of the web route.
3. Open a terminal window (if windows the Command Line)
4. CD in to the folder you extracted the codes
5. Run [composer](https://getcomposer.org/). (If you are not familiar with composer try this [link](https://getcomposer.org/doc/00-intro.md))
6. Make the db.php file, duplicate db.sample.php, and enter the details. 
7. Run build http://mysite.com/path/build?regenerate=1

Thats all you have to do to install the framework.

## Configurations 

The database configurations are stored in db.php file.

The generic file looks like this 

```
<?php

return array(
	"host"			=> "localhost",
	"username"		=> "root",
	"password"		=> "root",
	"database"		=> "mvctest"
);
```

If you want to store any other configs you can use the config.yml file. Any global configs like Base URL, etc.

##Basics

### Adding new PHP files

All the php files and classes in the framework works with a manifest and a custom class loader. This means that you dont have to write include / require statements to add any classes in. 

Once you make your classes you have to rebuild the class manifest, this is done by adding regenerate=1 as a get param. *EG: http://mysite.com?regenerate=1*

### Scaffolding the database 

If you want to scaffold the database (add / change database fields), you will have to run the build controller. Define the model objects, and run http://mysite.com/build?regenerate=1

This article explains more on how to start coding https://github.com/SilverStripers/mvctest/wiki/Starting-your-project  
