Source code of HTPmod ShinyApp can be found at GitHub [https://github.com/htpmod/HTPmod-shinyApp](https://github.com/htpmod/HTPmod-shinyApp). See [this link](http://www.epiplant.hu-berlin.de/shiny/app/HTPmod/) for demo. 

## 1. Install R and the Shiny package
Before installing Shiny Server, you'll need to install R and the Shiny package. On a CentOS system, you can do this using the following command to install R:
```
sudo yum install R
```

Then type `R` in the console to start an R session and install the Shiny package: 
```
install.packages('shiny', repos='https://cran.rstudio.com/')
```

## 2. Install Shiny Server 
To run Shiny apps, you need to install the [Shiny Server](https://www.rstudio.com/products/shiny/shiny-server/) on your server. Please follow [this link](https://www.rstudio.com/products/shiny/download-server/) to install an Open Source Shiny Server, and follow [this link](http://docs.rstudio.com/shiny-server/) to configure the Shiny Server. 

## 3. Install required R packages
You may need to install the following R packages. Type `R` to start an R session and then run the following commands in R: 
```
install.packages("ade4")
install.packages("ape")
install.packages("AppliedPredictiveModeling")
install.packages("caret")
install.packages("cba")
install.packages("corrplot")
install.packages("doMC")
install.packages("doParallel")
install.packages("factoextra")
install.packages("gbm")
install.packages("ggcorrplot")
install.packages("ggpubr")
install.packages("grid")
install.packages("kohonen")
install.packages("parallel")
install.packages("pheatmap")
install.packages("plot3D")
install.packages("pROC")
install.packages("RColorBrewer")
install.packages("readr")
install.packages("Rtsne")
install.packages("shinyBS")
install.packages("shinyjs")
install.packages("svglite")

source("https://bioconductor.org/biocLite.R")
biocLite("pcaMethods")
biocLite("BiocParallel")
biocLite("preprocessCore")
```

## 4. Install HTPmod ShinyApp
Suppose the `site_dir` is under `/srv/shiny-server`. Type the following commands to install HTPmod ShinyApp
```
cd /srv/shiny-server
sudo git clone https://github.com/htpmod/HTPmod-shinyApp.git
sudo mv HTPmod-shinyApp/* . && sudo rm -rf HTPmod-shinyApp/
sudo mkdir -p htpdvis/tmp predmod/tmp
sudo chmod -R 777 htpdvis/tmp predmod/tmp
```
Edit the `global.R` file under `growmod`, `htpdvis`, `HTPmod` and `predmod` and change the variable `APP_BASE` to the base URL of your Shiny apps, e.g., `http://localhost:3838/`. 

Now, you can try the HTPmod ShinyApp with [http://localhost:3838/HTPmod](http://localhost:3838/HTPmod)


