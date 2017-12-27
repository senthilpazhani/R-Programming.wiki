`Data Analytics` helps organizations harness their data and use it to identify new opportunities.

1. Cost Reduction
2. Better Marketing and Product Analysis
3. Organization Analysis
4. Faster, better decision making

## Business Analytics
Business Analytics examines large and different types of data to uncover hidden patterns, correlations and other insights.

> **Data** -> **Analytics** -> **Decisions**

`Analytics` is not the complete solution as such, and helps to understand how you are exactly doing at the moment with respect to what you have already tried out as well. Once you have established the path to move ahead it comes quite easy to make a `decision` on which path you want to go follow and which path will take you for the betterment of your organization.
This results of this `analysis` may not be always understandable by someone who is not from analytical background. And at times become a hindrance, you cant expect the people always understand the `raw data` that you providing them after `analytics`. So overcome this challenge, we have the concept of `Data Visualization`.

## Data Visualization
`Data Visualization` allows us `visual access` to huge amounts of data (that you have generated after analysis) in easily digestible visuals. Visual images and visual graphics move better than raw data as such. It is always easy to understand a piechart or barchart when comparing to the raw numbers that you would be providing me. Well designed data graphics are usually the simplest and at the same time, the most powerful.

### How to achieve Data Visualization?
There are some major players in the market: 
R, Python, Qlik View, Power BI, Spark, tableau, fusioncharts, highcharts, datawrapper
> ![Reporting](https://www.google.co.in/url?sa=i&rct=j&q=&esrc=s&source=imgres&cd=&ved=0ahUKEwiSieGb47TXAhUU2o8KHT6fBWQQjRwIBw&url=http%3A%2F%2Fwww.clearpeaks.com%2Fblog%2Fbig-data%2Fbig-data-ecosystem-spark-and-tableau&psig=AOvVaw0RduqnsX9o8CyJgAynXl8O&ust=1510429692122385)

## Why R?
1. R is both `Programming Language and Statistical Language`. Apart from being used as a statistical language, it can  also be used a programming language for analytical purpose.
2. `Data Analysis` and `Visualization`. Apart from being one of the most dominant analytics tools, R also is one of the most popular tools used for `Data Visualization`.
3. Simple and easy to learn.
4. Free and Open source. R is an example of FLOSS (Fee/Libre and Open Source Software), which means one can freely distribute copies of this software, read it's source code, modify it, etc.

### Data Visualization in R
Data Visualization helps the organization unleash the power of their own valuable assets, their `Data` and their `People`.
In respect of Data Visualization in R, you can create 6 different kind of plots with the data that you have.

1. Pie Chart
2. Bar Chart
3. Box Plot
4. Histogram
5. Line Graph
6. Scatter Plot

### Pie Chart
Pie Charts are best to use when you are trying to compare parts of a whole.

     `vtr = c(14, 28, 11, 30, 17)`
     `name <- c("RnD","Sales","Marketing","Support","Finance")`
     `pie(vtr,name, col = rainbow(length(vtr)))`

### Bar Chart
Bar Graphs are used to compare things between different groups or to track changes over time.

     `vtr = c(14, 28, 11, 30, 17)`
     `barplot(vtr)`

### BoxPlot
Box plots are used summarize data from multiple sources and display the results in a single graph.

     `boxplot(mpg ~ cyl, data = mtcars, xlab = "# of Cylinders", ylab = "Miles per Gallon", main = "Mileage Data", col=c("Red","Green","Blue"))`

### Histogram
Histograms are used to plot the frequency of score occurrences in a continuous data set that has been divided into classes, called `bins`.

     `vtr1 = c(12,44,6,88,2,34,66,8,44,25,75)`
     `hist(vtr1, col="blue",border="yellow")`

### Line Graph
Line Graphs are used to track changes over short and long periods of time.

     `vtr1 = c(12,44,6,88,2,34,66,8,44,25,75)`
     `plot(vtr1, type ="o")`
     `plot(vtr1, type ="l")`

### Scatter Plot
Scatter Plots show how much one variable is affected by other.

     `vtr1 = c(12,44,6,88,2,34,66,8,44,25,75)`
     `vtr2 = c(34,66,8,44,25,75,12,44,6,88,2)`
     `plot(vtr1,vtr2)`


