# CoExp Web Application Configuration

## Why ASP.NET Core?
As a scientific group trying to improve human health through the use of transcriptomic data, in RytenLab group we truly believe in the huge importance of free-software development to foster the spread of scientific knowledge around the world.

In this sense, we have made an ethical choice proclaiming the right to learn and to share what we have learned with others. Therefore, CoExp Web Application has been developed using only open-source software tools and open-source and cross-platform programming languages:

* [ASP.NET Core](https://dotnet.microsoft.com) - The web framework used.
* [MVC](https://dotnet.microsoft.com/apps/aspnet/mvc) - The design pattern used.
* [Apache HTTP Server Project](http://httpd.apache.org/) - The webserver chosen.
* [Plumber](https://www.rplumber.io/) - The R package used to create an API to expose CoExp R methods.
* [Kestrel](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel?view=aspnetcore-3.0) - Web server natively used by .NET Core web applications.


## CoExp Web Application Configuration
To configure CoExp Website in a Linux environment, it is necessary to follow a series of steps that have been detailed in this Wiki Section.

### Pre-requisites

All steps and code snippets shown in this tutorial have been tested in a server meeting the following pre-requisites:
 
* Operating system: CentOS Linux 7 (Core)
* Apache HTTP Server: Apache/2.4.6 (CentOS)
* R version 3.5.1 (2018-07-02) -- "Feather Spray".
* [CoExp R suit-of-packages](https://github.com/juanbot/CoExpNets) (author: [Juan A. Botía](https://github.com/juanbot/)) previously installed.
* ASP.NET Core SDK installed (click [here](https://dotnet.microsoft.com/download/linux-package-manager/rhel/sdk-current) for more information).


To test whether your server meets the criteria above, you may want to type the following commands in your LINUX terminal:

```
# To check your operating system version:
$ cat /etc/os-release

# To check your R version:
$ R

# To test the Apache version:
$ httpd -v
```

## Table of contents:

* [[CoExp API Configuration|CoExp API Configuration]]
* [[CoExp .NET Core MVC configuration|CoExp .NET Core MVC configuration]]
* [[APACHE HTTP Configuration|APACHE HTTP Configuration]]