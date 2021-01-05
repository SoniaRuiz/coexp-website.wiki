### Previous:

* [[Configuration|Configuration]]

## CoExp API configuration

We have chosen [Plumber](https://www.rplumber.io/) R package to create an API to expose the [CoExpNets](https://github.com/juanbot/CoExpNets) methods.

First, we install the Plumber package. To install the latest stable version from CRAN, we can type the following command:
```R
install.packages("plumber")
```
To install the latest development version of Plumber from GitHub, we can type:
```R
devtools::install_github("trestletech/plumber")
```
Next, we need to create the API to expose the CoExpNets R methods. This step might sound daunting, but it is very straightforward: we only need to generate an R file and include on it all CoExpNets methods we would like to expose through the API. The formatting looks like follows:
```R
## 1. To publish a GET version of the CoExpNets R function called 'getNetworkCategories()':
#' @get /getNetworkCategories 
coexpapi.getNetworkCategories = function(){ #this is the name of my API function
  print("getNetworkCategories() GET method has requested!") # this is just a friendly message
  getNetworkCategories() # requesting the original CoExp R method
}

## 2. On the other hand, to publish the POST version of the same method described above:
#' @post /getNetworkCategories
#' @json # Because we are using POST, we have to specify the format of the parameters
coexpapi.getNetworkCategories = function(){
  print("getNetworkCategories() POST method has been requested!")
  getNetworkCategories()
}

```
Once we have the API file created (let's call it 'api.R'), the next step would be to expose it. This step is even simpler than the previous one: we only need to open an R console and type the following set of commands. 

**Important:** because we want to expose the methods of [CoExpNets](https://github.com/juanbot/CoExpNets) (author: [Juan A. Botía](https://github.com/juanbot/)) packages, we previously need to load the necessary CoExpNets R libraries in our R console. If we omit this step, Plumber package will not be able to publish the methods of a non-loaded CoExp R package.
```R
# First, we load and initiate CoExp R libraries:
source("our_path/coexp/coexpression.R",chdir=T)
coexp.initDb("NoFull")

# Second, we load Plumber library and specify the path to our API file:
library(plumber) 
r <- plumb("our_path/api.R") 

# Finally, we expose the API library in a port of our own choice:
r$run(port=8000)
```

That's all!

### Next:

* [[CoExp ASP.NET Core MVC configuration|CoExp ASP.NET Core MVC configuration]]
