### Prepare Key Files and KeyStores. 
1. Generate a Certificate Signing Request (CSR) file (i.e, `server.csr`) and a key file (i.e, `server.key`), the key should have a `KeyPassword` set by you.

* Generate key file:

    `openssl genrsa -des3 -out server.key 2048`

* Generate CSR file:

    `openssl req -new -key server.key -out server.csr`


***
Here's the information that you'll need to create the CSR.
* Country Name (2 letter code) [XX]:US
* State or Province Name (full name) []:California
* Locality Name (eg, city) [Default City]:Irvine
* Organization Name (eg, company) [Default Company Ltd]:University of California, Irvine
* Organizational Unit Name (eg, section) []:Donald Bren School of Information and Computer Sciences
* Common Name (eg, your name or your server's hostname) []: <DomainName>
* Email Address []:helpdesk@ics.uci.edu

Please enter the following 'extra' attributes to be sent with your certificate request
* A challenge password []:     <=== LEAVE BLANK
* An optional company name []:
***

2. Send CSR file to CA (Certificate Authority), such as UCI HelpDesk(helpdesk@ics.uci.edu). They will generate you a signed certificate file. There are multiple formats for that certificate file, please use PEM format, and here we name it `server.crt`

3. Optionally, put all certs-related files in a directory (i.e, `/etc/httpd/cert`, or `/etc/apache2/cert`, etc.).

**ATTENTION: So far there are three files: `server.key`, `server.csr`, `server.crt`. Please note for the difference. You only need `server.csr` to obtain `server.crt`, and no longer needed it for following steps. For all following steps, you should be using `server.crt`**

4. Generate keystore with PKCS#12 (Public Key Cryptography Standard #12) encryption.
`openssl pkcs12 -export -in server.crt -inkey server.key -out keystore.p12`

5. Generate keystore with JKS (Java KeyStore) format.
`keytool -importkeystore -srckeystore keystore.p12 -srcstoretype pkcs12 -destkeystore keystore.jks -deststoretype JKS`

Also save to default java keystore named `cacerts`, password `changeit` by default.

`keytool -importkeystore -srckeystore keystore.p12 -srcstoretype pkcs12 -destkeystore /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.242.b08-0.amzn2.0.1.x86_64/jre/lib/security/cacerts -deststoretype JKS`

   _You will be prompt for `KeyPassword `, and also create a new **`JKSpassword`** for `keystore.jks`. You will need it for starting servers._


### Setup HTTPS on Apache
1. Add HTTPS Virtual Host. (use `/etc/httpd/site-enabled/000-default.conf` or `/etc/apche2/sites-enabled/ssl-default.conf`)
```
<VirtualHost *:443>
    DocumentRoot /var/www/html
    ServerName coronavirustwittermap.ics.uci.edu

    SSLEngine on
    SSLProxyEngine on
    SSLProtocol TLSv1 TLSv1.1 TLSv1.2 SSLv3
    SSLCipherSuite ECDHE-RSA-AES128-GCM-SHA256:ECDHE:ECDH:AES:HIGH:!NULL:!aNULL:!MD5:!ADH:!RC4
    # change to public key file path
    SSLCertificateFile cert/server.crt
    # change to private key file path
    SSLCertificateKeyFile cert/server.key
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
When starting Cloudberry, use command line variables to enable http and https on different ports, with specifying the keystore (JKS) location and password.
For example:
```
-Dhttps.port=9000 \
-Dhttp.port=9002 \
-Dhttps.keyStore=<JKS path> \
-Dhttps.keyStorePassword=<JKSpassword>
```

### Setup TwitterMap to handle HTTPS
1. Edit `application.conf` to communicate with Cloudberry on port 9000.

```
cloudberry.register = "http://localhost:9000/admin/register" # talks to cloudberry's HTTP port, not going through Apache
cloudberry.host = "coronavirustwittermap.ics.uci.edu" 
cloudberry.port = "9002" # talks to cloudberry's HTTPS port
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

