## CoExp .NET Core MVC configuration

Now, let's configure the CoExp MVC webpage.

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

That's all!