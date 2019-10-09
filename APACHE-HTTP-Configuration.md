## Previous:

* [[CoExp .NET Core MVC configuration|CoExp .NET Core MVC configuration]]

## APACHE HTTP Configuration

Once we have finished the configuration proposed on both [[CoExp API Configuration|CoExp API Configuration]] and [[CoExp .NET Core MVC configuration|CoExp .NET Core MVC configuration]] tutorials, it is time to configure APACHE HTTP server. The proposed Apache HTTP configuration will make able to serve both CoExp API methods and CoExp .NET Core MVC webpage.

First, we will address the APACHE configuration to serve CoExp API methods. For security and best-practices reasons, this configuration will be added into a '.conf' file within the '/etc/httpd/conf.d/' folder. 
**Important:** notice that the port specified in the following snipped is the same one specified when we configured Plumber library loading:

```sh
$ nano /etc/httpd/conf.d/example.conf
<Proxy *>
    Allow from localhost
</Proxy>
RedirectMatch permanent ^/api_test$ /api_test/
RewriteEngine on
RewriteCond %{HTTP:Upgrade} =websocket
RewriteRule /api_test/(.*) ws://localhost:8000/$1 [P,L]
RewriteCond %{HTTP:Upgrade} !=websocket
RewriteRule /api_test/(.*) http://localhost:8000/$1 [P,L]
ProxyPass /api_test/ http://localhost:8000/ connectiontimeout=3000 timeout=3000
ProxyPassReverse /api_test/ http://localhost:8000/
Header edit Location ^/ /api_test/
ProxyRequests Off
```

Next, we will address the APACHE configuration to serve CoExp MVC webpage. Thus, in the same we as we did in the previous step, we will add the CoExp .NET Core MVC webpage configuration into the '/etc/httpd/conf.d/example.conf' file:

```sh
$ nano /etc/httpd/conf.d/example.conf
<Proxy *>
    Allow from localhost
</Proxy>
RedirectMatch permanent ^/coexp_test$ /coexp_test/
RewriteEngine on
RewriteCond %{HTTP:Upgrade} =websocket
RewriteRule /coexp_test/(.*) ws://localhost:5004/coexp_test/$1 [P,L]
RewriteCond %{HTTP:Upgrade} !=websocket
RewriteRule /coexp_test/(.*) http://localhost:5004/coexp_test/$1 [P,L]
ProxyPass /coexp_test/ http://localhost:5004/coexp_test/ connectiontimeout=3000 timeout=3000
ProxyPassReverse /coexp_test/ http://localhost:5004/coexp_test/
Header edit Location ^/ /coexp_test/
ProxyRequests Off
```
 
Finally, to apply the changes done in the *'/etc/httpd/conf.d/example.conf'* file, we may want to restart APACHE HTTP server:

```sh
$ apachectl restart
```

To test whether APACHE HTTP server is working and serving our API and MVC webpage correctly, we can type the following commands:

```sh
## To test the API (the output of this method should be: ["CoExpROSMAP","gtexv6","10UKBEC","CoExpGTExV7","nabec"])
$ curl http://localhost/api_test/getNetworkCategories

## To test the MVC webpage (in this case, the output will be the CoExp webpage itself in HTML format)
$ curl http://localhost/coexp_test/Run/Annotated/
````

That's all!