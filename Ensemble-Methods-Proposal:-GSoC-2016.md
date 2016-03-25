There is an online version of this proposal. It may be updated later. It is available through github wiki at: 
https://github.com/decltypeme/mlpack/wiki/Ensemble-Methods-Proposal:-GSoC-2016

*If viewing in PDF format, please open external links in a new tab, so that you can come back easily to the PDF.*

##### Table of Contents  
1. [Objective](#objective)  
2. [Background](#background)
3. [What to be implemented](#what-to-be-implemented)
4. [API design](#api-design)
5. [Tests](#tests)
6. [Documentation](#documentation)
7. [Tentative Schedule](#tentative-Schedule)
8. [References](#references)
9. [About Me](#about-me)

# Objective
The objective is to add support and API for ensemble methods in classification. Ensemble methods group different classifiers together and fuse their "opinions". Often, ensemble methods outperform single classifiers if implemented correctly. This project has two main tracks, a track to fuse results from already-trained models. The other one is training child models from a large dataset to ensure diversity. Also, proper examples, tutorials and documentation will be written.

# Background

\[1\] and \[2\] provide an easy to follow introduction of ensemble methods and different methods for constructing ensembles. Two main concepts related to ensemble methods are accuracy of the ensemble classifier and diversity of the underlying classifiers which are discussed in \[3\].

# What to be implemented

**It is a tentative list however, maybe some of the methods will be removed or changed or some other methods will be added.**

As in https://www.cs.cmu.edu/afs/cs/project/jair/pub/volume11/opitz99a-html/node3.html

+ Boosting and Bagging Methods

From \[4\]: 

+ Untrained Fusers (Majority voting and Maximum of estimated probabilities)

From \[3\]:

+ Error-Correcting Out Codes

And depending on time, maybe none, one or two of these methods: 

+ Trained fusers: Neural fuser From \[4\]

As in \[5\]:
+ Bucket of models

As in \[1\]:
+ Injecting Randomness [for neural networks]

+ Manipulating training examples and features

# API design

The ensemble object will mainly interface the underlying classifiers. There are two possible ways to interface the classifiers with the ensemble object.

1. Using variadic templates by sending the underlying classifier types as template parameters
2. Sending the Train() and Classify() function pointers of every underlying classifier to be at the disposal of the ensemble object. They could be one of mlpack's classifier or any Train() and Classify() method that comply with the intended signature (input features and classification results).

Now, we describe the two main functionalities Train() and Classify(). Other basic functionalities such as serialization, cross-validation, and retrieving information about its component classifiers will be implemented.

## The classification (Classify()) task.

It is better to start the development by implementing the classification task which will deal with previously built models. Ensemble methods will highly depend on the already implemented mlpack classifiers. Because there is no current absolute hierarchical organization of the classifiers in mlpack, it will be the responsibility of the developer using the API to create the classifier objects and pass their *train()* and *classify* functions to the ensemble object.

A call to the Classify() method will subsequently call the Classify method to the underlying classifiers. If features are divided between classifiers, it will pass to each classifier its corresponding feature. For example, if we have age, weight, height and gender. One of the classifiers may take height and weight while another classifier may make a decision based on age and gender.

Potential Layout of the parameter to Classify()
*Input and return parameters are listed*: Return parameters can be passed by reference to be overriden as in the case of Naive Bayes in mlpack for example.

Parameter | Description
------------ | -------------
Data | Features of the points to be classified
Fusion method | Can be specified at earlier point during or after the construction of the ensemble object. It determines what fusion rule is used to make the decision. It can also be statically specified as a template parameter.
Classes | The classes returned after classification and fusing 
Confidence | Confidence Scores of each class

## The Training (Train()) task.

The training is a bit more complex than classification because the need to induce diversity among the classifiers. Diversity can be achieved by dividing the features or the points among the classifiers. \[1\] discusses the different ways to construct ensemble classifiers.

Potential Layout of the parameters to Train()
*Input and return parameters are listed*: Return parameters can be passed by reference to be overriden as in the case of Naive Bayes in mlpack for example.

Parameter | Description
------------ | -------------
Data | The points used for training
Method | The method used for constructing the ensemble classifier [how the classifiers will be trained and using what features and which points]

# Tests

Testing will involve ongoing development of the modules and the different ensemble methods techniques. This will involve generating some test cases for small modular functions that perform computational or statistical functions. Functions that do classification tasks will be tested against classification datasetst such as the ones available from UCI's machine learning repository [For example, the Iris dataset, Annealing, Breast Cancer]. A large testing experiment can be drafted in the form of a tutorial. If time permits, we may experiment with large datasets such as Covertype.

# Documentation
At the end, documentation of the delivered binaries and API will be delivered and integrated into mlpack. Also, examples will be provided [probably writing tutorials and performing tests will be interleaved].

## Tentative Schedule
I plan to dedicate around 5-8 hours for 5 days/week. The following is a **tentative** schedule for how the project timeline may look like.

Date | Task
------------ | -------------
23 May - 26 May | Discuss and propose a detailed design of how the API will look like 
29 May - 2 June | Code Refactoring and updates of existing mlpack classifiers
5 June - 9 June | Implementation of the ensemble methods class (mainly classification feature)
12 June - 16 June | Add different fusion techniques
19 June - 23 June | Unit testing and API documentation of the classification feature
26 June - 30 June | Implementation of different methods for constructing ensemble classifiers
3 July - 7 July | Cont'd
10 July - 14 July | Unit testing and API documentation for constructing ensemble classifiers
17 July - 21 July | Preparing and building binaries for the main ensemble methods techniques
24 July - 28 July | Testing of the binaries and writing tutorials for how to use them
31 July - 4 August | Error-Correcting Out Codes (ECOC) \[if time permits\]
7 August - 11 August | Complete test experiments on datasets and writing tutorials for that
14 August - 23 August | Finalizing documentation, bug fixes

# References
\[1\]: "Dietterich, Thomas G. Ensemble Methods in Machine Learning" http://web.engr.oregonstate.edu/~tgd/publications/mcs-ensembles.pdf

\[2\]: "Rokach, Lior. Ensemble-based classifiers" http://link.springer.com/article/10.1007%2Fs10462-009-9124-7

\[3\]: http://www.clei.org/cleiej/papers/v8i2p1.pdf

\[4\]: Bartosz Krawczyk and Gerald Schaefer. Ensemble Fusion Methods for Medical Data Classification http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=6419993

\[5\]: http://cse-wiki.unl.edu/wiki/index.php/Combining_Classifiers

# About me

I am Islam Faisal, decltype(me). I am currently a Junior (rising Senior :) ) double majoring in computer engineering and mathematics at the American University in Cairo. I started my undergraduate studies in fall 2013 and expected to graduate in spring 2018. I did a training on machine learning at Nile University during the summer of 2014 and an internship on speaker verification at Microsoft Research's Advanced Technology Lab in Cairo in 2015. You can explore my [partially] developed website and specifically my CV, coursework and research summary.

CV: http://decltypeme.i2msoft.com/cv

Research Summary: http://decltypeme.i2msoft.com/research

Education: http://decltypeme.i2msoft.com/education

Contact Details (email, irc,..etc): http://decltypeme.i2msoft.com/contact

*What languages do you know? Rate your experience level (1-5: rookie-guru) for each.*

Language | Rating
------------ | -------------
C/C++ | 4, 5 (respectively):  My main programming language at the university; Used them since high school when solving for informatics olympiad qualifications; During my both internships at Microsoft and Nile University. Projects include: MIPS assembler, disassembler and a pipelined simulator; Star Wars Command Line Game; Basic Linux Shell; Several Assignments
Java | 2
C# | 2
Python | 1
Javascript | 1
Tools I used | mlpack, HTK, Weka, MSR Identity Toolbox

*Do you have a link to any of your work (i.e. github profile)?*

https://github.com/decltypeme

*Have you taken any coursework relevant to machine learning?*

I informally [partially] audited a course on neural networks and genetic algorithms. I watched most of Dr. Andrew Ng's lectures on ML on Coursera. During my training (as in the research summary linked above) at Nile University, I was trained on various machine learning topics such as classification, clustering, ensemble methods, feature selection and dimensionality reduction.

*What areas of machine learning are you familiar with?*

Classification, clustering, feature selection, ensemble methods and deep learning.

## Optional Questions

**What are your long-term plans, if you have figured those out yet? Where do you hope to see yourself in 10 years?**

Working in academia after completing my PhD in applied mathematics or [inclusive or] theoretical computer science. Maybe also, co-founding tech- or science- startups or working as a research consultant in the industry along with academia. I see also myself motivating and supervising young students to rock their careers.

**Describe the most interesting application of machine learning you can think of, and then describe how you might implement it.**

Sentiment analysis of speech. I think a cool way to approach it is to combine the sentiment analysis results applied to the corresponding words after the speech2text process as well as phonetic and amplitude features [relative voice volume, tone of voice ..etc].

**Both algorithm implementation and API design are important parts of mlpack. Which is more difficult? Which is more important? Why?**

In this specific proposal, I believe the algorithm implementation itself is more *important* because we need an ensemble that will outperform its already existing constituting classifiers. However, the API design itself turns out to be the tough part because of the diversity of different classifiers structure, their performance and parameters [if any].