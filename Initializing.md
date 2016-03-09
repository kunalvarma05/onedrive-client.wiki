## Initializing
```php 
use Kunnu\OneDrive\Client;
use GuzzleHttp\Client as Guzzle;

//Create a Guzzle Client
$guzzle = new Guzzle;

//Access Token
$accessToken = "abcd1234....";

//Initialize the OneDrive Client
$client = new Client($accessToken, $guzzle);
```