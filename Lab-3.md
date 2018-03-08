# Welcome to the Python_and_Deep_Learning_Course-CSEE5590 Lab-3 submission
                                                                             By: Mani Sai Srinivas, Kandukuri
                                                                             Class-id: 20

## Objective

This lab consists applying some Machine Learning Algorithms to datasets and check on their performance. Also summarizing text using Natural Language Processing is done.

The first and second problems were done in spyder and the third on Jupyter notebook. 

The code for every problem can be found [here](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/tree/master/lab-3/Code)

All of the code is commented for understanding. 

## Configuration

- Python 2.7
- Python 3(for 3rd problem because of encoding problem in Python 2)
- Jupyter Notebook
- spyder (ver: 3.2.4)

## Task-1
Pick any dataset from the dataset sheet in class sheet and make one prediction model using 
your imagination with Linear Discriminant Analysis.

The dataset can be found [here](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Code/LDA/Wine.csv) . There is a wine shop owner who classified customers into 2 segments. He has total 23 types of wines. He knows the composition of these wines too. He wants to know if a customer comes what can be recommended to him and also wants us to cluster them. We have training data where we train the algorithm and we apply algorithm on test data( I took 20% as train data). We also predict the values and we find that the predicted values and the actual output is same.

Here is the screenshot of the code:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/inp1.JPG)

Code Snippet:
        # LDA
        
        # Importing the libraries
        import numpy as np
        import matplotlib.pyplot as plt
        import pandas as pd
        
        # Importing the dataset
        dataset = pd.read_csv('Wine.csv')
        X = dataset.iloc[:, :3].values
        y = dataset.iloc[:, 3].values
        
        # Splitting the dataset into the Training set and Test set
        from sklearn.model_selection import train_test_split
        X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2, random_state = 0)
        
        # Feature Scaling
        from sklearn.preprocessing import StandardScaler
        sc = StandardScaler()
        X_train = sc.fit_transform(X_train)
        X_test = sc.transform(X_test)
        
        # Applying LDA
        from sklearn.discriminant_analysis import LinearDiscriminantAnalysis as LDA
        lda = LDA(n_components = 2)
        X_train = lda.fit_transform(X_train, y_train)
        X_test = lda.transform(X_test)
        
        # Fitting Logistic Regression to the Training set
        from sklearn.linear_model import LogisticRegression
        classifier = LogisticRegression(random_state = 0)
        classifier.fit(X_train, y_train)
        
        # Predicting the Test set results
        y_pred = classifier.predict(X_test)
        


Output:

We can see the output executed and the tested and predicted values were same. So it means we got 100% correct prediction.
![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/out1_2.JPG)
![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/out_new.JPG)

We can wee that y_test and y_pred are same which means our model is working correctly.

Difference between logistic regression and Linear Discriminant Analysis:

From the n independent variables of dataset, LDA extracts p<=n new independent
variables that separate the most the classes if dependent variables. LDA isa supervised model.
While  LR  had no assumption  on  the  distribution  of  the  explanatory  data,  LDA  is  normally  distributed  explanatory  variables.  So, LDA has better  results  in  the  case  when  the  normality  assumptions  are fulfilled. But LA is suited for all other situations. 


## Task-2
Implement Support Vector Machine classification

The data set taken is [here](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Code/SVM/Social_Network_Ads.csv)

This is a screenshot of the code:

This code is for linear kernel:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/inp2_linear.JPG)

-------------------------------

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/inp2_linear_2.JPG)

This code is for rbf kernel:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/inp2.JPG)

-----------------------------------

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/inp2_1.JPG)

Code Snippet:

        # Support Vector Machine (SVM)
        
        # Importing the libraries
        import numpy as np
        import matplotlib.pyplot as plt
        import pandas as pd
        
        # Importing the dataset
        dataset = pd.read_csv('Social_Network_Ads.csv')
        X = dataset.iloc[:, [2, 3]].values
        y = dataset.iloc[:, 4].values
        
        # Splitting the dataset into the Training set and Test set
        from sklearn.cross_validation import train_test_split
        X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.25, random_state = 0)
        
        # Feature Scaling
        from sklearn.preprocessing import StandardScaler
        sc = StandardScaler()
        X_train = sc.fit_transform(X_train)
        X_test = sc.transform(X_test)
        
        # Fitting SVM to the Training set
        from sklearn.svm import SVC
        classifier = SVC(kernel = 'rbf', random_state = 0)
        classifier.fit(X_train, y_train)
        
        # Predicting the Test set results
        y_pred = classifier.predict(X_test)
        
        # Visualising the Training set results
        from matplotlib.colors import ListedColormap
        X_set, y_set = X_train, y_train
        X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:, 0].max() + 1, step = 0.01),
                             np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step = 0.01))
        plt.contourf(X1, X2, classifier.predict(np.array([X1.ravel(), X2.ravel()]).T).reshape(X1.shape),
                     alpha = 0.75, cmap = ListedColormap(('red', 'green')))
        plt.xlim(X1.min(), X1.max())
        plt.ylim(X2.min(), X2.max())
        for i, j in enumerate(np.unique(y_set)):
            plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],
                        c = ListedColormap(('red', 'green'))(i), label = j)
        plt.title('SVM (Training set)')
        plt.xlabel('Age')
        plt.ylabel('Estimated Salary')
        plt.legend()
        plt.show()
        
        # Visualising the Test set results
        from matplotlib.colors import ListedColormap
        X_set, y_set = X_test, y_test
        X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:, 0].max() + 1, step = 0.01),
                             np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step = 0.01))
        plt.contourf(X1, X2, classifier.predict(np.array([X1.ravel(), X2.ravel()]).T).reshape(X1.shape),
                     alpha = 0.75, cmap = ListedColormap(('red', 'green')))
        plt.xlim(X1.min(), X1.max())
        plt.ylim(X2.min(), X2.max())
        for i, j in enumerate(np.unique(y_set)):
            plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],
                        c = ListedColormap(('red', 'green'))(i), label = j)
        plt.title('SVM (Test set)')
        plt.xlabel('Age')
        plt.ylabel('Estimated Salary')
        plt.legend()
        plt.show()


