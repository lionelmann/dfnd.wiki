Measures of Spread are used to provide us an idea of how spread out our data are from one another. 

Common measures of spread include:

1. Range
2. Interquartile Range (IQR)
3. Standard Deviation
4. Variance

It is easiest to understand the spread of our data visually. The most common visual for quantitative data is called a Histogram.

In order to understand how Histograms are constructed, let's consider the following dataset. First, we need to bin our data. The number of values in each bin, determine the hit of each Histogram bar. For example: 

Image here

Note: In most cases, the software will choose our bins for us.

## The most common ways to measure the spread of our data

The most common way to measure the spread of our data is by looking at the **5 Number Summary** which gives values for calculating the **range** and **interquartile range**.

### Calculating the 5 Number Summary
The five number summary consists of 5 values:

1. Minimum: The smallest number in the dataset.
2. Q<sub>1</sub>: The value such that 25% of the data fall below.
3. Q<sub>2</sub>: The value such that 50% of the data fall below (**Median**)
4. Q<sub>3</sub>: The value such that 75% of the data fall below.
5. Maximum: The largest value in the dataset.

**Range**
The range is then calculated as the difference between the maximum and the minimum.

**IQR**
The interquartile range is calculated as the difference between Q<sub>3</sub> and Q<sub>1</sub>.

**Example: Finding the 5 Number Summary**

Consider we have the following dataset: 

5,8,3,2,1,3,10


The first thing we need to do to calculate our 5 Number Summary is to order our values.

1,2,3,3,5,8,10


Once ordered, the **MINIMUM** and **MAXIMUM** values are easy to identify. In this case:


**1**,2,3,3,5,8,**10**


The **MEDIAN** or **Q<sub>2</sub>** is the middle value in our dataset. In this case:

1,2,3,**3**,5,8,10

The remaining values to complete the 5 Number Summary are **Q<sub>1</sub>** and **Q<sub>3</sub>**. These values can be thought of as the medians of data on either side of **Q<sub>2</sub>**

1,**2**,3,3,5,**8**,10

NOTE: **Q<sub>2</sub>** was not in either set of data points to calculate **Q<sub>1</sub>** or **Q<sub>3</sub>**.

Our 5 Number Summary is thus:

1. Minimum: 1
2. **Q<sub>1</sub>**: 2
3. **Q<sub>2</sub>**: 3
4. **Q<sub>3</sub>**: 8
5. Maximum: 10

### Example: Even set of data values

5,8,3,2,1,3,10,105

Again, we first need to order the values

1,2,3,3,5,8,10,105

The min and max are 1 and 105,

To calculate the Median or **Q<sub>2</sub>** we need to calculate the **MEAN** of 3,5.

**Q<sub>2</sub>** = (3+5)/2 = 4

To calculate **Q<sub>1</sub>** and **Q<sub>3</sub>** we divide our dataset between the two value we used to find our median. 

For this dataset, the value of **Q<sub>1</sub>** will be

**Q<sub>1</sub>** = (2+3)/2 = 2.5

The value of **Q<sub>3</sub>** will be

**Q<sub>3</sub>** = (8+10)/2 = 9

Once we've calculated the values of the 5 Number Summary, finding the **Range** and **IQR** is easy.

The range is calculated as the **MAXIMUM** - **MINIMUM**.

Range = 10 - 1 = **9**

The IQR is calculated as **Q<sub>3</sub>** - **Q<sub>1</sub>**.

IQR = 8 - 2 = **6**

### Standard Deviation and Variance
Most times you don't want to always have to calculate the 5 Number Summary. The most common way to measure the spread from a single value is with the **Standard Deviation** or **Variance**. 

The **standard deviation** is one of the most common measures for talking about the spread of data. It is defined as **the average distance of each observation from the mean**. The standard deviation on average, tells us how much each point varies from the mean of the points.





