Welcome to the LAB10 wiki!

a. Description about the ICP
--- This ICP was for sentiment analysis on the IMBD dataset.
objective 
--- There were three objectives outlined for this ICP. For the first question use source code provided and find three mistakes that prevent it from running. After the mistakes have been corrected the history variable was used plot the accuracy for train and test. For the second question and embedding layer was added to the model to see if it would improve the accuracy. For the third question 20_newgroup data set would be used to apply the code from this ICP. 
c. Design/ implementation(include screenshots with explanations)
--- The first few screen shots are for the first question. 
1. The required packages/libraries are loaded which will be used to test dataset. Then the dataset is read and after reading the data features and target variables are assigned to the appropriate columns using values function. Then tokenization is applied to max number words set to 2000 and fitted on the sentences and getting the vocabulary of data. The target labels are encoded using LabelEncoder and the features and target are passed into the train_test_split function. 
![](https://github.com/irfancheemaa/LAB10/blob/main/screenshots/1.JPG)
2. The three mistakes are correct. the input_dim is set to 2000, for the dense layers inputs are 3 and activation changed to 'sigmoid'. After making the changes the model is compiled using 'sparse_categorical_crossentropy, and optimizer='adam, with metics = ['accu'].
![](https://github.com/irfancheemaa/LAB10/blob/main/screenshots/2.JPG)
3. The two images shown below displays the graph for train and test.
![](https://github.com/irfancheemaa/LAB10/blob/main/screenshots/3.JPG)
![](https://github.com/irfancheemaa/LAB10/blob/main/screenshots/4.JPG)
d. Video link 
e. Conclusion 
i. What you have learned from the ICP
ii.What the challenges you have faced