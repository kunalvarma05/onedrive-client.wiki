### Copy an Item
```php
$itemCopy = $client->copy($itemID, $destinationID);
```

#### Copy an item with a new name
```php
$itemCopy = $client->copy($itemID, $destinationID, "new-name.txt");
```

### Move an Item
```php
$item = $client->move($itemID, $destinationID);
```