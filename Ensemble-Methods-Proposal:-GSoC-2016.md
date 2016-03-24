# Objective
The objective is to add support and API for ensemble methods in classification. Ensemble methods group different classifiers together and fuse their "opinions". Often, ensemble methods outperform single classifiers if implemented correctly. This project has two main tracks, a track to fuse results from already-trained models. The other one is training child models from a large dataset to ensure diversity.

# API design

The Ensemble method itself will act as the kernel of an operating system. It will interface the underlying classifiers 

Now, we describe the two main functionalities Train() and Classify(). Other basic functionalities such as serialization, cross-validation, and retrieving information about its component classifiers will be implemented.

## We start by describing the classification (Classify()) task.


Ensemble methods will highly depend on the already implemented mlpack classifiers. Because there is no current absolute hierarchical organization of the classifiers, we are 

# Tests

Testing will involve ongoing development of the modules and the different ensemble methods techniques. This will involve generating some test cases for small modular functions that perform computational or statistical functions. Functions that do classification tasks will be tested against classification datasetst such as the ones available from UCI's machine learning repository [For example, the Iris dataset]. A large testing experiment can be drafted in the form of a tutorial.

#Documentation
At the end, documentation of the delivered binaries and API will be delivered and integrated into mlpack. Also, examples will be provided [probably writing tutorials and performing tests will be interleaved].