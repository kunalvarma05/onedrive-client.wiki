### Update an Item's MetaData
```php
$metadata = array("name" => "new-name.txt");
$update = $client->updateMeta($itemID, $metadata);
```

#### Updating Item's Parent Reference
You can move an item to a new location via the `parentReference` property
```php
$metadata = array("parentReference" => ["id" => $parentID]);
$updatedItem = $client->updateMeta($itemID, $metadata);
```