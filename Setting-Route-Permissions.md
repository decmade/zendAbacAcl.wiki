The Zend ABAC ACL module reads user attribute conditions from each route configuration array to determine what attributes should have access to the resource that the route configuration points to. If a route or its parent does not have ACL permissions configured, the ACL module does not restrict access to it. This is a way to allow certain essential routes such as the home page route to be accessible to guest users. The attributes specified in the route configuration use the [Doctrine Query Language](http://doctrine-orm.readthedocs.org/projects/doctrine-orm/en/latest/reference/dql-doctrine-query-language.html) (DQL).

The clauses specified in the DQL for access control are conditions that would be placed in the WHERE clause of a DQL statement where the Attribute table has the alias value of 'a' such as the statement below:

```php
'accessDqlConfig' => array(
   "a.name = 'siteadministrator' and a.value not in ('','0','false')",
),
```
This statement specifies that the name of the attribute MUST be 'siteadministrator' and the attribute's value cannot be '', '0', or 'false'. This clause is basically saying that the user must be a site administrator. 

The 'siteadministrator' attribute is the one standard attribute that is needed by the module. This is the one attribute that is treated as the superuser of the ACL module, which can import files affecting the permissions of other users.

Several statements can be combined to specify several attributes that are required such as in the configuration below:

```php
'accessDqlConfig' => array(
   "a.name = 'admin' AND a.value = '1'",
   "a.name = 'sitecode' AND a.value LIKE '10%'",
),
```

An array of clauses added together are evaluated with an AND clause. The above configuration will only allow users with an "admin" attribute with a value of "1" AND a "sitecode" attribute with a value LIKE '10%'.

You can also user arrays to specify an OR condition. Elements in an array are evaluated as OR conditions when there is at least one nested array at that level. For example:

```php
'accessDqlConfig' =>  array(
   array(
      "a.name = 'admin' AND a.value = '1'",
      "a.name = 'sitecode' AND a.value LIKE '10%'",
   ),
   array(
      "a.name = 'developer' AND a.value = '1'",
   ),
),
```
Because the first level of the 'accessDqlConfig' array in the example above has nested arrays, each nested array is evaluated as an OR clause. The configuration above would grant access to a user with either:
* An attribute named "admin" with a value of "1" AND a "sitecode" attribute with a value like '10%'  **OR**
* An attribute named "developer" with a value of "1"

The concept behind this nested array policy is that the arrays group criteria. The only reason to group criteria together in a nested array is because there could be more than one grouping that has access. Otherwise, all criteria can just be elements of the first level of the 'accessDqlConfig' array.

Consequently the above configuration would be evaluated the same if it was entered as follows:

```php
'accessDqlConfig' =>  array(
   array(
      "a.name = 'admin' AND a.value = '1'",
      "a.name = 'sitecode' AND a.value LIKE '10%'",
   ),
   "a.name = 'developer' AND a.value = '1'",
),
```
Because element [0] of the 'accessDqlConfig' array is a nested array, every element is evaluated with an OR. The method above is a cleaner more visual way of setting up the configuration, but it is the discretion of the developer what convention will be used. Both will work the same.

Router permissions are added to a route's 'defaults' key such as:

```php
'routes' => array(
   'somemodule' => array(
      'type' => 'Zend\Mvc\Router\Http\Segment',
      'options' => array(
         'route' => '/somemodule',
         'defaults' => array(
            'controller' => 'SomeModule\Controller\Index',
            'action'     => 'index',
            'accessDqlConfig' =>  array(
               array(
                  "a.name = 'admin' AND a.value = '1'",
                  "a.name = 'sitecode' AND a.value LIKE '74%'",
               ),
               array(
                  "a.name = 'developer' AND a.value = '1'",
               ),
            ),
         ),
      ),
   ),
),
```
The ACL module will look for this the 'accessDqlConfig' key for every route upon dispatch and determine if there is an authenticated user and that authenticated if that user has the attributes specified in this key in addition to being active in the user table of the database. If no authenticate user is found, the module will direct the user to the sign in form and return to the orginally requested route upon successful authentication.