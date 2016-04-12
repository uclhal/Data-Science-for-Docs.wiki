![](https://github.com/datascibc/course/blob/master/images/tufte.jpg)

> "Excellence in statistical graphics consists of **complex ideas communicated with clarity, precision, and efficiency**"

--------

> "Avoid distorting what the data have to say"

![](https://github.com/datascibc/course/blob/master/images/deceptive_scaling_1.jpg)

--------

![](https://github.com/datascibc/course/blob/master/images/deceptive_scaling_2.jpg)

--------

> "Make large datasets coherent"

![](https://github.com/datascibc/course/blob/master/images/measles.png)

--------

> "Encourage the eye to compare different pieces of data"

![](https://github.com/datascibc/course/blob/master/images/crosshatch_disaster.png)

--------

> "Offer a narrative quality, a story to tell about the data"

![](https://github.com/datascibc/course/blob/master/images/minard.png)

--------

> "Induce the viewer to **think about the substance** rather than something else"

![](https://github.com/datascibc/course/blob/master/images/triangle_confusion.png)

--------

> "Avoid content-free decoration, including chartjunk"

![](https://github.com/datascibc/course/blob/master/images/better_plots.gif)

--------

> "Display an **accessible** complexity of detail"

![](https://github.com/datascibc/course/blob/master/images/3d_confusion_2.jpg)

--------

> Pie charts: "low data density and failure to order numbers along a visual dimension"

![](https://github.com/datascibc/course/blob/master/images/piechart_horror_2.png)

--------

![](https://github.com/datascibc/course/blob/master/images/piechart_horror_3.png)

--------

![](https://github.com/datascibc/course/blob/master/images/which_chart.png)

--------

# Our aim

TODO: Insert image of finished chart communicating something meaningful about the data

--------

We can make plots just using 'base' R (i.e. without using any extra libraries), but it's easier to make prettier, more-complex plots using the [ggplot2](http://ggplot2.org/) package. If you haven't installed ggplot2 already, let's do it now:

    install.packages("ggplot2")

As with any R package, we now need to load it before we can start using it, like so:

    library(ggplot2)

Note that, unlike when using *install.packages*, you don't need to use quotation marks around the package name when using *library*.

--------

# References

- [Edward Tufte - The Visual Display of Quantitative Information](http://www.edwardtufte.com/tufte/)
- [CS109 - Exploratory Data Analysis](https://github.com/cs109/2015/blob/master/Lectures/03-EDA.pdf)
- [WTF Visualizations](http://viz.wtf/)
- [Battling Infectious Diseases in the 20th Century: The Impact of Vaccines](http://graphics.wsj.com/infectious-diseases-and-vaccines/)
- [Extreme Presentations - Chart Suggestions](http://extremepresentation.typepad.com/files/choosing-a-good-chart-09.pdf)