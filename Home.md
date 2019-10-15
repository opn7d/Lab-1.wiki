Lab #1

**Question 1**

Had to find the longest substring in a given input, this was fairly straightforward. All you have to do is return it.

![](https://i.ibb.co/chnCp9h/lab1-1-code-output.jpg)

**Question 2**

_Convert a list of tuples into a dictionary in sorted order_

This is how to convert a list into a dictionary with multiple values for one key. You could do this easily with the defaultdict() function, which could be five lines of code, but I wanted to try to do this manually without the python function. Here is the input as well as the given output for the example given in the document. You could change the list to anything and it would still do the same thing. If 'key' is found in the dictionary, add the current value to the list of values in the dictionary. If 'key' in not found, then add the key along with the value.

![input](https://i.ibb.co/djqxbw4/q2i.jpg)

![output](https://i.ibb.co/HqGk80y/q2o.jpg)

**Question 3**

_Create class/subclasses for an airline management system_

Very simple program, has Person, Flight, Employee, and Passenger classes. The Employee and Passenger are subclasses of Flight and Person. It's fairly simple to use, and if you wanted more functionality you could easily add lists to both employee and passenger to keep a compiled list of all passengers and employees for the given subject.

![classes](https://i.ibb.co/0ZMqz5G/q3c.jpg)

![subclasses](https://i.ibb.co/VgLcckK/q3c2.jpg)

![output](https://i.ibb.co/Q6DS9tW/q3o2.jpg)

**Question 4**

The fourth question is us fetching comparison of the clustering algorithms in scikit-learn. 

![](https://i.ibb.co/5Lw5DDJ/lab1-4-code.jpg)

![](https://i.ibb.co/TY08KD5/lab1-4-output-1.jpg)

![](https://i.ibb.co/8cJDn1F/lab1-4-output-3.jpg)

**Question 5**

Perform exploratory data analysis on the dataset and apply three classification algorithms on the chosen data set.

![](https://i.ibb.co/TqHXt86/lab1-5-code-1.jpg)

![](https://i.ibb.co/r51MBPc/lab1-5-output-confusion-matrix.jpg)

![](https://i.ibb.co/2gyjdmr/lab1-5-output-classification-report.jpg)

![](https://i.ibb.co/WKVY71x/lab1-5-output-accuracy-score.jpg)

![](https://i.ibb.co/TK2ftfq/lab1-5-code-2.jpg)

![](https://i.ibb.co/6RBwFgw/lab1-5-output-corr-matrix.jpg)

![](https://i.ibb.co/WGnr808/lab1-5-output-heatwave.jpg)

**Question 6**

_Apply K-means to dataset of your choice, evaluate silhouette score, and find the best K according to elbow method_

We used the glass dataset (from lesson 4, or https://www.kaggle.com/uciml/glass/downloads/glass-classification) to apply k-means and find the silhouette score. After looking at the elbow method model and trying various k, I determined that 4 was the best k clusters for the model. The silhouette score was around .47384. 

![input](https://i.ibb.co/smnrhJ6/q6i.jpg)

![elbow method](https://i.ibb.co/FghH4W1/q6m.jpg)

![silhouette score](https://i.ibb.co/bWfj3qZ/q6o.jpg)


**Question 7**

The images really explain what's happening, but we exhibit tokenization, lemmatization, trigrams, and returning concatenating results.

![](https://i.ibb.co/Mfq9FSh/lab1-7-code-2.jpg)

![](https://i.ibb.co/nMhXg7Z/lab1-7-output.jpg)

![](https://i.ibb.co/BfF8D5G/lab1-7-code-1.jpg)

**Question 8**

_Multiple Regression, evaluate R^2 as well as RMSE_

Used a dataset from Kaggle (https://www.kaggle.com/unsdsn/world-happiness), the 2015 World Happiness Report by the Sustainable Development Solutions Network. You can see the skew and the target skew as well as using the Happiness Score as the correlating factor. There are nulls for this data, but included in the code it can catch them and print them out from the data. You can see any underlying null factors if it would affect the data. The results for R^2 is approximately .99024, and the RSME is .00043.

![](https://i.ibb.co/nzKjKhc/q81.jpg)

![](https://i.ibb.co/2Sg8zqM/q82.jpg)

![](https://i.ibb.co/JBGkJ9k/q86.jpg)

![](https://i.ibb.co/kSrvHQK/q83.jpg)

![](https://i.ibb.co/cLf5g90/q84.jpg)

![](https://i.ibb.co/Tk3djKr/q85.jpg)