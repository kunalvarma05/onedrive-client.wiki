### Create Folder
Create a folder
```php
$folder = $client->createFolder("Test Folder");
```

#### Create Folder inside another folder
```php
$parentFolderID = "1234";
$folder = $client->createFolder("Test Folder", $parentFolderID);
```