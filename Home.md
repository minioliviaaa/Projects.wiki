**PR1: Medical Text ClassificationPublished **
* Overview and Assignment Goals:
1. Choose appropriate techniques for modeling text.
2. Implement a min-epsilon k-nearest neighbor classifier (cannot use libraries for the implementation – see details below).
3. Use your version of the min-epsilon k-NN classifier to assign classes to medical texts.
4. Think about dealing with imbalanced data.
5. Evaluate results using the F1 Scoring Metric (can use libraries for this part).

* Detailed Description:
Develop predictive models that can determine, given a medical abstract, which of 5 classesit falls in. 

Medical abstracts describe the current conditions of a patient. Doctors routinely scan dozens or hundreds of abstracts each day as they do their rounds in a hospital and must quickly pick up on the salient information pointing to the patient’s malady. You are trying to design assistive technology that can identify, with high precision, the class of problems described in the abstract. In the given dataset, abstracts from 5 different conditions have been included: digestive system diseases, cardiovascular diseases, neoplasms, nervous system diseases, and general pathological conditions.

The goal of this competition is to allow you to develop predictive models that can determine, given a particular medical abstract, **which one of 5 class it belongs to**. As such, the goal would be to develop the best classification model, with the restriction that you can only use your own implementation of the min-epsilon k-NN classifier. Given your implementation, there are many choices in text pre-processing and modeling, proximity measures to use, and classifier meta-parameters that will lead to many different solutions for the problem. Your goal is to find the best one.

The min-epsilon k-NN classifier is defined similarly as the k-NN classifier with the exceptionthat neighbors 2 to k are additionally restricted to have a minimum similarity of epsilon with the query object. In other words, restrict neighbors by both number of neighbors and minimum similarity, but always retrieve at least one neighbor. Given the retrieved neighbors, you must still decide on the way you aggregate their labels to make the final decision (e.g., majority count or weighted sum). If you are working with distances instead ofsimilarities, you can change the problem into a max-epsilon k-NN problem, where epsilon isthe maximum distance from the query.

As we have learned in class, there are many ways to represent text as sparse vectors. Feelfree to use any of the code in activities or write your own for the text processing step. You may use external libraries for pre-processing and modeling, but not for the k-NN algorithm. You will loose 50% of the points if you use an external library there. Numpy and Scipy data structures (e.g., numpy.array, scipy.csr_matrix, etc.) and functions within those data structures are OK to be used. Functions outside those structures (e.g., numpy.linalg.norm) are not OK.

Since the dataset is imbalanced, the scoring function will be the F1-score instead of Accuracy.

* Caveats:
The dataset has an imbalanced distribution i.e., there are different numbers of samples ineach class. No information is provided for the test set regarding the distribution.+ Use the data mining knowledge you have gained until now, wisely, to optimize your results. Don’t cheat. You won’t learn anything if you do.


* Data Description:
The training dataset consists of 14438 records and the test dataset consists of 14442 records. We provide you with the training class labels and the test labels are held out. The data are provided as text in train.dat and test.dat, which should be processed appropriately.

1. train.dat: Training set (class label, followed by a tab separating character and the text of the medical abstract).
2. test.dat:Testing set (text of medical abstracts in lines, no class label provided).
3. format.dat:A sample submission with 14442 entries randomly chosen to be 1 to 5

* Deliverables:
Valid submissions to theLeader Board website: https://coe-cmp.sjsu.edu/clp/(username is your MySJSU email and your password is your MySJSU password). 

* Canvas submission of report:
1. Write a 2-page, single-spaced report describing details regarding the steps you followed for text processing and classifier model development. The report should be in PDF format and the file should be called <SJSU_ID>.pdf. Be sure to include the following in the report:
2. Name and SJSU ID.
3. Rank & F1-score for your submission (at the time of writing the report). If you chose not to see the leaderboard, state so.
4. Your approach.Your methodology of choosing the approach and associated parameters.
5. Any special instructions for running your code

* Files:
In Canvas, you can find 
1. Training Data:train.dat
2. Test Data:test.dat
3. Format File:format.dat




