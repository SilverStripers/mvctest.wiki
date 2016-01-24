Controller is the base class which handles the requests to the applications. The htaccess redirects all requests to index.php, which calls the Router class which then calls the correct controller by mapping the Pages in the database, and returns the output to the View. 

## Controller

Each controller can be directly called by calling its name from the URL. http://mysite.com/Build calls the Build controller. Which scaffolds the database for you. Likewise you can call any controller class by calling the URL directly. However if you'd like to associate your controller with a data record you must define a model class which extends from Page. And then a controller for that class. See the example below. 


```

class HomePage extends Page 
{
   ....
}


class HomePageController extends PageController {
   ....
}

```

If you create a data record in the database for the HomePage when rendering that record the system will use the HomePageController class. Views will be specific for the controllers. EG: when rendering the HomePageController the system will look for HomePageController.tpl file, failing that it will look for Page.tpl.

Please refer View wiki page for more details on Views. 
## Adding actions 

Adding an action for a controller is simple as defining a method. 

If your controller class looks like this 

```
class HomePageController extends PageController 
{
    function contact(){
        ....
    }
}
```

You can call the contact function by setting up the URL to http://mysite.com/home/contact where home is the URLSegment of the HomePage object in the database. 