Output:

For linear kernel:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/out2_linear.JPG)

For RBF kernel:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/out2_rdf.JPG)

Explanation:

If we take linear kernel we see that a data set in the training set which was supposed to be in the green area was on the red area. Because it is a linear curve the maximum margin hyperplane is a straight line and tries to cover the maximum area but not all. But in rbf we can have a curved line we can see that every data point is correctly classified.
Using rbf is better for my data set. if the data set was around 200 items the difference could be correctly known.


## Task-3

Take an Input file. Use the simple approach below to summarize a text file

This was done on jupyter notebook using python 3.

Click [here](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Code/NLP/sample_file.txt) to go to the text file

Here is screenshot for the code:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/pr3_inp_1.JPG)
![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/inp3_2.JPG)

Code Snippet:

        # importing libraries
        import re, collections
        from nltk.tokenize import word_tokenize, wordpunct_tokenize, sent_tokenize
        from nltk.stem import SnowballStemmer, WordNetLemmatizer
        from nltk.tag import pos_tag
        import sys
        import nltk
        
        # Reading the Text file
        with open('sample_file.txt', 'r') as f:
            File_read = f.read()
        
        
        def tokens(text):
            # Get all words from the corpus
            return re.findall('[a-z]+', text.lower())
        
        
        Words = tokens(File_read)
        
        # Implementation of the Lemmatization
        lemmatizer = WordNetLemmatizer()
        LemmatizedWords = [lemmatizer.lemmatize(word) for word in Words]
        print (LemmatizedWords)
        
        print ("\n------------------------------------------------")
        
        # printing bi-grams
        bigrm = list(nltk.bigrams(Words))
        print("the bigrams are: ")
        print (bigrm)
        
        # Calculating the word frequency
        WordCount = collections.Counter(bigrm)
        
        Top5Words = WordCount.most_common(5)
        
        TopWords = [word for (word, freq) in Top5Words]
        
        print ('\n Top 5 bigrams with high frequency of occurrence: \n', str(TopWords))
        # Implementing the word and sentence tokenization to extract the words in a sentence
        
        Sentence = sent_tokenize(File_read)
        
        print ('\nThe Sentences in the File are: \n', Sentence)
        
        # Sentences with the Top5Words
        lst = []
        for s in Sentence:
            Words = tokens(s)
            bigrm = list(nltk.bigrams(Words))
            for b in bigrm:
                if str(b) in str(TopWords):
                    lst.append(s)
                    break
        print ("===============================================")
        print ("These are the sentences with top bigrams: ")
        print (lst)
        print("=====================")
        # Summary of the text
        print ("The summary is:")
        print(" ".join(lst))




Output:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/out3_1.JPG)
--------------------
![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/out_3_2.JPG)
-----------------------
![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/out_3_3.JPG)
--------------------
![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/out_3_4.JPG)

## Task-4

Report your views on the k nearest neighbor algorithm when we change the K how it will affect the accuracy. Provide a good justification about the changes of the accuracy when we change the amount of K.

Answer:

The k nearest neighbor algorithm does the following steps generally
- Choose the number of k neighbors
- Take the kth nearest neighbor of the new data point, according to some distance(say Euclidean distance)
- Among these k neighbors, count the number of data points in each category
- Assign the new data point to the category where you counted the most neighbors

Based on the above steps, we can see that if k is more then more comparisons are made to the new data point which will result in more accurate 
placing of the data points in the category. Suppose we have two categories and we need to place a data point(d) in any of these two categories.  if k in 1 then we are making only one comparison to the nearest node to d and we assign it vaguely to that category(say category 1). If k is large like 60 and if category 2 has 40 neighbors and category 1 has 20 neighbors then we need to put d in category 2 which is more correct than using k as 1. So, k as 1 is not a good idea.
k=5 is generraly taken for solving problems. When K is small we are restricting the region of a given prediction and forcing our classifier to be more blind to the overall distribution and has high variance. Larger values of K will have smoother decision boundaries and lower variance but increased bias.

The K in KNN is a hyperparameter that we must pick acc to the dataset. K is controlling the shape of the decision 
boundary.

## Limitations:
- The datasets which we took are around 20-40 in number but in actual world we will have thousands / millions of data points which will need better optimized algorithms

## References: 
- https://stackoverflow.com/
- http://scikit-learn.org
- https://stats.stackexchange.com
- https://www.stat-d.si/mz/mz1.1/pohar.pdf





