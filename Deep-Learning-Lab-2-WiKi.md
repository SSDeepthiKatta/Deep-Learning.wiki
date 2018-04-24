## Introduction  

Text classification is the classification of text documents into certain categories using machine learning to automate the tasks which makes whole process fast and efficient. The CNN model i.e.; convolution neural networks gives good classification performance and also establishes a standard baseline for the new text architectures.   

## Objective     
The objective behind the lab assignment is to create exposure to machine learning concepts listed below:   
•	Text classification    
•	Convolution Neural Networks   
•	Generating work flow graph in Tensor Board.   
•	Changing random hyper parameters like learning rate to observe the results.   
## Approach  
The approach for the assignment can be defined as simple steps given below:
-	Importing Data from Data set   
-	Assigning X and Y Placeholders  
-	Variable Weights and Bias Collection
-	Construction of prediction model
-	Optimize model for less errors
-	Train model for the training data
-	Compare the prediction and actual model variables
-	Compute the accuracy of the model
-	Change hyper parameters to get the results   
## Parameters   
Below are the parameters set for the assignment:   
ALLOW_SOFT_PLACEMENT=True  
BATCH_SIZE=64  
CHECKPOINT_EVERY=100   
DEV_SAMPLE_PERCENTAGE=0.1  
DROPOUT_KEEP_PROB=0.5   
EMBEDDING_DIM=128   
EVALUATE_EVERY=100   
FILTER_SIZES=3,4,5   
L2_REG_LAMBDA=0.0   
LOG_DEVICE_PLACEMENT=False
NUM_CHECKPOINTS=5  
NUM_EPOCHS=200   
NUM_FILTERS=128   
## Workflow  
The workflow for the text classification of Convolution neural networks performed on Customer Finance Complaints Dataset is shown in Tensor Board.     
   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Results/tensor%20board.png)   
  
## Dataset  
The dataset used is Kaggle Consumer Finance Complaint Dataset.   
The dataset contains of complaints given by everyone represented in rows.   
The CSV file contains 17 columns listing the reasons for the complaints from about 5 lakh customers to the Financial sector.   
The figure below shows the preview of the dataset obtained from the website.     
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/cfc%20dataset.PNG)   

## Configuration   
For executing the tasks given in the lab assignment, advanced version of Python 3.6.4 is used and the code is built in PYCHARM Software.   
  
## Evaluation & Discussion  
The code snippets are provided below evaluating the performance of text classification on Kaggle Consumer Finance Complaint Dataset.   
**cnn.py**
CNN model class is created which defines the training model for the text classification. The model is set by initializing input X & Y using place holders. 
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Code%20Snippets/cnn_1.PNG)   
A convolution maxpool layer is created for each filter size. Non linearity is applied after the layer is described in the model.   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Code%20Snippets/cnn_2.PNG)    
Combining all the filters, final predictions are made. Cross-entropy loss is created by taking the difference of actual values and predicted values. Accuracy is calculated using the argmax of all values.   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Code%20Snippets/cnn_3.PNG)   
**train.py**   
The import statements are given and defining the parameters using flags Definition.   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Code%20Snippets/train_1.PNG)   
   
Model is trained by shuffling the data sets and taking the sample indexes from the shuffled data.   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Code%20Snippets/train_2.PNG)   
 
Graph sessions is created to get the tensor board workflow and the training procedure is defined by initializing global variable. Optimizer are used for reducing the loss.    
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Code%20Snippets/train_3.PNG)   
 
Accuracy and Loss are given to train and dev sections which give the summary of all accuracies in train section and average is given in dev section. Checkpoints are defined at each step after which takes all the meta data and vocab points.
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Code%20Snippets/train_4.PNG)   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Code%20Snippets/train_5.PNG)   
   
Printing all the steps including the time stamp    
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Code%20Snippets/train_6.PNG) 

Batches are generated for every 100 steps, evaluating at each checkpoint and storing the data at 100th step.  
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Code%20Snippets/train_7.PNG)    

## Results
Changing the Hyper Parameter Learning Rate i.e; sample percentage in this code gives the results of accuracy and loss of the text classification.

Sample Percentage: 0.1
Loading data starts with setting the vocabulary data followed by loss and accuracy at each step.   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Results/lr%200.1(1).png)   
Evaluation report is stored at each step generating the average of loss and accuracy at 100th step.   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Results/lr0.1(2).png)   
  
The accuracy for sample percentage = 0.1 for 1000 steps is given below:
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Results/0.1acc.png)   
The average accuracy at each 100th step is given below:   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Results/0.1acc-2.png)   

The loss for sample percentage = 0.1 for 1000 steps is given below:  
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Results/0.1loss.png)   
The average loss at each step 100th step is below:  
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Results/0.1loss-2.png)    

Sample Percentage = 0.01
Loading data starts with setting the vocabulary data followed by loss and accuracy at each step.   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Results/lr%3D0.01/lr0.01(1).png)   
Evaluation report is stored at each step generating the average of loss and accuracy at 100th step.   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Results/lr%3D0.01/lr0.01(2).png)   
The accuracy for sample percentage = 0.01 for 1000 steps is given below:   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Results/lr%3D0.01/0.01acc.png)   

The average accuracy at each 100th step is given below:
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Results/lr%3D0.01/0.01acc-2.png)   
 
The loss for sample percentage = 0.01 for 1000 steps is given below:   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Results/lr%3D0.01/0.01loss.png)     
The average loss at each step 100th step is below:   
![](https://github.com/SSDeepthiKatta/Deep-Learning/blob/master/DL_LAB2/Documentation/Results/lr%3D0.01/0.01loss-2.png)   
  
## Conclusion
Performing Text classification on Kaggle Consumer Finance Complaints dataset gives the following conclusions:   
•	By increasing the sample percentage, the accuracy value increases.   
•	By increasing the sample percentage, the cross-entropy loss value decreases.

