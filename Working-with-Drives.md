
## List Drives
List the available drives
```php
$client->listDrives();
```

## Select a Drive
Select the drive to work on. However, if you do not select a drive, the current selected drive defaults to your personal drive.
```php
$client->selectDrive($drive_id);
```

## Get Selected Drive
If a drive is not selected using the `selectDrive()` method before calling this method, the selected drive defaults to your personal drive.
```php
$drive = $client->getDrive();
```

## Get Default Drive
Get the Default OneDrive Drive (Your personal drive).
```php
$drive = $client->getDefaultDrive();
```

## Switch Drives
```php
$defaultDrive = $client->getDrive();
//Switch Drive
$client->selectDrive("1234")
$drive2 = $client->getDrive();
```

## Select Drive Root
Get the root folder of a drive
```php
$driveRoot = $client->getDriveRoot();
//OR
$driveRoot = $client->getDriveRoot($drive_id);
```