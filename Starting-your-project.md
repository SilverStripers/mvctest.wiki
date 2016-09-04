## Conventions 

It is recommended to follow the patterns described below. Specially if you are a developer candidate, because we are going to strict on how well you can follow the coding standards. 

## PSR 2

We have used PSR-2 coding standards for the libs, and advice you to keep using PSR-2 as well.

## Structure 

First your project has to be split into smaller modules. A module is a collection of Models, Views, and Controllers which can perform a separate entity of a larger project. Modules are contained in folders in the root folder (where the lib folder is at) of the project. 

Modules have a folder pattern like the following: 

```
mymodule/
 /controller
 /model
 /view 
```

The folders itself define their purpose. However all your controller codes has to be in the controller folder, and the model has to reside in model folder, and what ever is relevant to the views has to be in view. 
Your template files to render contents are written in liquid template language, and will be sitting in themes/templates folder. Also if there are any assets like images, css files etc these can sit in the themes folder as well. 

## Manifests 

The framework keeps manifest caches of the classes in order to load them on the application run. After you define any classes you may want to make sure to call the application with a param named build 

http://mysite.com?regenerate=1

When the framework see the build variable it will update all its caches, and you do not have to worry about requiring / including your PHP files. 
