#### Proxy configuration
```php
require 'vendor/autoload.php';

$proxyConf = [
  'proto' => 'tcp',
  'address' => '192.168.1.1',
  'port' => '8080',
  'user' => 'dude',
  'pass' => 'd00d'
];

$api = new Binance\API("<api key>","<secret>", ['useServerTime'=>false], $proxyConf);
```

#### Config file in home directory
If you dont wish to store your API key and secret in your scripts, load it from your home directory
```bash
mkdir -vp ~/.config/jaggedsoft/
cat >  ~/.config/jaggedsoft/php-binance-api.json << EOF
{
    "api-key": "<api key>",
    "api-secret": "<secret>"
}
EOF
```

Optionally add proxy configuration
```bash
mkdir -vp ~/.config/jaggedsoft/
cat >  ~/.config/jaggedsoft/php-binance-api.json << EOF
{
    "api-key": "<api key>",
    "api-secret": "<secret>",
    "proto": "https",
    "address": "proxy.domain.com",
    "port": "1080"
}
EOF
```

Then leave these variables blank in the constructor
```php
$api = new Binance\API("", "", ['useServerTime'=>false], $proxyConf);
```


