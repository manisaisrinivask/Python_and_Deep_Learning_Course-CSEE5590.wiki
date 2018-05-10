# Welcome to the Python_and_Deep_Learning_Course-CSEE5590 Deep Learning Part Lab-3 submission
                                                                             By: Mani Sai Srinivas, Kandukuri
                                                                             Class-id: 20

## Objective
To take a data set and do text classification on three models: RNN, LSTM, CNN and anaylzie and pick the best, the next best among those three. 

## Details
All of the code is commented for understanding. 
Code can be found [here](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/tree/master/dl%20lab3/Source)

## Configuration
I used Anaconda for this project
- Anaconda
- Python 3.6

## Approaches/Methods

- First we import the required functions and classes.
- Now we import the IMDB movie data set which consists of movie reviews. The data set have both positive and negative reviews. 
- We set the training parameters
- We define an embedding layer and proceed with it
- Now we apply CNN/RNN/LSTM based on the the model we require
- Now the model will be trained for 2 epochs as applying more may lead to over fitting
- 'Adam' which is an efficient optimization algorithm is used
- We calculate the performance based on accuracy
- We can determine the best one based on the accuracy.



## Dataset

We import the IMDB movie data set which consists of movie reviews. The data set have both positive and negative reviews, where training and test data are 25000 samples each.



## Code 

Here are the screenshots of the code:

CNN:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab3/Documentation/Images/cinp1.JPG)

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab3/Documentation/Images/cinp2.JPG)

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab3/Documentation/Images/cinp3.JPG)

RNN:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab3/Documentation/Images/rinp1.JPG)
![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab3/Documentation/Images/rinp2.JPG)

LSTM: 

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab3/Documentation/Images/linp1.JPG)
![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab3/Documentation/Images/linp2.JPG)



## Output:

The result is:

CNN output:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab3/Documentation/Images/cout.JPG)

LSTM output:
![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab3/Documentation/Images/lout.JPG)

RNN output:
![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/dl%20lab3/Documentation/Images/rout.JPG)

## Observation

Based on the observation, (that i took 2 epochs and imdb movie review data set) 
- I found that LSTM performed best whith accuracy of 87.98% in the 2nd epoch among three. 
- Next comes CNN
- RNN performed badly with accuracy of 56.72%


## References: 
https://stackoverflow.com/

https://www.tensorflow.org/