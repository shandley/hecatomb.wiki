These are the _R_ packages that you will need to install to use _hecatomb_. Some are installable directly, and others will require [BioConductor](https://bioconductor.org/) that we will also install.

First, install the standard _R_ packages, including BioConductor:

```
install.packages(c("BiocManager", "data.table", "rstatix",  "tidylog", "tidyverse"), dependencies = TRUE)
```

**Descriptions:**

* [tidyverse](https://www.tidyverse.org): A standard to work with data in a _tidy_ way in R. Includes ggplot, dplyr and more.
* [tidylog](https://github.com/elbersb/tidylog): Provides additional details about your tidy operations in the RStudio console (optional but highly recommended).
* [rstatix](https://github.com/kassambara/rstatix): tidy statistics in R (also technically optional, but used extensively for statistical analysis of hecatomb data in our lab).


You should be able to import all of these:

```
library("data.table"); packageVersion("data.table")
library("forestmangr"); packageVersion("forestmangr") # for rounding all numeric columns
library("ggpubr"); packageVersion("ggpubr")
library("janitor"); packageVersion("janitor")
library("microbiome"); packageVersion("microbiome")
library("phyloseq"); packageVersion("phyloseq")
library("plotly"); packageVersion("plotly")
library("randomForest"); packageVersion("randomForest")
library("rstatix"); packageVersion("rstatix")
library("speedyseq"); packageVersion("speedyseq")
library("tidylog"); packageVersion("tidylog")
library("tidyverse"); packageVersion("tidyverse")
library("tximport"); packageVersion("tximport")
library("vegan"); packageVersion("vegan") # adonis
```

Optional Packages you may find useful for your analysis:

* [BiocManager](https://cran.r-project.org/web/packages/BiocManager/index.html): Allows access to Bioconductor Project packages.

