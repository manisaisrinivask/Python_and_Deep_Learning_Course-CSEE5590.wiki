# Welcome to the Python_and_Deep_Learning_Course-CSEE5590 Lab-3 submission
                                                                             By: Mani Sai Srinivas, Kandukuri
                                                                             Class-id: 20

## Objective

This lab consists applying some Machine Learning Algorithms to datasets and check on their performance. Also summarizing text using Natural Language Processing is done.

The first and second problems were done in spyder and the third on Jupyter notebook. The explanation is done in comments of 
the code

All of the code is commented for understanding. 
Code can be found [here](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/tree/master/lab1/code)

## Configuration

- Python 2.7
- Python 3(for 3rd problem because of encoding problem in Python 2)
- Jupyter Notebook
- spyder (ver: 3.2.4)

## Task-1
Pick any dataset from the dataset sheet in class sheet and make one prediction model using 
your imagination with Linear Discriminant Analysis.

Here is the screenshot of the code:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab1/documentation/images/pr1_inp.JPG)

Code Snippet:

    import re
    inp= raw_input("Input your password: ")
    a = True
    while a:
        if (len(inp)<6 or len(inp)>16):
            break
        elif not re.search("[a-z]",inp):
            break
        elif not re.search("[0-9]",inp):
            break
        elif not re.search("[A-Z]",inp):
            break
        elif not re.search("[[$@!*]",inp):
            break
        else:
            print "Valid Password"
            a=False
            break

    if a:
        print "Not a Valid Password"
   

Output:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab1/documentation/images/pr1_out.JPG)

Difference between logistic regression and Linear Discriminant Analysis:

While  LR  had no assumption  on  the  distribution  of  the  explanatory  data,  LDA  is  normally  distributed  explanatory  variables.  So, LDA has better  results  in  the  case  when  the  normality  assumptions  are fulfilled. But LA is suited for all other situations. 


## Task-2
Implement Support Vector Machine classification

The data set taken is [here](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Code/SVM/Social_Network_Ads.csv)

This is a screenshot of the code:

This code is for linear kernel:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/inp2_linear.JPG)
![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/inp2_linear_2.JPG)

This code is for rbf kernel:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-3/Documentation/images/inp2.JPG)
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


## Task-3

Task is to find triplets whose sum is zero. Here itertools was used and we took advantage of itertools.combinatins here

Here is screenshot for the code:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab1/documentation/images/pr3_inp.JPG)

Code Snippet:
  
    '''import itertools'''
    from itertools import combinations
    '''creating two lists'''
    lst_permu=[]
    ans_lst=[]
    
    '''fuction which returns triplets, if any'''
    def triplets(lst):
        '''creating a list of tuples in combinations of three'''
        lst_permu=list(combinations(lst,3))
        for ele in lst_permu:
            sum=0
            for num in ele:
                sum=sum+num
            '''checking if sum of each element in tuple is zero'''
            if sum==0:
                ans_lst.append(ele)
                
        return ans_lst
    
    '''giving input'''
    print triplets([1,3,6,2,-1,2,8,-2,9])   




Output:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab1/documentation/images/pr3_out.JPG)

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
- Many modules were imported here, but the programs can be done without importing modules too.

## References: 
- https://stackoverflow.com/
- http://scikit-learn.org
- https://stats.stackexchange.com
- https://www.stat-d.si/mz/mz1.1/pohar.pdf





