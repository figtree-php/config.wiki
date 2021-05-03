Config files are read in through a dedicated Reader class with no properties to minimize exposure of sensitive information to those config files. Making information available in the context of config files requires extending three classes in the `FigTree\Config` namespace to pass that information along in the chain:

1. `AbstractConfigFactory` - The main access point from your application.
2. `AbstractConfig` - The instances retrieved by the Factory, which is also responsible for creating the Reader.
3. `ConfigReader` - Reads the config file with some checks to make sure it's handled accordingly.

## Factories

To start making information available, extend `AbstractConfigFactory` however you need to do so in order to set properties on it to pass onto the rest of the chain (for instance, through `__construct()` or through setters).

After that, you'll need to extend the method `public function create(string $path): Contracts\ConfigInterface`, which is responsible for creating a Config instance. Create your own Config instance, setting those properties however you see fit, and return it.

### Example:

	<?php

	namespace App\Config;

	use FigTree\Config\AbstractConfigFactory;
	use FigTree\Config\Contracts\ConfigInterface;

	class ConfigFactory extends AbstractConfigFactory
	{
		public function __construct(protected string $env)
		{
			//
		}

		/**
		 * Create a Config instance.
		 *
		 * @param string $path
		 *
		 * @return \App\Config\Config
		 */
		public function create(string $path): ConfigInterface
		{
			return new Config($this->env, $path);
		}
	}


## Configs

Extend the class `AbstractConfig`, taking the information from the factory you want to pass to each Reader. Your constructor will also need to accept a string representing the config path and call `setFileName($path)`.

After that, you'll need to extend the method `public function createReader(): Contracts\ConfigReaderInterface`, which is responsible for creating a Reader instance, as your Factory did to create your Config.

### Example

	<?php

	namespace App\Config;

	use FigTree\Config\AbstractConfig;
	use FigTree\Config\Contracts\ConfigReaderInterface;

	class Config extends AbstractConfig
	{
		/**
		 * Construct an instance of Config.
		 *
		 * @param string $env
		 * @param string $fileName
		 */
		public function __construct(protected string $env, string $fileName)
		{
			$this->setFileName($fileName);
		}

		/**
		 * Create a ConfigReader instance.
		 *
		 * @return \App\Config\ConfigReader
		 */
		public function createReader(): ConfigReaderInterface
		{
			return new ConfigReader($this->env);
		}
	}

## Readers

Extend the class `ConfigReader`, taking the information passed in through your Config's `createReader()` method. Any properties and methods you create will be available in your config file.

### Example

	<?php

	namespace App\Config;

	use FigTree\Config\ConfigReader as AbstractConfigReader;

	class ConfigReader extends AbstractConfigReader
	{
		public function __construct(protected string $env)
		{
			//
		}

		protected function isProduction(): bool
		{
			return (strtolower($this->env) == 'production');
		}
	}


## Config File

With your modified config chain set up, you can add a typehint to the top of your config file, to make it easier for your IDE to suggest properties and methods that are now exposed in your config files. For instance, if your new Reader class is `App\Config\ConfigReader`:

	<?php
	
	/**
	 * @var \App\Config\ConfigReader $this
	 */
	
	return [
		'debug' => (!$this->isProduction())
	];
