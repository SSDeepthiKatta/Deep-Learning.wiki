## Introduction    
Logistic Regression is the predictive analysis of the data to explain the relationship between one dependent binary variable and one or more nominal, ordinal independent variables. The assignment is to display the Logistic Regression results and graphs to be plotted in Tensor Board.    
## Objective  
The main aim of the lab work is to create an exposure to Deep Learning concepts.  
* 	Implement Logistic using new dataset   
* 	Show the workflow graph in tensor board  
* 	Change the hyperparameter and comparing the results.   
## Approach  
The approach for the assignment can be defined as simple steps given below:
-	Importing Data from Dataset
-	Assigning X and Y Placeholders
-	Variable Weights and Bias Collection
-	Construction of prediction model
-	Optimize model for less errors
-	Train model for the training data
-	Compare the prediction and actual model variables
-	Compute the accuracy of the model     
## Parameters   
Parameters set in the assignment are listed below:
Learning Rate = 0.001/0.01/0.1  
Number of Training Epochs used = 150/100/50   
Size of the batch = 10000/1000/100  
Displaying step = 10   
## Workflow   
The workflow of Logistic Regression on a Model performed on MNIST Dataset is shown in Tensor Board.    
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab1/Documentation/Screenshots/codesnippets/tensor%20graph.png)    

## Dataset    
The dataset used is MNIST Dataset.   
MNIST: Mixed National Institute of Standards and Technology Database.   
-	This is probably one of the most popular databases used for training various image processing systems.    
-	It is the database of handwritten digits.   
-	Each image is 28 x 28 pixels, flatten to be a 1D tensor of size 784. Each comes with a label.   
-	For example, images on the first row is labeled as 0, the second as 1 and so on.   
## Configuration   
For executing the tasks given in the lab assignment, advanced version of Python 3.6.4 is used and the code is built in PYCHARM Software.   

## Evaluation & Discussion   
The code snippets are provided evaluating the logistic regression performed on MNIST dataset. 
Firstly, tensor flow needs to be imported into the work space. The other import statements suppress the warnings raised while running tensor flow in unfavorable OS systems.To read the data from datasets ‘input_data’ needs to be imported form tensor flow tutorials.       
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab1/Documentation/Screenshots/codesnippets/1.PNG)     
   
Now parameters are defined to define the model required for calculating the accuracy of the dataset. Learning rate, number of epochs, training batch size, displaying epoch size are the parameters set for the model.    
   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab1/Documentation/Screenshots/codesnippets/2.PNG)    
   
To display the output graph in Tensor Board, x and y variables are set with place holders for up to 784 data points and classifying 10 classes (0-9 digits).    
In the model, ‘Weights’ and ‘Bias’ are set as variable values which changes according to the data points taken from the set. The range is within the placeholder limits.    
   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab1/Documentation/Screenshots/codesnippets/3.PNG)   
   
A prediction model is constructed using softmax. Cross entropy is used in reducing the mean error. An optimizer for Gradient Descent is used to reduce the error as much as possible which increases the accuracy of the model.
   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab1/Documentation/Screenshots/codesnippets/4.PNG)    
   
The dataset is trained iteratively within the session time for the number of epochs given specified during the parameters initialization.
   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab1/Documentation/Screenshots/codesnippets/5.PNG)   
   
A prediction correction is obtained comparing the predicted value and the y variable taken from the dataset. The accuracy is calculated by taking reduced mean between them.
   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab1/Documentation/Screenshots/codesnippets/6.PNG)   
  
## Results  
**Case 1:**  
**Changing Learning Rate**   
Logistic Regression of the MNIST Dataset considering parameters below   
Training Epochs = 150; Batch size = 10000; constant display size
Learning Rate= 1
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab1/Documentation/Screenshots/results/lr1.png)    
   
Learning Rate = 0.1
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab1/Documentation/Screenshots/results/lr0.1.png)   
   
Learning Rate = 0.01
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab1/Documentation/Screenshots/results/lr0.01.png)   
 
**Case 2:**  
**Changing Batch Size**    
Logistic Regression of the MNIST Dataset considering parameters below   
Training Epochs = 150; Learning Rate = 0.01; constant display size   
Batch Size = 10000   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab1/Documentation/Screenshots/results/10k.png)   
   
 
Batch size = 1000
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab1/Documentation/Screenshots/results/1k.png)    
   
Batch size = 100
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab1/Documentation/Screenshots/results/0.1k.png)    
 
**Case 3:**   
**Changing Epoch Size**  
Logistic Regression of the MNIST Dataset considering parameters below  
Learning Rate = 0.01; constant display size; Batch Size = 10000  
Epochs = 150
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab1/Documentation/Screenshots/results/150.png)    
   
Epochs = 100
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab1/Documentation/Screenshots/results/100.png)    
   
Epochs = 50
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_Lab1/Documentation/Screenshots/results/50.png)    
 
## Conclusion  
After performing Logistic Regression on MNIST Dataset, by changing hyper parameters the following conclusions are drawn from the results:   
•	With constant batch size and epoch number, as the learning rate increases the accuracy of the model increases.   
•	With constant learning rate and epoch number, as the batch size increases the accuracy of the model decreases.  
•	With constant learning rate and batch size, as the epoch number increases accuracy of the model increases and then decreases.
