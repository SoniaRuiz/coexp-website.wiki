### Previous:

* [[CoExp API Configuration|CoExp API Configuration]]

## CoExp .NET Core MVC configuration

Now, let's configure the CoExp MVC webpage.

As you may have supposed, the first step is to download CoExp webpage from GitHub. In our example, we are going to download it in a folder called 'CoExp':
```bash
$ cd CoExp/
$ git clone https://github.com/SoniaRuiz/CoExp_Web.git
```

Next, we need to build the package solution (this step is essential to generate all CoExp webpage libraries):
```sh
$ cd ./CoExp_Web/
$ dotnet publish -f netcoreapp2.1 -c Release
```

If everything has gone as expected, we should have all MVC libraries generated and ready to be served on a web server. However, .NET Core framework natively uses a Kestrel server, therefore, we first need to create a Kestrel service able to find our CoExp webpage libraries and serve them. We can approach this step by typing the commands shown below:
```sh
$ nano /etc/systemd/system/kestrel-example.service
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

Finally, the only thing left to do is to enable and start the KESTREL service:
```sh
$ systemctl enable kestrel-example.service
$ systemctl start kestrel-example.service
```

That's all!

### Next:

* [[APACHE HTTP Configuration|CoExp .NET Core MVC configuration]]