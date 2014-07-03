This module has been created to help the developers to follow the structure of the modules built in ShineISP. This module is a C.R.U.D. 

The datagrid: [http://i.minus.com/ife6DuNudoXbr.png](http://i.minus.com/ife6DuNudoXbr.png)

### What is the CRUD?
As Wikipedia writes, in computer programming, create, read, update and delete (as an acronym CRUD or possibly a Backronym) (Sometimes called SCRUD with an "S" for Search) are the four basic functions of persistent storage.

### What have I to do?
Simple copy the module and rename the files called Dummy... with the name of our module and develop your own module. It's really simple! You have to change the name "Dummy" and "dummy" in the text contained in the php files too! Then you have to know how the Zend Framework 2 works but essentially is a php application in a MVC structure.

### What is the MVC?
As Wikipedia tells is that the Model–view–controller (MVC) is a software architectural pattern for implementing user interfaces. It divides a given software application into three interconnected parts, so as to separate internal representations of information from the ways that information is presented to or accepted from the user....but this is something that you already know!

### So now?
We have already tell you to copy and paste the Dummy module in the "modules" directory changing the name in what name you like. Then execute the data.sql file that you can see in the "data" directory within the Dummy module by PhpMyAdmin. Afterwards you have to enable the module using the config/application.config.php adding it in the main config array.

The form: [http://i.minus.com/ibg6H7j14vl80Z.png](http://i.minus.com/ibg6H7j14vl80Z.png)

### The admin menu
You have to change the menu name too! Open the YourModule/config/module.config.php and change the name of the 'label' and the path checking the route!

The menu: [http://i5.minus.com/iE5qEFVExgNVn.png](http://i5.minus.com/iE5qEFVExgNVn.png)

		'navigation' => array(
				'admin' => array(
						'dummy' => array(
								'label' => 'Dummy',
								'route' => 'home',
						        'icon' => 'fa fa-user',
								'pages' => array (
										array (
												'label' => _('Dummys'),
												'route' => 'zfcadmin/dummy/default',
										        'icon' => 'fa fa-group',
										)
								),
						),
				),
		),

### Execute the code!
Open your ShineISP installation by your preferite browser and type the shineisp url for instance http://www.my-shineisp.com/admin a new menu item will appear at the top of the page.
