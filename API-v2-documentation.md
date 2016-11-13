***
##### [Addon blank](https://github.com/FaigerSYS/superBAR-addons-store/blob/master/blank/API_v2.php) | [Some complications](https://github.com/FaigerSYS/superBAR-addons-store/wiki/Some-complications)
**Addons API v2** compatible with all superBAR versions beginning from 1.6.0
***
### Beginning
**_$onStart()_** - function that runs when addon enables. Must return array with data (please see [blank](https://github.com/FaigerSYS/superBAR-addons-store/blob/master/blank/API_v2.php)).

**_$onEnable()_** - function that runs when addon executing for HUD. please see [blank](https://github.com/FaigerSYS/superBAR-addons-store/blob/master/blank/API_v2.php) to get more info
***
### Global variables
You can save any data in $onStart() to use it later in $onExecute(). It can be for example plugin that must be received once. Function:
```php
$this->setVariable($data);
```
Can be used in $onExecute to change variable
***