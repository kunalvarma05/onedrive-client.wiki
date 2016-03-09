### Create File
Create a file with contents
```php
$contents = "Hello World";
$item = $client->createFile("hello.txt", $contents);
```

### Upload File
```php
$file = "/path/to/file";
$createdFile = $client->uploadFile($file);
```

#### Upload file with a new name
```php
$file = "helloworld.txt";
$createdFile = $client->uploadFile($file, "hello.txt");
```

#### Upload file to a folder
```php
$file = "helloworld.txt";
$createdFile = $client->uploadFile($file, "hello.txt", $folderID);
```