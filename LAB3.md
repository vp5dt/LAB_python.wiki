# CS5590 APS -Deep Learning Programming

## LAB ASSIGNMENT-3

### Team Member 1:

Name: Kranthi Kumar Gangineni

Mail Id: kgh68@mail.umkc.edu

Class Id : 7

Contribution: 50%

### Team Member 2:

Name : Venkata Bhavesh Reddy Polareddy

Mail Id: vp5dt@mail.umkc.edu

Class Id : 26

Contribution: 50%

1. ## Introduction
* ### Logistic Regression:
It’s the statistical model used in Machine learning where we have only two types of data or outcomes. Some of the examples like Gender(Male/Female), Validation(True/False), Binary (0/1) and so on. Then we can make some predictions using this Logistic Regression.
* ### Word Embedding: 
It is a technique where we map the words based on their vocabulary to the corresponding vectors. Then Word embeddings will map words with the related words and display them in the single cluster. Some of the mappings such as King and Queen, Man and Woman, Boys and Girls etc.,

2. ## Objectives
We should Accomplish the following tasks on the Logistic Regression and Word Embedding programs:
1. Change the data set which was not used before.
1. Then Display the graph on the Tensor Board.
1. Then Change the Hyper Parameters and compare the result.

3. ## Data Sets

### * Data Set in Logistic Regression

We are using Breast cancer dataset taken from the Sklearn library where it has 569 Rows and 30 columns.

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/1.png)

### * Data Set in Word Embedding

Here we are using the enwik8.zip dataset taken from the http://mattmahoney.net/dc/textdata.html.

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/2.png)

4. ## Approaches

### Approaches for Logistic Regression:

1. Here Firstly, we are loading the breast cancer dataset.
1. Later we are reshaping the array into the matrix using numpy.
1. We are using the placeholders to use the data later at runtime.
1. Then we are calculating the predicted value of y using the formulae wX+b.
1. We are passing this value to the sigmoid function to calculate the Logistic Regression.
1. Then calculate the loss using mean function.
1. With the help of tensor board session variables, we are displaying the graph on the tensor board.
1. Then we are calculating the accuracy by calculating the difference between the prediction and target value.

### Code for Logistic Regression:

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/3.png)

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/4.png)

### OUTPUT:

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/5.png)

### Graph on Tensor board:

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/6.png)

### Changing Hyper Parameters:

### CASE-1:Learning Rate= 0.0001 results:

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/7.png)

### Case-2: Learning Rate= 0.00001 results:

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/8.png)

### Case-3: Learning Rate= 0.1,0.01,0.001 results:

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/9.png)

### Approaches for Word Embedding:

1. Firstly, we are loading the enwik8.zip data set
1. Then we are fetching the words from the URL
1. Based on the vocabulary size we are creating the count of words
1. We generate the batch based on the batch_size, num_skip and skip_window
1. We are loading the input data using the place holders
1. We are initializing the hyper parameter variables
1. Calculate the loss using the reduced mean function
1. With the help of the tensor flow session we are calculating the average loss for every 100 steps of 500 steps.
1. Later we are plotting the graph using the sklearn.manifold.
1. Then display the graph on the tensor board
1. Finally, Change the parameters and compare the results.

### Code snippets for word embedding:

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/10.png)

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/11.png)

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/12.png)

### Output Screenshots:

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/13.png)

### Graph on Tensor Board:

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/14.png)

### Changing Hyper Parameters:

### Case-1: Learning rate=0.01, num_steps=500, embedding_size=150, valid_size=16

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/15.png)

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/16.png)

### Case-2: Learning rate=0.05, num_steps=500, embedding_size=150, valid_size=16

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/17.png)

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/18.png)

### Case-3: Learning rate=0.5, num_steps=500, embedding_size=150, valid_size=16

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/19.png)

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/20.png)

### Case-4: Learning rate=0.01, num_steps=900, embedding_size=150, valid_size=16

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/21.png)

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/22.png)

### Case-5: Learning rate=0.01, num_steps=500, embedding_size=150, valid_size=64

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/23.png)

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/24.png)

### Case-6: Learning rate=0.01, num_steps=500, embedding_size=300, valid_size=16

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/25.png)

![1](https://github.com/vp5dt/LAB_python/blob/master/LAB3/Documentation/26.png)



5. ## Conclusion

**For Logistic Regression**, when we have the learning rate of 0.0001 then we are getting the accuracy of 87.6, it is the best case and later we had tried with the values of 0.00001 then we are getting the accuracy of 75.72 and finally for the values of 0.01, 0.05, 0.1, 0.5 the accuracy was 37.25.

**For Word Embedding**, if we increase the learning rate the Average loss has been gradually increasing. Suppose if the learning rate is 0.01 the average loss for 500 steps is 95 approx. and when we change the learning rate from 0.01 to 0.5 the average loss increased to 1296 approx. Later when we changed the number of steps the average loss was gradually reduced.  When we change the valid size from 16 to 64 there is not much difference we can see the little bit difference in the decimals. When we changed the embedded size from 150 to 300 then we can see the increase in the average loss.

6. ## References

* https://www.quora.com/What-is-word-embedding-in-deep-learning
* http://mattmahoney.net/dc/textdata.html
* http://mattmahoney.net/dc/enwik8.zip 
* https://github.com/Elhamkesh/Breast-Cancer-Scikitlearn 
