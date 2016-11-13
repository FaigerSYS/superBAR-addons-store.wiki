***
superBAR versions that have _**Addon API v1**_ (1.5.0-1.5.2) doesn’t have checking for API version, and some users can still be on this versions. So if your addon supports only _**Addon API v2**_ I recommended to add this part of code to `$onStart` and `$onExecure` to prevent errors:
```php
if ($currentAPI === 1) {
	########
	# This part only to the $onStart
	Server::getInstance()->getLogger()->warning('Addon ... doesn\'t supports Addon API v1. Please update your superBAR to latest version!');
	########
	
	return null;
}
```