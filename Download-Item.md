### Download Item and Save it to a file
```php
$downloadedContent = $client->downloadItem($item->id);
file_put_contents("/path/to/file", $downloadedContent);
```