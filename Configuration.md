# CoExp Webpage Configuration

## Why .NET Core?
As a scientific group trying to improve human health through neurogenetics and the use of transcriptomic data, in RytenLab group we truly believe in the huge importance of free-software development to foster the spread of scientific knowledge around the world.

In this sense, we have made an ethical choice proclaiming the right to learn and to share what we have learned with others. Therefore, CoExp Webpage has been developed using only free software tools and programming languages:

* [.NET Core](https://dotnet.microsoft.com) - The web framework used.
* [MVC](https://dotnet.microsoft.com/apps/aspnet/mvc) - The design pattern used.
* [Apache HTTP Server Project](http://httpd.apache.org/) - The webserver chosen.
* [Plumber](https://www.rplumber.io/) - The R package used to create an API to expose CoExp R methods.
* [Kestrel](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel?view=aspnetcore-3.0) - Web server natively used by .NET Core web applications.


## CoExp Webpage Configuration
To configure CoExp Webpage in a Linux environment, it is necessary to follow a few steps detailed in this section.

### Pre-requisites

All steps and code snippets detailed in the present document have been tested in a server which met the following pre-requisites:
 
* Operating system: CentOS Linux 7 (Core)
* Apache HTTP Server: Apache/2.4.6 (CentOS)
* R version 3.5.1 (2018-07-02) -- "Feather Spray".
* [CoExp R suit-of-packages](https://github.com/juanbot/CoExpNets) (author: [Juan A. Botía](https://github.com/juanbot/)) installed.


To test whether your server meets the criteria above, you can type the next commands in your LINUX terminal:

```
# To check your operating system version:
$ cat /etc/os-release

# To check your R version:
$ R

# To test the Apache version:
$ httpd -v
```

[[Link Text|CoExp API Configuration]]

### CoExp .NET Core MVC configuration

Now, let's configure the MVC webpage.

As you may have supposed, the first step is to download CoExp webpage from GitHub. In our example, we are going to download it in a folder called 'CoExp':
```
$ cd CoExp/
$ git clone https://github.com/SoniaRuiz/CoExp_Web.git
```

Next, we build the package solution:
```
$ cd ./CoExp_Web/
$ dotnet publish -f netcoreapp2.1 -c Release
```

Now, we have all MVC libraries generated and ready to be served on a web server. However, .NET Core framework uses a Kestrel server natively thus, we first need to create a Kestrel service able to find our CoExp webpage libraries and serve them. We can approach this step by typing the commands below:
```
$ sudo nano /etc/systemd/system/kestrel-example.service
[Unit]
Description=CoExpWeb.NET Core Web page running on CentOS 7

[Service]
WorkingDirectory=/my_path_to_CoExp_folder/CoExp_Web/bin/Release/netcoreapp2.1/publish
ExecStart=/usr/bin/dotnet /my_path_to_CoExp_folder/CoExp_Web/bin/Release/netcoreapp2.1/publish/CoExp_Web.dll
Restart=always
RestartSec=10
KillSignal=SIGINT
SyslogIdentifier=dotnet-coexpweb
User=root
Environment=ASPNETCORE_ENVIRONMENT=Production

[Install]
WantedBy=multi-user.target
```

Finally, to enable and run the KESTREL service:
```
$ systemctl enable kestrel-example.service
$ systemctl start kestrel-example.service
```

### APACHE HTTP Configuration

Finally, we need to configure APACHE HTTP server to be able to serve both CoExp API and CoExp .NET Core MVC webpage.

First, let's configure APACHE to serve CoExp API. For security and best-practices reasons, this configuration will be added into a '.conf' file within the '/etc/httpd/conf.d/' folder. 
**Important:** notice that the port specified in the following chunk of code is the same one specified when we configured Plumber:

```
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

In the same we as we did in the previous step, we will add the CoExp .NET Core MVC webpage configuration into the '/etc/httpd/conf.d/example.conf' file:

```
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
 
Finally, the last step of this tutorial will be to restart APACHE HTTP server to apply the changes done in the '/etc/httpd/conf.d/example.conf' file:

```
$ apachectl restart
```