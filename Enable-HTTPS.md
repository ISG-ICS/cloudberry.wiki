### Prepare Key Files and KeyStores. 
1. Obtain certificate file (i.e, `server.crt`) and key file (i.e, `server.key`), the key should have a `KeyPassword` set by you.
2. Optionally, put all certs-related files in a directory (i.e, `/etc/httpd/cert`, or other customized directories).
3. Generate keystore with PKCS#12 (Public Key Cryptography Standard #12) encryption.
`openssl pkcs12 -export -in server.crt -inkey server.key -out keystore.p12`

4. Generate keystore with JKS (Java KeyStore) format.
`keytool -importkeystore -srckeystore keystore.p12 -srcstoretype pkcs12 -destkeystore keystore.jks -deststoretype JKS`

   _You will be prompt for `KeyPassword `, and also create a new **`JKSpassword`** for `keystore.jks`. You will need it for starting servers._


### Setup HTTPS on Apache
1. Add HTTPS Virtual Host. (use `/etc/httpd/site-enabled/000-default.conf` or `/etc/httpd/conf.d/http.conf`)
```
<VirtualHost *:443>
    DocumentRoot /var/www/html
    ServerName coronavirustwittermap.ics.uci.edu

    SSLEngine on
    SSLProxyEngine on
    SSLProtocol TLSv1 TLSv1.1 TLSv1.2 SSLv3
    SSLCipherSuite ECDHE-RSA-AES128-GCM-SHA256:ECDHE:ECDH:AES:HIGH:!NULL:!aNULL:!MD5:!ADH:!RC4
    SSLCertificateFile cert/server.crt # change to public key file path
    SSLCertificateKeyFile cert/server.key # change to private key file path
    ErrorLog "/etc/httpd/logs/error.log"
    CustomLog "/etc/httpd/logs/access.log" combined
</VirtualHost>
```

2. Use Proxy to redirect all 443(HTTPS) traffic to port 9001, so as `wss` traffic to port 9000. 

```
    ProxyPass / https://coronavirustwittermap.ics.uci.edu:9001/
    ProxyPassReverse / https://coronavirustwittermap.ics.uci.edu:9001/

    # Production setting -Begin-
    <Location "/assets">
      ProxyPass "https://coronavirustwittermap.ics.uci.edu:9001/assets/"
    </Location>
    <Location "/apps/assets">
      ProxyPass "https://coronavirustwittermap.ics.uci.edu:9001/assets/"
    </Location>
    <Location "/apps/city">
      ProxyPass "https://coronavirustwittermap.ics.uci.edu:9001/city"
    </Location>
    <Location "/apps/cityPopulation">
      ProxyPass "https://coronavirustwittermap.ics.uci.edu:9001/cityPopulation"
    </Location>
    <Location "/berry">
      ProxyPass "https://coronavirustwittermap.ics.uci.edu:9000/berry"
    </Location>
    <Location "/ws">
      ProxyPass "wss://coronavirustwittermap.ics.uci.edu:9001/ws" disablereuse=On
    </Location>
    <Location "/checkQuerySolvableByView">
      ProxyPass "wss://coronavirustwittermap.ics.uci.edu:9001/checkQuerySolvableByView"
    </Location>
    <Location "/liveTweets">
      ProxyPass "wss://coronavirustwittermap.ics.uci.edu:9001/liveTweets"
    </Location>
    <Location "/autoComplete">
      ProxyPass "wss://coronavirustwittermap.ics.uci.edu:9001/autoComplete"
    </Location>
    # Production setting -End-

```

3. Force port 80 (HTTP) traffic to be redirected to 443 (HTTPS)
in <VirtualHost *:80>, add the following:
```
  # Force HTTPS
  RewriteEngine on
  RewriteCond %{SERVER_NAME} =coronavirustwittermap.ics.uci.edu
  RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
```

4. Restart Apache
```
sudo systemctl restart httpd
```
You will be prompted for the `KeyPassword`


### Setup Cloudberry to handle HTTPS
When starting Cloudberry, use command line variables to disable http and enable https, with specifying the keystore (JKS) location and password.
For example:
```
-Dhttps.port=9000 \
-Dhttp.port=disabled \
-Dhttps.keyStore=<JKS path> \
-Dhttps.keyStorePassword=<JKSpassword>
```

### Setup TwitterMap to handle HTTPS
1. Edit `application.conf` to communicate with Cloudberry on port 9000.

```
cloudberry.register = "https://coronavirustwittermap.ics.uci.edu:9000/admin/register"
cloudberry.host = "coronavirustwittermap.ics.uci.edu" 
cloudberry.port = "9000"
cloudberry.ws = "wss://"
```
_**Hosts cannot be localhost.**_

2. When starting TwitterMap, use command line variables to disable http and enable https, with specifying the keystore (JKS) location and password.
For example:
```
-Dhttps.port=9001 \
-Dhttp.port=disabled \
-Dhttps.keyStore=<JKS path> \
-Dhttps.keyStorePassword=<JKSpassword>
```

