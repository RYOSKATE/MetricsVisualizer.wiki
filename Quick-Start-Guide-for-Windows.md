# Environment
It is recommended for windows user to use [XAMPP](https://www.apachefriends.org/index.html) to get up and run this system.

This system was developed by [xampp-win32-5.6.8-0-VC11-installer.exe](http://sourceforge.net/projects/xampp/files/XAMPP%20Windows/5.6.8/).

After installing xampp, start Apache and MySQL and set root username and password.

Download this repository and place it in the htdocs folder after decompressing.

(e.g. C:\develop\xampp\htdocs\MetricsVisualizer\app\...)

# Initial Setting
* Apache & MySQL Admin Settings on [http://localhost/security/xamppsecurity.php](http://localhost/security/xamppsecurity.php)

Next, create a new database for this system. 

* Database Settings on [http://localhost/phpmyadmin/](http://localhost/phpmyadmin/)

1. Click [new] button on a left panel.
1. Input a name of a new database such as `visualizetool`.
1. It is recommended to set collation to `utf8_general_ci`
1. Click [create] button.
1. Select the new database on the left panel.
1. Import the database structure setting from `visualize_tool.sql` in this repository (with default options).

Change the setting in app/Config/database.php as following:
```
class DATABASE_CONFIG {
	public $default = array(
		'datasource' => 'Database/Mysql',
		'persistent' => false,
		'host' => 'localhost',
		'login' => 'root',
		'password' => 'root',
		'database' => 'visualizetool',
		'prefix' => '',
		//'encoding' => 'utf8',
	);
}
```

# Start The System
Open [http://localhost/MetricsVisualizer/graphs](http://localhost/MetricsVisualizer/graphs)

There are two default users.
* Admin user
  * username: root
  * password: root
* Read only user
  * username: reader
  * password: reader

Admin user can add a new user.

First, set the metrics list from `MetricsList` on the header menu as Admin user. 

Then, upload the CSV file of the data to visualize from `Upload` Menu.

Detailed formats and notes are written on the displayed page.