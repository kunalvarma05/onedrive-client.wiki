### Fetch Children of a folder
```php
$children = $client->listChildren($itemID);
```

#### Fetch Children with only specified properties
```php
$children = $client->listChildren($itemID, ['select' => "id,name"]);
```

#### Fetch Children with expanded children collection
```php
$children = $client->listChildren($itemID, ['expand' => "thumbnails(select=medium)"]);
```