### Troubleshooting
If you get the following errors, please synchronize your system time.
```
signedRequest error: {"code":-1021,"msg":"Timestamp for this request was 1000ms ahead of the server's time."}
signedRequest error: {"code":-1021,"msg":"Timestamp for this request is outside of the recvWindow."}
balanceData error: Please make sure your system time is synchronized, or pass the useServerTime option.
```

#### useServerTime Method 1
```php
$api = new Binance\API("<key>", "<secret>", ['useServerTime'=>true]);
```
#### useServerTime Method 2
```php
//Call this before running any functions
$api->useServerTime();
```