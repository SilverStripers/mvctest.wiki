## Define Models 

All model classes must be extended from the `Record` class.

Once you create a new model class make sure you run the build controller which builds the database tables to store your data. http://mysite.com/Build

## Define fields 

To define fields on a model you have to create a static function call fields and return an array of data. 

```

class Member extends Record 
{

    public static function fields()
    {
        return array(
            'FirstName'    => 'Varchar(50)',
            'Surname'      => 'Varchar(50)',
            'Email'        => 'Varchar(100)'
        );
    }

}

```

The above model will make a table called Member to store the member fields, and make columns FirstName, Surname, and Email. And the types of the fields will be Varchar. 

## Write

To write data to your database you just have to create / edit the model object and call its write method. 

```
$member = new Member();
$member->FirstName = 'My Name';
$member->write();
```

## Read 

To read data you are provided with three different functions. 

### Record::find

Query the database for and returns a list of record objects in an array. Method arguments are Where, Limit, Order.  

### Record::find_one

Query the database and return the first matching record object. Method arguments are Where. 

### Record::find_by_id 

Query the database to find a record with the matching ID. 