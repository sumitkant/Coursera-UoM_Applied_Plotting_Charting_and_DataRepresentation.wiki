**A heuristic** is a process or rule that is meant to guide you in decision making. Is by definition not known to be optimal or perfect, but to be practical in nature. Heuristics are meant to be followed until you've a reason to deviate from them.

# 1. Data-Ink Ratio
Tufte defines data-ink as the non-erasable core of a graphic. The non-redundant ink arranged in response to variation in the numbers represented. It is the **amount of data-ink divided by the total ink required to print the graphic**. 

## 1.1 Improving Data-Ink Ratio
An example was presented by Dark-Horse Analytics.

![Original](https://github.com/sumitkant/UoM_C2_Applied_Plotting_Charting_DataRep/blob/master/Data%20Ink%20Ratio/1.PNG)

### i. Remove Backgrounds

![Original](https://github.com/sumitkant/UoM_C2_Applied_Plotting_Charting_DataRep/blob/master/Data%20Ink%20Ratio/2.PNG)

### ii. Remove Redundant Labels

![Original](https://github.com/sumitkant/UoM_C2_Applied_Plotting_Charting_DataRep/blob/master/Data%20Ink%20Ratio/3.PNG)

### iii. Remove borders

![Original](https://github.com/sumitkant/UoM_C2_Applied_Plotting_Charting_DataRep/blob/master/Data%20Ink%20Ratio/4.PNG)

### iv. Reduce Colors
Color is a tricky item to include in charts and graphs. When trying to engage with persons who might be color vision deficient or color blind, it is best practice to replace coloration with patterns, sometimes called hatching in graphics.

![Original](https://github.com/sumitkant/UoM_C2_Applied_Plotting_Charting_DataRep/blob/master/Data%20Ink%20Ratio/5.PNG)

### v. Remove Special effects
Three-dimensional bars, drop shadows and bolding throughout can go as well, since these don't add extra value

![Original](https://github.com/sumitkant/UoM_C2_Applied_Plotting_Charting_DataRep/blob/master/Data%20Ink%20Ratio/8.PNG)

### vi. Lighten Labels
Grids can be valuable, but they're often just a distraction. In order to exactly determine the difference between two categories it is best to add markers on the graph instead of using gridlines. 

![Original](https://github.com/sumitkant/UoM_C2_Applied_Plotting_Charting_DataRep/blob/master/Data%20Ink%20Ratio/6.PNG)

### vii. Direct Labels

![Original](https://github.com/sumitkant/UoM_C2_Applied_Plotting_Charting_DataRep/blob/master/Data%20Ink%20Ratio/7.PNG)

# 2. Chart Junk
There are three kinds of chart junk

### i. Unintended Optical Art
For instance, excessive shading or patterning of chart features, such as shown in this economics graphic which Tufte shares in his book, The Visual Display of Quantitative Information.

![Unintended Optical Art](https://github.com/sumitkant/UoM_C2_Applied_Plotting_Charting_DataRep/blob/master/Week%201/Chart%20Jnk/unintended%20optical%20art.PNG)

The patterns make the human eye jump and cause visual fatigue. These phenomenon are called moiré patterns.

### ii.The Grid
Tufte suggested the grid is both unnecessary as data ink, but also causes competition with the actual data being shared. Thinning, removing, or desaturating grid lines makes it easier to see the data. Direct labeling of data is another great way to reduce this form of chartjunk. 

### iii. The Duck
This refers to non-data creative graphics, whether they be line art or photographs and they're inclusion in the chart. 

![Diamonds were a girls best friend](https://github.com/sumitkant/UoM_C2_Applied_Plotting_Charting_DataRep/blob/master/Week%201/Chart%20Jnk/Duck.PNG)

This showed up in a Times Magazine in 1982 and designed by Nigel Holmes. This graphic shows the trend of the price of diamonds from 1978 to 1982, and while the dollar amounts are easily forgotten, it's easy to remember that the trend have a spike because of the shape of the woman's leg. 

## Is the 'duck' heuristic more memorable?

A user design study was conducted on 24 subjects and were shown either Holmes' Graphics and high data ink ratio graphics. The subjects were asked to describe and summarize the charts with a series of guided questions. This was followed with a recall test, both conducted immediately, as well as a second test two to three weeks later. And Eye tracking was done to determine where the subjects was paying attention when they looked at these charts.

### Findings
While there was no recall difference when tested immediately, recall after two to three weeks was significantly better for the Holmes Charts, which showed the duck chartjunk. Further subjects indicated subjectively that the Holmes Charts were more enjoyable, more attractive, easier to remember, and easier to remember details of. And they felt it was faster to describe and remember the Holmes Charts. The non-embellished designs didn't perform better than any of the Holmes designs did. 

# 3. Spark Lines
Tufte argued that a small graph, say a time series line graph, could convey so much more information quickly that it would be invaluable to readers. He called these items spark lines and referred to them as _data words_. An intriguing way to bridge the gap between text and figures. Sparklines are used for data where trends or distribution characteristics are important. 

# 4. Lie factor
Lie factor is the size of an effect shown in the graphic divided by the size of the effect actually in the data. It's often done unconsciously, to try and help tell a narrative, however, it's misleading to the observers. For example,

![Lie Factor barrel](https://github.com/sumitkant/UoM_C2_Applied_Plotting_Charting_DataRep/blob/master/Week%201/lie%20factor.PNG)

Various barrels of oil are shown, showing the price of oil over six years. But it's unclear to the viewer what the size of one barrel means in relation to the others, in part because there's an element of perspective here. Are the barrels different sizes, or do they just appear to be so because some are in front of the others? Is it the volume of the barrel that represents the growth of the cost, or the height of the barrel? 
