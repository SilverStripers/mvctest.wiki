The framework used Liquid template language to make its views. Please note that not all the block level structures are tested with the framework, however IF, FOR, and Variable / Function calls are tested and working on the site. We are using a forked Liquid implementation of https://github.com/kalimatas/php-liquid written / forked by @kalimatas (Thank You!). 

template files are arrange in the following order

```
templates/
  Page.tpl
  /Layout
    Page.tpl
    HomePage.tpl
```

Page.tpl right in the templates folder acts as the base template for any controller in the above example. And you can call the template files in the Layout folder by simply calling {{ Layout }} in the root Page.tpl. 

Likewise you can share the common template items for each controller. 

Read the variables from the tpl files to learn more one how / what they are. 
