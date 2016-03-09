### Create a Sharing Link
```php
$type = "view"; //Read-only Permission (Default)
//OR
$type = "edit"; //Read-Write Permission

$client->createShareLink($itemID, $type);
```