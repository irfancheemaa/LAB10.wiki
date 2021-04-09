Welcome to the LAB10 wiki!
Answers:

---For question one I was only able to to find one mistake, and after I fixed that the code runs fine. I had to add the input_dim of 2000. I did go ahead change the last dense to 3 just to see if it would run and it did. The activation stayed the same. So based on my testing there was only one mistake in the code because I was able to run it after adding th input dim.

---For question two after adding the embedding layer it did not improve the accuracy of the model, rather made it worse. Not sure if it was due to how I had implemented it. But after various trial and error could not get it to improve. 

---For question three the code from question 1 and 2 were applied to the fetch 20newgroup dataset. This did not improve the accuracy of the model when it was compared to the previous results from last ICP. 

a. Description about the ICP

--- This ICP was for sentiment analysis on the IMBD dataset.
objective 
--- There were three objectives outlined for this ICP. For the first question use source code provided and find three mistakes that prevent it from running. After the mistakes have been corrected the history variable was used plot the accuracy for train and test. For the second question and embedding layer was added to the model to see if it would improve the accuracy. For the third question 20_newgroup data set would be used to apply the code from this ICP. 

--- The first few screen shots are for the first question. 

1. The required packages/libraries are loaded which will be used to test dataset. Then the dataset is read and after reading the data features and target variables are assigned to the appropriate columns using values function. Then tokenization is applied to max number words set to 2000 and fitted on the sentences and getting the vocabulary of data. The target labels are encoded using LabelEncoder and the features and target are passed into the train_test_split function. 
![](https://github.com/irfancheemaa/LAB10/blob/main/screenshots/1.JPG)
2. The only thing added was the input_dim = 2000, and everything else kept the same. After making the changes the model is compiled using 'sparse_categorical_crossentropy, and optimizer='adam, with metics = ['accu']. No issues were encountered. 
![](https://github.com/irfancheemaa/LAB10/blob/main/screenshots/2.JPG)
3. The two images shown below displays the graph for train and test.
![](https://github.com/irfancheemaa/LAB10/blob/main/screenshots/3.JPG)
![](https://github.com/irfancheemaa/LAB10/blob/main/screenshots/4.JPG)
4. The next few images are for question 2. Where an embedding layer was added and the data preprocessed before passing it into the model. Tokenizer was used to find the sentences, with max number of 2000. The max len and vocab size were also determined and sentence tokenized and padded before passing it into the model. The model was trained using the feature and targets. After adding the Embedding layer a Flatten() layer was also added. Finally the model was compiled. 
![](https://github.com/irfancheemaa/LAB10/blob/main/screenshots/5.JPG)
5. The image shows the model summary and the 5 epochs that were run.
![](https://github.com/irfancheemaa/LAB10/blob/main/screenshots/6.JPG)
6. The plotted data for train and test accuracy. 
![](https://github.com/irfancheemaa/LAB10/blob/main/screenshots/7.JPG)
![](https://github.com/irfancheemaa/LAB10/blob/main/screenshots/8.JPG)
7. The images are for question 3. The only thing new added was the dataset used. The overall code stayed the same. 
![](https://github.com/irfancheemaa/LAB10/blob/main/screenshots/8.JPG)
![](https://github.com/irfancheemaa/LAB10/blob/main/screenshots/9.JPG)
![](https://github.com/irfancheemaa/LAB10/blob/main/screenshots/10.JPG)
![](https://github.com/irfancheemaa/LAB10/blob/main/screenshots/11.JPG)
![](https://github.com/irfancheemaa/LAB10/blob/main/screenshots/12.JPG)


d. Video link 

---- https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=58e92a56-162b-4b0f-8be0-ad0501763ee9
e. Conclusion 

---i. What you have learned from the ICP

From this ICP I learned how to catch errors in my code and make the changes accordingly. Also, comparing a model with Embedding layer and the other without one to see which would give better results.   

---ii. What the challenges you have faced

Found this icp bit difficult because I was mostly confused about question 1. I was only able to find one error and have my code running. Also, trying to figure out how the Embedding layer worked was difficult and confusing. That could also explain the poor results for my accuracy. A bit of more clarification would of helped with the ICP.  