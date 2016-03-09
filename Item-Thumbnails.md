### Thumbnails
#### Get an Item's thumbnails
```php
$thumbnails = $client->getItemThumbnails($item->id);
```

#### Get an Item's thumbnails with specified fields and/or size
```php
$thumbnails = $client->getItemThumbnails($item->id, ['select' => "id,large"]);
```

#### Get a Single thumbnail
```php
$thumbnailID = "0";
$thumbnail = $client->getItemThumbnail($item->id, $thumbnailID);
```