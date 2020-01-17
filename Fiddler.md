### Https
```
<client>; ssl2; ssl3; tls1.0; tls1.1; tls1.2
```
### Capturing Web Service Requests
```
$ netsh winhttp show proxy
$ netsh winhttp set proxy 127.0.0.1:8888
$ netsh winhttp reset proxy
```

***

Go to `C:\Windows\System32\drivers\etc\hosts` and add following line;

`127.0.0.1	localhost.yourwebsite.com`

Then in `app.config` or `web.config` include:

```
 <system.net>
    <defaultProxy>
      <proxy proxyaddress="http://localhost.yourwebsite.com:8888" bypassonlocal="false" />
    </defaultProxy>
    <connectionManagement>
      <clear />
      <add address="*" maxconnection="100" />
    </connectionManagement>
  </system.net>
```

```
 HttpMessageHandler handler = new HttpClientHandler()
            {
                Proxy = new WebProxy()
                {
                    Address = new Uri("http://localhost.yourwebsite.com:8888")
                }
            };
            HttpClient = new HttpClient(handler);
```