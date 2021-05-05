Classes within this package are included in the `FigTree\Config` namespace.

## Basic Use

Create a `ConfigRepository` then add directories to the `ConfigRepository` where it will search for `*.php` files:

	// create the default implementation
	$repo = ConfigRepository::create();

	// or do so manually
	$factory = new ConfigFactory();

	$repo = new ConfigRepository($factory);

	// add a directory to search for config files
	$repo->addDirectory(__DIR__ . '/config');

To read a config file, simply use the `get(string $fileName)` method on the `ConfigRepository`. It will search for any file name ending with `.php` in the given directories, in the same order in which you added them. If multiple instances are found, they are merged, with the last instances taking precedence. If no matching file is found, it returns `null`.

To get the config file `./config/db.php`:

	$dbConfig = $repo->get('db');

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

### Config Instances

If you want to know exactly which config files are being read, the `getPaths()` method on the config instance will give you their fully-resolved file system paths.

Config instances may also be serialized, converted to arrays via `toArray()`, converted into JSON either through `json_encode` or the `toJson(int $options = 0, int $depth = 512)` helper method, or converted into strings through `strval`, `serialize` or the `toString()` helper method.

### Configurable

This package provides the interface `Contracts\ConfigurableInterface` and the trait `Concerns\Configurable` to provide access to a `ConfigRepository` if using an IoC container that allows sideloading. It also provides the helper method `config(string $fileName)` to retrieve the given config instance.