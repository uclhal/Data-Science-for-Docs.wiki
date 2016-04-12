This is [Edward Tufte](http://www.edwardtufte.com/tufte/), professor emeritus at Yale University, statistician and all-round godfather of data visualisation.

![](https://github.com/datascibc/course/blob/master/images/tufte.jpg)

We'll highlight some important dos and don'ts using a series of quotes from his classic *The Visual Display of Quantitative Information*, but here are his thoughts on our overall objective to start things off:

> "Excellence in statistical graphics consists of **complex ideas communicated with clarity, precision, and efficiency**"









As data storage gets ever-less expensive and sensors (ranging from sats probes to web analytics) become ever-more ubiquitous, we need to get good at *making large datasets coherent*. Here's a fantastic example from the [Wall Street Journal](http://graphics.wsj.com/infectious-diseases-and-vaccines/), which does just that.

![Each square shows number of cases per 100,000 people.](https://github.com/datascibc/course/blob/master/images/measles.png)



> "Offer a narrative quality, a story to tell about the data"

![](https://github.com/datascibc/course/blob/master/images/minard.png)













--------

> "Avoid distorting what the data have to say"

![](https://github.com/datascibc/course/blob/master/images/deceptive_scaling_1.jpg)

--------

![](https://github.com/datascibc/course/blob/master/images/deceptive_scaling_2.jpg)

--------



--------

> "Encourage the eye to compare different pieces of data"

![](https://github.com/datascibc/course/blob/master/images/crosshatch_disaster.png)

--------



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

- [CS109 - Exploratory Data Analysis](https://github.com/cs109/2015/blob/master/Lectures/03-EDA.pdf)
- [WTF Visualizations](http://viz.wtf/)
- [Battling Infectious Diseases in the 20th Century: The Impact of Vaccines](http://graphics.wsj.com/infectious-diseases-and-vaccines/)
- [Extreme Presentations - Chart Suggestions](http://extremepresentation.typepad.com/files/choosing-a-good-chart-09.pdf)