# INTRODUCTION:
Text Classification is classifying the data based on some feature like email-spam filtering i.e, spam vs ham, sentiment analysis i.e; positives vs negatives. For most of the real world applications, text classification is used in many new stories developed by topics, product categories tags etc.   
Three main techniques are used in classifying the text:
## CNN – Convolutional Neural Network   
This also known as ConvNet is used in analyzing visual imagery. The is class of deep learning technique part of feed forward neural network which doesn’t contain any loop in the network.   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/Results/cnn-fig.png)   
   
## RNN – Recurrent Neural Network
This is class of artificial neural network which follows a directed graph in a time sequence. Unlike feed forward network, these have loops which direct from output of input. RNN is used for unsegmented data like handwriting or speech recognition.     
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/Results/rnn-fig.png)   
  
## LSTM – Long Short-Term Memory
These are the unit blocks of the Recurrent neural networks which helps in building layers. These have cell, input, output and forget gates in the model. The cell usually has the remembering values which contribute to the “memory” segment of the RNN.   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/Results/lstm-fig.png)   

# OBJECTIVE:   
The object of the assignment is to give basic understanding behind the difference in using different text classification on a new dataset which is not used in the class.    
And also, to compare the results plotting the workflows and graphs for scalars like accuracy and loss in tensor board. 
  
# APPROACH:   
The approach is explained in simple steps below:  
-	Extract data from the dataset  
-	Weights and Bias assigned by Variables  
-	Inputs are given by Placeholders   
-	Prediction Model is built   
-	Trained using training data   
-	Optimizer used in reducing loss   
-	Loss and Accuracy Graphs Plotted   
-	Comparisons made using results   
  
# PARAMETERS:   
Hyper parameters used for comparing the results by changing the values are listed below:   
Learning Rate = 0.001  
Training Iterations = 10000   
Displaying step = 1000   
No. of inputs = 2   
No. of hidden cells = 10   
   
# WORKFLOWS:   
## CNN   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/Results/cnn.png)   
   
## RNN & LSTM     
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/Results/rnn.png)   
   
# DATASET   
The dataset used here is few lines of text downloaded from GOOGLE Wikipedia. The text contains 500 words separated into 15 lines. The first paragraph of Google Wikipedia explaining company’s history is considered as the dataset for text classification.   
  
# CONFIGURATION:   
Code is built on PYCHARM Software using the advanced version of python programming language v3.6.4.

# EVALUATION & DISCUSSION   
Code snippets are provided below:
### RNN   
Importing required functions for the code. A start time is initiated as soon as the game begins.
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/rnn/Capture1.PNG)   
 
A training file is given as input where the text data is present. Read Data method helps to extract the data from the document.
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/rnn/Capture2.PNG)  
   
The dataset is built into set of words storing in the dictionaries. Parameters are initialized which are used for changing for getting the outputs.   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/rnn/Capture3.PNG)   
   
Inputs are initialized using place holders, weights and bias are given initialized using variables.   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/rnn/Capture4.PNG)    
 
RNN function is used in defining the layers based on the no. of hidden layers initiated in the code.    
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/rnn/Capture5.PNG)   
 
Loss and optimizer are varied based on the learning rate and RMS propagation optimizer gives best optimizing results.
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/rnn/Capture6.PNG)   
 
A session is created to store instances for every iteration.
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/rnn/Capture7.PNG)   
 
The loss and accuracy are displayed for every 100th step.
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/rnn/Capture8.PNG)   

If the given words are present in the dictionary then rest of sentence is printed. If the words are not present then it shows an error message that words are not present.
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/rnn/Capture9.PNG)   
 
### CNN   
Initiate code mu importing required functions.   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/cnn/1.PNG)   
  
Parameters are defined for the dataset taken to display the results.   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/cnn/Capture2.PNG)   
   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/cnn/Capture3.PNG)  
  
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/cnn/Capture4.PNG) 
  
Dataset is split into training and testing data. Graph sessions are taken to plot loss and accuracy for 10000 epochs displaying at each 1000 steps.  

![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/cnn/Capture5.PNG)   
  
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/cnn/Capture6.PNG)   
  
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/cnn/Capture7.PNG)   
  
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/cnn/Capture8.PNG)   
   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/CodeSnippets/cnn/Capture9.PNG)   
 

# RESULTS:   
### RNN   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/Results/rnn-google-deploy.png)   
   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/Results/rnn-acc.png)   
   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/Results/rnn-loss.png)   
   
### LSTM     
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/Results/lstm-google-deploy.png)   
   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/Results/lstm-acc.png)     

![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/Results/rnn-loss.png)   
  
### CNN    
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/Results/cnn-deploy.png)   
  
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/Results/cnn-acc.png)   
   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab3/Documentation/Results/cnn-loss.png)   

# CONCLUSION:
We observe that the text is short and sentimental analysis is less but the text considered is about the company, RNN gives best results. When the text classification is based on the feature detection like giving sentimental analysis example angry, sadness etc CNN gives more accuracy than recurrent networks.
- CNN is best suited for Image recognition.
- RNN & LSTM are best used for Speech and unsegmented recognition.

