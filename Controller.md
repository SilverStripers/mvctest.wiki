Controller is the base class which handles the requests to the applications. The htaccess redirects all requests to index.php, which calls the Router class which then calls the correct controller by mapping the Pages in the database, and returns the output to the View. 

## Controller

If you want to have controller which really doesn't bind to any data, like the build controller, you will have to define routes.

```
Router::add_route('build', 'BuildController');
```

The above adds a route to the system and any request which comes up to a URL called build in the site get's redirected to that. 



If you want to bind your controller with a model like the *Page* you will need to define both the model class and the Controller class, See the example below. With this once you add data to the system it will retrieve the page's classname and then will use the correct controller class. However it is really important that you follow the convention to name the Model and the Controller classes. 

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