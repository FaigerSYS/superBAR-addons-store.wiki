***
##### [Addon blank](https://github.com/FaigerSYS/superBAR-addons-store/blob/master/blank/API_v1.php)
**Addons API v1** compatible with all superBAR versions beginning from 1.5.0
***
### Beginning
**_$onStart()_** - function that runs when addon enables. Must return string to replace in the HUD format. Example:
```php
$onStart = function() {
	$string = '%HEALTH%';
	return $string;
};
```

**_$onEnable()_** - function that runs when addon executing for HUD. It takes arguments: $player and $var (more about it later). Must return string to use in the HUD. Example:
```php
$onExecute = function($player, $var) {
	$output = $player->getHealth();
	return $output;
};
```
***
### Global variables
You can save any data in $onStart() to use it later in $onExecute(). This can be for example plugin that must be received once. Example:
```php
use pocketmine\Server;

$onStart = function() {
	$string = '%EXAMPLE%';
	
	# There you can store data
	$this->createVariable = Server::getInstance()->getPluginManager()->getPlugin('SomePlugin');
	
	return $string;
};

$onExecute = function($player, $var) {
	# $var - it's a data that you stored in $onStart()
	$output = $var->someMethod($someArgument);
	return $output;
};
```
***