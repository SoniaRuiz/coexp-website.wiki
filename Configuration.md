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
To configure CoExp Webpage in a Linux environment, it is necessary to follow the next steps.

### CoExp API configuration
To address the creation of CoExp API, we have chosen [Plumber](https://www.rplumber.io/) R package. Thus, first of all, let's install Plumber package.

To install the latest stable version from CRAN, we can type the following command:
```
install.packages("plumber")
```
On the contrary, if we prefer to install the latest development version from GitHub:
```
devtools::install_github("trestletech/plumber")
```
Next, we need to create the API to expose all CoExp R methods. This step might sound daunting, but it is very straightforward: we only need to create a .R file and include on it - by following a specific format - all CoExp R methods we would like to publish.
 
