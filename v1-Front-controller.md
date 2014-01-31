Fuel Start use 2 level template layout. First one is the whole webpage layout and second is content page layout.

The content page layout will be put into webpage layout with generatePage() method.

To do this, you must extend frontend controller to \Controller_BaseController.

Example:
```php
class Controller_Homepage extends \Controller_BaseController 
{
    public function action_index() 
    {
        // set head output here (title, meta, link, js)
        $output['page_title'] = $this->generateTitle('Home page');

        return $this->generatePage('front/templates/home/home_v', $output, false);
    }
}
```

From the example above. the view of this controller->method is in public/themes/``<theme_name>``/front/templates/home/home_v.php

The $output variable is for easily to understand that it will be work with views, or theme and $data will be use with data base actions (insert/update/delete/select).

``generateTitle`` method is for generate that page name with site name

``generateTitle($title, $name_position = 'last');``

``$title`` is title name of current page

``$name_position`` can be 'first' or 'last'

Example:
```php
$this->generateTitle('page name', 'first'); // return "site name | page name"
$this->generateTitle('page name', 'last'); // return "page name | site name"
```