## Basic Use

Create a `ConfigFactory` and add directories where it will search for `*.php` files:

	$factory = new ConfigFactory();
	$factory->addDirectory(__DIR__ . '/config');

To read a config file, simply use the `get(string $fileName)` method on the `ConfigFactory`. It will return with the first matching result in the same order in which you add directories. If no matching file is found, it returns `null`. To get the config file `./config/db.php`:

	$dbConfig = $factory->get('db');

Config files by default will have no access to any variables except global variables. To make more information available to your config files, you can [extend this package](https://github.com/figtree-php/config/wiki/Extending-Config). An example config file will look like this:

	<?php
	
	return [
		'database' => 'main',
	
		'databases' => [
	
			'main' => [
				'host' => 'http://www.db.com',
				'username' => 'root',
				'password' => 'password',
			],
	
			'alt' => [
				'host' => 'https://www.db.com',
				'username' => 'root',
				'password' => 'password',
			],
	
		],
	];

Values may then be accessed as array keys:

	$useDb = $dbConfig['database'];
	
	$mainDbConfig = $dbConfig['databases'][$useDb];
	
	// http://www.db.com
	echo $mainDbConfig['host'];

Note that values are read-only, and attempting to modify them will throw an Exception of the type `FigTree\Config\Exceptions\ReadOnlyException`.

## Additional Features

If you want to know exactly which config file is being read, the `getFileName()` method on the config instance will give you its fully-resolved file system path.

Config instances may also be serialized, converted to arrays via `toArray()`, converted into JSON either through `json_encode` or the `toJson(int $options = 0, int $depth = 512)` helper method, or converted into strings.