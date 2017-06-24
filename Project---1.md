## Dynamic Intelligent Question Answering System

## Project Report - 1

## Motivation

Nowadays, with the rapid growth in the use of internet, the information is growing more and more rapidly. To answer the user’s questions, internet has become an important intermediary or a resource. The traditional search engines like google, yahoo search engine help the users to get the information they are looking for to some extent, but it sometimes returns irrelevant search results along with the relevant results. So, making a more Dynamic Intelligent Question answering system may help in information retrieval effectively. 

Question-Answering system which supports natural language processing provides the users with a human-machine interface. This system be in similar type the way how the people ask questions to the search engine and it has more advantage compared to traditional search engines by understanding the purpose of the question and respond accordingly. Question-Answering system works more efficiently because it gives more appropriate information or answers to a question.

## Objectives

The main goal of this Question and Answering System is to answer the queries posed by the humans in their normal language, using a pre-structured database or a assembly of Natural language documents. Here Question Answer system deals with the wide range of question like What, Why, When, How much, How many and Is/Are-means Yes or No type. In this system we will process the human language queries by using NLP(Natural Language Processing) and other techniques, based on the results it will automatically generate the answer for those questions.

Question Answering is an application for the knowledge base representations. Knowledge graph come under the knowledge representation.

## Significance

Using Question Answer system searching become easy and it will give relevant answers for the questions, we can improve the document and knowledge organization. These kind of system will be very useful in case of helping desks, knowledge management systems and E-libraries. 

## Domain

For this project, we chosen Question and Answering which will be very helpful for searching and finding the correct answers to the user queries and to increase knowledge management.

## Q/A Application

Q/A Application is a knowledge based application which will involve in so many steps to process the questions and to give the exact answer for the queries. In Q/A Application knowledge extraction is the first step to find the type of the question, POS tagging is used to determine the answer type. And TF-IDF is used for information retrieval. Name Entity Recognition is used to find corresponding “Place”, ”Date”, and “Person”. A WordNet which is a lexical dictionary is used to understand the context of the data.

Finally the Q/A Application give the answers for the questions posed by the humans in their language. This will improve the search results in that documents.

## Data Sets

For this project we have chosen two datasets from the given data sets lists. Those two data sets are:

1. BBCSport
                  <a>http://mlg.ucd.ie/datasets/bbc.html</a>

2. WikiRef220
                  <a>http://mklab.iti.gr/files/WikiRef_dataset.zip</a>

In BBCSports, we have so many interesting topics on sports like athletics, Cricket, Football, Rugby and Tennis. Here, we mainly focused on the Cricket topic because that topic has many interesting things to know.
WikiRef220 data set have data about the Barack Obama, Financial Crisis, Elections, Airlines, Parris attacks. By this we can get to know some interesting this which are going around the world and somethings about the famous personalities.

## Design

### a.Workflow for NLP

![](https://github.com/Chaitanyaperavali/KDM_DynamicIntelligentQAsystem/blob/master/Documentation/Diagrams/KDM.png)

### b.Knowledge Graph

Knowledge graph doesn’t have specific design...the difference between different knowledge graphs is the way they handle data...like the type of data

![](https://github.com/Chaitanyaperavali/KDM_DynamicIntelligentQAsystem/blob/master/Documentation/Diagrams/KG.png)

### c.Question & Answers

![](https://github.com/Chaitanyaperavali/KDM_DynamicIntelligentQAsystem/blob/master/Documentation/Diagrams/QA.png)

## Implementation

### a.Using NLP
#### Natural Language Processing: 
NLP is a procedure which we have used for processing information given in natural language by the user. Here, NLP takes the users natural language data as input and converts that data into the machine readable format.

Here are the screen Shots of the program and execution of the NLP for the chosen dataset:

![](https://github.com/Chaitanyaperavali/KDM_DynamicIntelligentQAsystem/blob/master/Documentation/Screenshots/NLP-1.jpg)

![](https://github.com/Chaitanyaperavali/KDM_DynamicIntelligentQAsystem/blob/master/Documentation/Screenshots/NLP-2.jpg)

### b.Question Answer System
#### Q/A System: 
Here by using CoreNLP we will process the user given question and the Q/A system automatically produce the answer for that question. 

Here are the screen Shots of the program and execution of the Question Answer system for the chosen dataset:

![](https://github.com/Chaitanyaperavali/KDM_DynamicIntelligentQAsystem/blob/master/Documentation/Screenshots/QA_1.JPG)

![](https://github.com/Chaitanyaperavali/KDM_DynamicIntelligentQAsystem/blob/master/Documentation/Screenshots/QA_2.JPG)

![](https://github.com/Chaitanyaperavali/KDM_DynamicIntelligentQAsystem/blob/master/Documentation/Screenshots/QA_3.JPG)

![](https://github.com/Chaitanyaperavali/KDM_DynamicIntelligentQAsystem/blob/master/Documentation/Screenshots/QA_4.JPG)

### c.TF-IDF
#### TF-IDF:
Term Frequency-Inverse Document Frequency is used for information extraction. By this we can get know the importance of the words to that particular document. 
	In this program we will get the output word and including with the TF-IDF of that  particular word. 

Here are the screen Shots of the program and execution of the TF-IDF for the chosen dataset:

![](https://github.com/Chaitanyaperavali/KDM_DynamicIntelligentQAsystem/blob/master/Documentation/Screenshots/TF.jpeg)

### Project Management

### a.Work Completed
Design and Architecture of the application. 

### b.Contributions

![](https://github.com/Chaitanyaperavali/KDM_DynamicIntelligentQAsystem/blob/master/Documentation/Diagrams/image.png)

### c.Statics

Here are the screen Shots Project Management:

![](https://github.com/Chaitanyaperavali/KDM_DynamicIntelligentQAsystem/blob/master/Documentation/Screenshots/BUrndown1.JPG)

![](https://github.com/Chaitanyaperavali/KDM_DynamicIntelligentQAsystem/blob/master/Documentation/Screenshots/BUrndown2.JPG)

![](https://github.com/Chaitanyaperavali/KDM_DynamicIntelligentQAsystem/blob/master/Documentation/Screenshots/BUrndown3.JPG)
 
### d.Future Work:

Focus on implementation of the Question Answer System to build a best system which will give the better answers for the user queries.
