# CS5590 APS -Deep Learning Programming

## LAB ASSIGNMENT-4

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
* ### Convulutional Neural Networks:
These are the neural networks that have learn able weights and bias. This model can be used for both text classification and image classification purposes. It can take 3D input volume as an input and generates 3D volume as an output. There are four phases in this procedure they are: Convolution, ReLU, Pooling and Fully connected network.
* ### Recurrent Neural Networks: 
It is very hard for the humans to sign directly from the second sentence, what they do is they go from starting and they will sing from that word. For that reason recurrent neural networks has been introduced. The main use of this is if we give some part of the sentence the model will output the remaining part of the data available in the file. 

2. ## Objectives

The Objectives in this lab assignment are:

* Implement CNN model with the new data set.
* Implement RNN model with the new dataset.
* Compare results between them and suggest among those.
* Implement CNN for image classification with CIFAR-10 dataset.


3. ## Data Sets

* For text classification using CNN and RNN, we are using the positives and negatives of using the social networking.
* For image classification using CNN, we are using the CIFAR-10 dataset and displaying the results.


4. ## Approaches

### Approaches for CNN:

Initializing the Hyper parameters.

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/1.png)

Loading data

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/2.png)

Training data

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/3.png)

Output Directory

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/4.png)

Output screenshots

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/5.png)

Tensor board graphs

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/6.png)

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/7.png)

### Approaches for RNN:

Loading parameters/ Hyper parameters to the input

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/8.png)

Parameters to the data

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/9.png)

Train the model

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/10.png)

Passing variables to RNN model:

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/11.png)

Output screenshots:

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/12.png)

Tensor board screenshots:

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/13.png)

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/14.png)

### Approaches for CNN Image Classification:

Downloading CIFAR data and initializing the parameters:

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/15.png)

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/16.png)

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/17.png)

Loading the data to the variables:

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/18.png)

Train the data:

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/19.png)

Output screenshots:

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/20.png)

Tensor Board Graphs:

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/21.png)


5. ## Conclusion

When compared text analysis with RNN and CNN, CNN gives the better results. CNN text classification is more accurate than the RNN because RNN can be used for the sequential data for more accurate results. CNN is used for sentimental data weather to find negative and positive words and featuring among them.


* Results for CNN:

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/22.png)

* Results for RNN:

![](https://github.com/vp5dt/ICP_Assignment_python/blob/master/LAB4/Documentation/23.png)

6. ## References

* https://github.com/Hvass-Labs/TensorFlow-Tutorials/blob/master/cifar10.py 
* https://github.com/jiegzhan/multi-class-text-classification-cnn-rnn 
* https://github.com/dennybritz/cnn-text-classification-tf 
* https://www.quora.com/What-is-the-difference-between-CNN-and-RNN 


