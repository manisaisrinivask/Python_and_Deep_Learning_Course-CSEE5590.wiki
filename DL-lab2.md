# Welcome to the Python_and_Deep_Learning_Course-CSEE5590 Deep Learning Part Lab-2 submission
                                                                             By: Mani Sai Srinivas, Kandukuri
                                                                             Class-id: 20

## Objective
To implement Text classification with CNN model 

## Details
All of the code is commented for understanding. 
Code can be found [here](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/tree/master/dl%20lab2/code)

## Configuration

- Python 3.6
- Pycharm
- Anaconda

## Approaches/Methods

For Training: It is expanded in the code

For prediction of CNN:
- First,load trained model and parameters
- Next,load data for prediction
- Then,labels.json was saved during training, and it has to be loaded during prediction
- Finally,compute the predictions


## Dataset

The data set can be found [here](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab2/code/consumer_complaints.csv.zip)


## Code 

Here are the screenshots of the code:


Multiple classes have been used here like Debt collection, Credit reporting, Customer login, Student Loan, Payday Loan and other financial services

- First we load sentences, labels, and training parameters
- Then we model hyper-parameters
- We pass training parameters 

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab2/documentation/images/imp1.JPG)

- We pad each sentence to the same length and map each word to an id
![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab2/documentation/images/inp2.JPG)

- We split the original dataset into train and test sets
- We shuffle the train set and split the train set into train and dev sets
- We save the labels into labels.json since predict.py needs it
![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab2/documentation/images/inp3.JPG)

-  build a graph and cnn object
-  One training step: train the model with one batch
-  One evaluation step: evaluate the model with one batch
![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab2/documentation/images/inp4.JPG)

- train the cnn model with x_train and y_train (batch by batch)
- evaluate the model with x_dev and y_dev (batch by batch
- Finally, we predict x_test (batch by batch)
![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab2/documentation/images/inp_5.JPG)


Output:

The result is:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab2/documentation/images/out1.JPG)

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab2/documentation/images/out2.JPG)

Tensor board:
![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab2/documentation/tesnorboard/tb1.JPG)


![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab2/documentation/tesnorboard/tb2.JPG)



## References: 
https://stackoverflow.com/

https://www.tensorflow.org/