### Search
```php
$query = "search query";
$search = $client->selectDrive($drive->id)->search($query);
```

#### Search inside a folder
```php
$query = "search query";
$parentFolderID = "1234";
$search = $client->selectDrive($drive->id)->search($query, $parentFolderID);
```