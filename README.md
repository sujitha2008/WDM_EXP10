### EX10 [PROJECT] Sentimental Analysis on Any Dataset Using Rapidminer
### NAME: SUJITHA S
### REGISTER NO: 212225040436
### DATE: 08-12-26
### AIM: To create a project for Sentimental Analysis on Any Dataset a Using Rapidminer
### Description: 
<div align = "justify">

### Procedure:
1) ***Import Excel data***
    <p>a. Drag the "Read Excel" operator from the IO folder onto the process canvas.
    <p>b. Double-click on the operator to open its configuration panel.
    <p>c. Specify the path to the Excel file you want to analyze.
    <p>d. Configure options such as sheet selection, header inclusion, etc.
    <p>e. Click on the "Run" button to execute the operator and import the Excel data.
2) ***Perform sentiment analysis with Generate Attributes operator***
    <p>a. Drag the "Generate Attributes" operator from the Operators panel onto the canvas.
    <p>b. Connect the output of the "Extract Sentiment" operator to the input of the "Generate Attributes" operator.
    <p>c. Double-click on the "Generate Attributes" operator to configure it.
    <p>d. Specify a name for the new sentiment attribute you want to generate (e.g., "Sentiment").
    <p>e. Choose the sentiment analysis algorithm, "VADER."
    <p>f. Click on the "Run" button to perform sentiment analysis on the Excel data and generate the sentiment attribute.
3) ***Interpret and export the results***
    <p>a. Analyze the sentiment analysis results from the generated visualizations.
    <p>b. If desired, drag the "Write Excel" operator onto the canvas to export the sentiment analysis results to a new Excel file.
    <p>c. Connect the output of the visualization operator(s) to the input of the "Write Excel" operator.
    <p>d. Configure the file path and other settings for the Excel export.
    <p>e. Click on the "Run" button to export the sentiment analysis results to a new Excel file.

### Output:

<img width="1168" height="786" alt="image" src="https://github.com/user-attachments/assets/56a4e827-a187-4773-aa5b-e973b176e26e" />

<img width="1183" height="775" alt="image" src="https://github.com/user-attachments/assets/c886f6df-8f02-412a-8b3f-015e819eb8cc" />

<img width="1162" height="782" alt="image" src="https://github.com/user-attachments/assets/578a96ac-a0a2-4940-b18f-7f092c464f45" />

<img width="1917" height="593" alt="image" src="https://github.com/user-attachments/assets/bac4ecaf-4c6e-4b68-a62a-5fc3890690b1" />

<img width="1387" height="508" alt="image" src="https://github.com/user-attachments/assets/763eb25a-3306-4f1b-a867-0de5322f310d" />

### Result:

Sentiment analysis was done on 5000 IMDb movie reviews using Naive Bayes with 10-fold cross validation in RapidMiner. After tokenizing, removing stopwords, stemming and TF-IDF, the model gave an accuracy of 78.84%. The confusion matrix shows 1991 true positives and 1951 true negatives, with balanced precision (about 78-79%) and recall (about 78-80%) for both classes. Increasing the sample from 3000 to 5000 reviews improved accuracy from 63.23% to 78.84%.
