### Get Item
Fetch an item
```php
$item = $client->getItem($itemID);
```

#### Fetch an item along with it's children
```php
$withChildren = true;
$item = $client->getItem($itemID, $withChildren);
```

#### Fetch an item only with the specified properties
See: [OneDrive Selecting Properties](https://dev.onedrive.com/odata/optional-query-parameters.htm#selecting-properties)
```php
$item = $client->getItem("7D780E8525603004!1324", true, ["select" => "id,name,size"]);
```

#### Fetch an item and expand a children collection
See: [OneDrive Expanding Collections](https://dev.onedrive.com/odata/optional-query-parameters.htm#expanding-collections)
```php
$item = $client->getItem($itemID, $withChildren, ["expand" => "children(select=id,name,size)"]);
```