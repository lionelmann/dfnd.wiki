# Data Types

## Quantitative and Categorical

### Categorical

Categorical are used to **label a group or set of items** (like dog breeds - Collies, Labs, Poodles, etc.).

### Categorical Ordinal vs. Categorical Nominal
We can divide Categorical datatypes into two subsets: Ordinal and Nominal

1. **Ordinal** data take on a ranked ordering (like a ranked interaction on a scale from Very Poor to Very Good with the dogs).

2. **Nominal** data do not have an order or ranking (like the breeds of the dog).

### Quantitative

Quantitative data takes on **numeric values** that allow us to perform mathematical operations (like the number of dogs).

### Quantitative Continuous vs. Quantitative Discrete
We can divide Quantitative datatypes into two subsets: Continuous and Discrete

We can think of quantitative data as being either _continuous_ or _discrete_.

1. **Continuous** data can be split into smaller and smaller units, and still a smaller unit exists. An example of this is the age of the dog - we can measure the units of the age in years, months, days, hours, seconds, but there are still smaller units that could be associated with the age.

2. **Discrete** data only takes on countable values. The number of dogs we interact with is an example of a discrete data type.

## Quantitative Vs. Categorical
Some of these can be a bit tricky - notice even though zip codes are a number, they aren’t really a quantitative variable. If we add two zip codes together, we do not obtain any useful information from this new value. Therefore, this is a categorical variable.

Height, Age, the Number of Pages in a Book and Annual Income all take on values that we can add, subtract and perform other operations with to gain useful insight. Hence, these are quantitative.

Gender, Letter Grade, Breakfast Type, Marital Status, and Zip Code can be thought of as labels for a group of items or individuals. Hence, these are categorical.

## Continuous (broken down and can have decimals) Vs. Discrete (just one number, no decimals)

To consider if we have continuous or discrete data, we should see if we can split our data into smaller and smaller units. Consider time - we could measure an event in years, months, days, hours, minutes, or seconds, and even at seconds we know there are smaller units we could measure time in. Therefore, we know this data type is continuous. Height, age, and income are all examples of continuous data. Alternatively, the number of pages in a book, dogs I count outside a coffee shop, or trees in a yard are discrete data. We would not want to split our dogs in half.

## Ordinal Vs. Nominal
In looking at categorical variables, we found Gender, Marital Status, Zip Code and your Breakfast items are nominal variables where there is no order ranking associated with this type of data. Whether you ate cereal, toast, eggs, or only coffee for breakfast; **there is no rank ordering** associated with your breakfast.

Alternatively, the Letter Grade or Survey Ratings **have a rank ordering** associated with it, as ordinal data. If you receive an A, this is higher than an A-. An A- is ranked higher than a B+, and so on... Ordinal variables frequently occur on rating scales from very poor to very good.

# Four Aspects for Quantitative Data

## Analyzing Quantitative Data

There are **four main aspects to analyzing Quantitative data**.

1. Measures of Center
2. Measures of Spread
3. The Shape of the data.
4. Outliers

### Analyzing Categorical Data
Analyzing categorical data has fewer parts to consider. Categorical data is analyzed usually be looking at the counts or proportion of individuals that fall into each group. For example, if we were looking at the breeds of the dogs, we would care about how many dogs are of each breed, or what proportion of dogs are of each breed type.

## Measures of Center
There are three measures of center:
1. Mean (Average)
2. Median (Centre)
3. Mode (Frequency)

## The Mean
The mean is often called the **average** or the **expected value** in mathematics. We calculate the mean by adding all of our values together and dividing by the number of values in our dataset.

## The Median
The median splits our data so that 50% of our values are lower and 50% are higher.

### Median for Odd Values
If we have an odd number of observations, the median is simply the number in the direct middle. For example, if we have 7 observations, the median is the fourth value when our numbers are ordered from smallest to largest. If we have 9 observations, the median is the fifth value.

### Median for Even Values
If we have an even number of observations, the median is the average of the two values in the middle. For example, if we have 8 observations, we average the fourth and fifth values together when our numbers are ordered from smallest to largest.

In order to compute the median we **MUST** sort our values first.

Whether we use the mean or median to describe a dataset is largely dependent on the shape of our dataset and if there are any outliers. 

## The Mode
The mode is the most frequently observed value in our dataset.

There might be multiple modes for a particular dataset, or no mode at all.

### No Mode
If all observations in our dataset are observed with the same frequency, there is no mode. If we have the dataset:

1, 1, 2, 2, 3, 3, 4, 4

There is no mode, because all observations occur the same number of times.

### Many Modes
If two (or more) numbers share the maximum value, then there is more than one mode. If we have the dataset:

1, 2, 3, 3, 3, 4, 5, 6, 6, 6, 7, 8, 9

There are two modes 3 and 6, because these values share the maximum frequencies at 3 times, while all other values only appear once.