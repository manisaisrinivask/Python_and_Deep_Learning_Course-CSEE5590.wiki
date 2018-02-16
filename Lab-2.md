# Welcome to the Python_and_Deep_Learning_Course-CSEE5590 Lab-2 submission
                                                                             By: Mani Sai Srinivas, Kandukuri
                                                                             Class-id: 20

## Objective
This lab mainly consists of learning Python Objective-Oriented Programming. 

First, second, fourth were done in jupyter notebook(both .py and .ipnyb format was exported) and third was done in PyCharm.

All of the code is commented for understanding. 
Code can be found [here](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/tree/master/lab-2/code)

## Configuration

- Python 2.7
- Jupyter Notebook

## Task-1

Consider a shop UMKC with dictionary of all book items with their prices. Write a program to 
find the books from the dictionary in the range given by use

Here is the screenshot of the code:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-2/Documentation/images/pr1.JPG)

Code Snippet:

# giving names of books and prices in a dictionary called d
d={"python":20,"web":40,"c":30,"java":10}
lst=[]
# books in range of 10 and 20
for k,v in d.iteritems():
    if v>=10 and v<=20:
        lst.append(k)
print "these are the books you can buy: " + " ".join(str(x)for x in lst)
    

Output:

The output was java and python as they are in range

## Task-2



This is a screenshot of the code:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-2/Documentation/images/pr2-1.JPG)

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab-2/Documentation/images/pr2-2.JPG)

Code Snippet:

# creating a contact list with list
inp=[{"name":'c',"number":3333333333,"email":"c@gmail.com"},{"name":"a","number":1111111111,"email":"a@gmail.com"},
     {"name":"b","number":2222222222,"email":"b@gmail.com"}, {"name":"d","number":4444444444,"email":"d@gmail.com"}]

# Sorting b_name
def by_name(inp):
    lst=[]
    # Searching foe name
    for ele in range(len(inp)):
            lst.append(inp[ele]["name"])
    # Sorting them
    return sorted(lst)

# Sorting by number
def by_number(inp):
    lst=[]
    # Searching for number
    for ele in range(len(inp)):
        lst.append(inp[ele]["number"])
    # Sorting them 
    lst.sort()
    return lst

# Edit contact by name
def edit_name(inp,given_name,modified_number):
    for ele in range(len(inp)):
        # checking for the given name
        if inp[ele]["name"]==given_name:
            #modifing number
            inp[ele]["number"]=modified_number
            print "modified list is: "+str(inp[ele])
            
# exiting and printing all the modified contact list
def exit():
    print "exited"
    for ele in range(len(inp)):
        print inp[ele]
        
        

#driver functions
print by_name(inp)
print by_number(inp)  
edit_name(inp,"a",6666666666)
exit()


Output:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab1/documentation/images/pr2_out.JPG)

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

Find common students in "web applications" and "python" course. Loops were used to find if there are common students in both the courses taking advantage of the list structure.

Screenshot of the code:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab1/documentation/images/pr4_inp.JPG)

Code Snippet:

    cmn_stu=[]
    not_cmn=[]
    '''py-python students ; web-web applications students'''
    def common_stu(py,web):
        for stu in py:
            '''checking for common students'''
            if stu in web:
                cmn_stu.append(stu)
           else:
            not_cmn.append(stu)
    '''checking for remaning students in web applications class'''
        for stu in web:
            if stu not in cmn_stu:
                not_cmn.append(stu)
        print "students common in both classes are: " + str(cmn_stu)
        print "students not common in both classes are: " +str(not_cmn)

    '''input'''
    common_stu(['rahul','sachin','dhoni','gavaskar'],['rahul','saurav','shewag','kapil','dhoni'])
            

Output:

![](https://github.com/manisaisrinivask/Python_and_Deep_Learning_Course-CSEE5590/blob/master/lab1/documentation/images/pr4_out.JPG)

## Limitations:
- Many modules were imported here, but the programs can be done without importing modules too.

## References: https://stackoverflow.com/

