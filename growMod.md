## Growth Modeling 
1. Go to the [main page](http://www.epiplant.hu-berlin.de/shiny/app/HTPmod/) of the app. Click to `Launch` bottom to enter the `growMod` module. 

   <img src="https://github.com/htpmod/HTPmod-shinyApp/wiki/images/module1.png" alt="Growth Modeling">

2. The navigation. 

   <img src="https://github.com/htpmod/HTPmod-shinyApp/wiki/images/module1-nav.png" alt="Navigation">

   You can either upload your own data or use the example data. The input data file is asked to contain at least four columns. The first three columns should be with the fixed field names of "plant", "group", "day". The rest columns can be with arbitrary field names and will be considered as potential growth traits (if they are numeric). You can select one trait from the popmenu for growth modeling. 

   Currently, there are two types of growth models, either `Normal` (default) or `Stressed`. Each type include several implemented growth models. You can select some of these models (default is all) in the analysis. 

   The app will try to check if there are enough data points for modeling. Users can define the minimum required data points in the slider menu. 

3. You will see the loaded data in the tab of "My Data". 

   <img src="https://github.com/htpmod/HTPmod-shinyApp/wiki/images/growmod1.png" width="100%">

4. Growth modeling at plant level
   
   <img src="https://github.com/htpmod/HTPmod-shinyApp/wiki/images/growmod2.png" width="100%">

   The input data will be summarized at **plant** level in the left table. Each row represents one plant. Select the row and the growth modeling for the selected **plant** will be performed on the fly (in the right plot). 

5. Growth modeling at group level

   <img src="https://github.com/htpmod/HTPmod-shinyApp/wiki/images/growmod3.png" width="100%">

   The input data will be summarized at **group** level in the left table. Each row represents one plant. Select the row and the growth modeling for the selected **group** will be performed on the fly (in the right plot). 

6. Model performance

   <img src="https://github.com/htpmod/HTPmod-shinyApp/wiki/images/growmod4.png" width="100%">

   By clicking the left slider menu, the model performance will be evaluated for the selected plant. The overall performance for all the plants will be evaluated by clicking the "Start" bottom on the right panel. 

