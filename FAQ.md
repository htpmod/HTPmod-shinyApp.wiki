### Installation: how do I install a local version?
Please see [this link](https://github.com/htpmod/HTPmod-shinyApp/wiki/Installation-Instructions). 

### Extensibility: how to add my own prediction models in the app? 
In the `growMod` module, all the growth models are implemented in a separated file "[growth.models.v2.R](https://github.com/htpmod/HTPmod-shinyApp/blob/master/growmod/code/growth.models.v2.R)" under the `code` directory. Each model is implemented as a R _function_. For example, Logistic model is defined in the `logistic.model` function. User can define their own model in the following manner: 
```
mygrowth.model <- function(data.y, data.time, pred.time=NULL, col="#F39800", lty=5, ...){
    model.formula <- ...
    ...
    prediction <- ... 
    list(model=model.formula, para=list(RMSRE=RMSRE, R=R, R2=R2), 
             prediction=prediction, other.values, 
             legend=legend, color=col, lty=lty, name="Model name")
}
```
where `data.time` defines time points to measure growth data, `data.y` is the growth values at the corresponding time points, and `pred.time` is used to predict growth at new time points. The parameters `col` and `lty` are used for plotting purpose. The . The growth function returns a _list_ object. The key in the function is to defined the "model.formula". Users can check the examples models for more details. 

After defining their own model, users may need to include it in the `model.list` and `models` variables (in the "growth.models.v2.R" file). The current implementation is: 
```
model.list <- list(
    exponential = exponential.model, 
    monomolecular = monomolecular.model, 
    logistic = logistic.model, 
    gompetz = gompetz.model, 
    weibull = weibull.model, 
    linear = linear.model,
    quadratic = quadratic.model,
    bellshape1 = bellshape1.model, 
    bellshape2 = bellshape2.model, 
    bellshape3 = bellshape3.model
)

models <-
    data.frame(
        category = c(rep("normal", 6), rep("stressed", 5)),
        id = c(
            "weibull",
            "logistic",
            "gompetz",
            "monomolecular",
            "exponential",
            "linear",
            "quadratic",
            "bellshape1",
            "bellshape2",
            "bellshape3",
            "linear"
        ),
        name = c(
            "Weibull",
            "Logistic",
            "Gompetz",
            "Monomolecular",
            "Exponential",
            "Linear",
            "Quadratic",
            "Bellshape 1",
            "Bellshape 2",
            "Bellshape 3",
            "Linear"
        ),
        stringsAsFactors = F
    )

```


### Parallelization: how to customize multi-threaded analyses on personal computers or servers? 
In default, the HTPmod app supports multi-threaded analyses if applicable. The default number of threads used in the parallel analysis is defined as `max(2, sqrt(N))`, where `N` is the number of cores for the computer. Namely, the default implementation is shown as below: 

```
## defined in "global.R"
workers <- max(2, trunc(sqrt(detectCores()))) 

## defined in "server.R"
options(shiny.maxRequestSize = 10 * 1024 ^ 2) # max file size, 10Mb
if(!exists("workers")){
    workers <- 2
}
param <- MulticoreParam(workers=workers, stop.on.error=F, timeout=432000)

```
Users may change the variable `workers` in the "global.R" file to increase the computing power. The variable `param` defines parameters necessary for running a job in a multi-core environment. 

To run the HTPmod app in _ad hoc_ cluster in multiple machines or in clusters with schedulers, users can refer to the [BiocParallel documentation](https://bioconductor.org/packages/release/bioc/vignettes/BiocParallel/inst/doc/Introduction_To_BiocParallel.pdf) for more details on how to define the `param` variable in their computers or servers. 

### 
