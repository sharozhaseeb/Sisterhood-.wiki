

 
Abstract

The issue of women’s safety is one that has only gotten more important over time. This problem is complex and multi-disciplinary. There are sociological factors, environmental factors, psychological factors and economic factors all at play. Hence, it is equally possible to tackle this issue on all of these fronts. We are tackling this by building an android application women can use to better protect themselves, especially here as Pakistan is the fourth worst country for women according to recently released rankings of the Women, Peace and Security Index [9]. In preparation for this, we have gone through every similar application already available, and we have found a critical flaw or missing feature in all of them. In addition, many of them are in one way or another specifically for people outside of Pakistan. Hence, our mission was to build a robust application that combined all of these features, while also adding some things most useful for the women living here. The result of our work is a localized application that is incrementally better than any competitors, as well as having features not yet introduced to this space at all. As such, it is hard to give specific numbers for how much better our app is, it is as many times better as the number of apps you would have to download to replace it. Overall, our work has also revealed that this area of software development is very underdeveloped and many strides are yet to be made following our own work.
 
Acknowledgement

In this section, we would like to thank all the numerous women who took the time to answer our questions and fill out our surveys. This application would not be anywhere without them and their key feedback. The issue of women’s safety is far too complex for us to have made any meaningful difference in, but we thank them for allowing us to make whatever small difference we might have. 
























List Of Tables

Table no.	Label	Pg.
1	UC-Registration	5
2	UC-Login	6
3	UC-Update Profile	7
4	UC-Save Contact	8
5	UC-Send Alert	9
6	UC-Save Driver Report	10
7	UC-View Driver Report	11
8	UC-See Threat Area	12
9	UC-Submit Area Report	13
10	UC-Hide App	14
11	Performance Requirements	16
12	Safety Requirements	17
13	Security Requirements	18
14	Additional Software Quality Attributes	19




Table no.	Label	Pg.
15	Test Case 1 Registration	pg. 39
16	Test Case 2 Login	pg. 40
17	Test Case 3 Update Profile	pg. 41
18	Test Case 4 Save Contact	pg. 42
19	Test Case 5 Send Alert	pg. 43
20	Test Case 6 Save Driver Records	pg. 44
21	Test Case 7 See Threat Areas	pg. 45
22	Test Case 8 Submit Area Review	pg. 46
23	Test Case 9 View Driver Reports	pg. 47
24	Test Case 10 Hide App	pg.48
25	Summary of Test Results	pg. 50











List Of Figures
Fig.	Label	Pg.
1	Use Case Diagram 	15
2	Component Diagram 	20
3	Activity Diagram 	21
4	Collaboration Diagram 	22
5	Sys Architecture Diagram 	23
6	Workflow Diagram 	24
7.1	Sign-up Screen	25
7.2	Sign-in Screen	26
7.3	Home Screen	27
7.4	Live Location 	28
7.5	Viewing threat areas Screen	29
7.6		Clicking on reports 	30
7.7	New Area Reports 	31
7.8	View Area Reports 	32
7.9	Hide App 	33
7.10	News View	34
7.11	New Driver Report	35


Fig.	Label	Pg.
7.12	View Driver Report	36
7.13	FAQ Screen	37

 
TABLE OF CONTENTS
Table of Contents
Abstract	1
Acknowledgement	2
List of Tables……………………………………………………………………………….….3
List of Figures…………………………………………………………………………………5
Chapter 1.	Introduction	1
      1.1	    Introduction	1
      1.2	    Objectives	1
      1.3	    Problem Statement	1
      1.4	    Scope	2
Chapter 2.	Requirements Analysis	3
      2.1	   Literature Review	3
      2.2	   User Classes and Characteristics	3
      2.3	   Design and Implementation Constraints	4
      2.4	   Assumptions and Dependencies	4
      2.5	   Functional Requirements	5
      2.5.1    UC-Registration	5
      2.5.2    UC-Login	6
      2.5.3    UC-Update Profile	7
      2.5.4    UC-Save Contact	8
      2.5.5    UC-Send Alert	9
      2.5.6    UC-Save Driver Record	10
      2.5.7    UC-View Driver Reports	11
      2.5.8    UC-See Threat Area	12
      2.5.9    UC-Submit Area Report	13
      2.5.10  UC-Hide App	14
      2.6	   Use Case Diagram	15
      2.7	   Nonfunctional Requirements	16
      2.7.1    Performance Requirements	16
      2.7.2    Safety Requirements.	17
      2.7.3    Security Requirements	18
      2.7.4    Additional Software Quality Attributes	19
      2.8	      Other Requirements………………………………………………..………...…...19
Chapter 3.	System Design	20
      3.1	   Application and Data Architecture	20
      3.2	   Component Interactions and Collaborations	22
      3.3	   System Architecture	23
      3.4	   Architecture Evaluation	23
      3.5	   Component-External Entities Interface	24
      3.6	   Screenshots/Prototype	24
      3.6.1   Workflow	24
      3.6.2   Screens	25
      3.7	  Other Design Details	38
Chapter 4.	Test Specification and Results	39
      4.1	   Test Case Specification	39
      4.2	   Summary of Test Results	49
Chapter 5.	Conclusion and Future Work	51
      5.1	   Project summary	51
      5.2	   Problems faced and lessons learned	51
      5.3	   Future work	52
References	53
Appendix A	Glossary	54
Appendix B	Deployment/Installation Guide	54
Appendix C	User Manual	54

	




 
# Chapter 1.	Introduction

1.1	Introduction
Safety and particularly women’s safety is an increasingly important issue in today’s climate and especially in Pakistan. In Pakistan, almost 5000 women every year die as a result of domestic abuse. A United Nations study showed that about 50% of all married women had experienced some kind of abuse in their marriages [4]. We were aware that efforts had previously been made to make different kinds of applications to safeguard women and we wished to see if we could make an incremental improvement over the work that had already been done before as the maximum number of cases recorded in kidnapping and violence against women this year [10]. To this end, we developed an android application which we believe is significantly better at protecting its users than similar applications.

1.2	Objectives 
We set out to create an android application that could do all of the following: 

●	Allow a woman to send her current location to select contacts via SMS.
●	Hide itself from the application drawer.
●	Record a history of past drivers on popular ridesharing applications such as Careem, Uber.
●	Generate a threat report for cities and areas accurate up to six months.
●	Allow users to submit their own reports on the places they've visited. These would be visible to other users.
●	Allow users the ability to remove ads.

1.3	Problem Statement
Our Women’s safety software gives the women of Pakistan a few tools to help them navigate the dangers of living in Pakistan. This is done both by incorporating all of the best features from similar applications, while introducing some new ones. Our project is an android application that achieves better results than similar applications. This is the end result of extensive research into similar applications in the field.

1.4	Scope
Advancement in information technology and internet penetration has enhanced various services between providers and customers and security software is no exception. Streamlining certain security features would greatly reduce the threat to many women. In this regard, we are providing an easy and efficient women security management system. Here, women can send an alert message to their chosen friends and family members in the form of an SMS. Women also have the ability to hide the application from their application drawer. Women should also be able to see a ‘threat score’ of different areas of their cities.

 
Chapter 2.	Requirements Analysis

2.1	Literature Review
We have checked different applications that provide similar services for android and other platforms. The purpose is to check the functionality of these applications and how these applications can be improved. Lately, incidents of women abuse are growing. In these types of cases, a phone can play a very important role safeguarding women. The previous applications are below:
1.	Noonlight: This application in 2013 by Zach Winkler and was one of first of its kind, by pressing a single button the person in distress can trigger an alarm which would notify authorities with a GPS location. This app handled over 50,000 emergencies in US alone [8] 
2.	Life360: This application is developed by a San Francisco based IT company. Its main use is providing location-based services and Realtime sharing of notification to users all over the world and the app is a social network for families [7].
3.	BeeSafe: This application is developed by a Slovak startup as a next generation security app which connects users to their family members and friends so in case of an unforeseen event they can be reached. BeeSafe app received the Via Bona award, it is a winner of a Slovak startup and has other nominations too [3].

4.	Guardly: This application is developed by a Canadian based company which proposes a new approach to Safety and Security Solutions, it helps people by connecting them to their local securities. The system allows mass notification to up to 500,000 people within a geo targeted area and can be used in conjunction with the indoor positioning system [5].

2.2	User Classes and Characteristics
We will have a spectrum of different types of users. They can be divided into three main categories in respect to the frequency of their use of the app. 

1st class of User:
This user will be using the app on a daily basis by monitoring the areas surrounding her, she will be educated enough to guide herself through the program. This class will most probably be working women who commute daily.
2nd class user: 
This user would on average be using the app twice or thrice a week and would have moderate technological education. To facilitate them, we would be adding a FAQ to help them better understand the app. This class will belong to mostly housewives or someone who is usually accompanied when going out.
3rd class of user:
This user may use the app once in a month or less. These will be the people who maybe don’t have much exposure to technology or are mostly accompanied when outside. To facilitate this user, we will add a short tutorial video to briefly explain how to maneuver through the app and keep themselves secure.

2.3	Design and Implementation Constraints
The proposed system is definitely practical as we have all the resources available. Also building up this module requires the minimum amount of hardware & software that is easily available. So, the proposed system is extremely efficient and practical.
Also, the technology used is easily available and deployed all around the world and there aren’t any constraints as far as the design and implementation stage of the product is concerned.

2.4	Assumptions and Dependencies
Being a mobile app that aims to tangibly bring a benefit to its users, the primary assumption is that all the features we propose would go about making the user feel safer than they do without it. This is a big assumption, as tackling the issue of women's safety brings about a host of complicated issues far beyond what any app can begin to tackle. 
Secondly, we assume that this app not only can help people, but that it will reach people who need it.
Lastly, this application would assume that users would have internet or an SMS package, as it does not offer an independent messaging client.
2.5	Functional Requirements
In this Section of the Project Report, we will be listing all the action the User can take in the app defined as an Actor action which will generate a specific System response. The actions are then divided into two more parts which covers the possibility of an unintended or mis-click action from the User.

2.5.1	UC-Registration   

Table 1: UC-Registration
	UC-Registration
Purpose	Registering in the app
Priority	High
Pre-conditions	User must install the application
Post-conditions	User is registered
Typical Course of Action
S#	Actor Action	System Response
1	Open Registration page	Page Opens
2	Provide his personal information	Fields are filled
3	Click on Signup button	Signup successful is shown
Alternate Course of Action
S#	Actor Action	System Response
1	User enters incomplete information	Error message is shown


2.5.2	UC-Login

Table 2: UC-Login
	UC-Login
Purpose	To login to the application.
Priority	High
Pre-conditions	User must install the application and already be registered.
Post-conditions	User is logged in.
Typical Course of Action
S#	Actor Action	System Response
1	Open Login page	Page Opens
2	Provide his personal information	Fields are filled
3	Click on Login button	Login successful is shown
Alternate Course of Action
S#	Actor Action	System Response
1	User enters incomplete or incorrect information	Error message is shown







2.5.3	UC-Update Profile

Table 3: UC-Update Profile
	UC-Update Profile
Purpose	Updating user information
Priority	Low
Pre-conditions	User must install the application and be logged in
Post-conditions	User information is changed
Typical Course of Action
S#	Actor Action	System Response
1	Open Profile data from settings.	Page Opens
2	Change required data	Fields are filled
3	Click on Update button	Update successful is shown
Alternate Course of Action
S#	Actor Action	System Response
1	User enters incomplete information	Error message is shown








2.5.4	UC-Save Contact

Table 4: UC- Save Contact
	UC-Save Contact
Purpose	Saving a contact
Priority	High
Pre-conditions	User must be logged in
Post-conditions	Contact is saved
Typical Course of Action
S#	Actor Action	System Response
1	Open Contacts	Page Opens
2	Click on add contact	Users contacts are opened
3	Select a contact	Contact is selected
4	Click on save button	Contact is saved
Alternate Course of Action
S#	Actor Action	System Response
1	User does not click on any contact	Save button is greyed out






2.5.5	UC-Send Alert

Table 5: UC-Send Alert
	UC-Send Alert
Purpose	Sending an alert to a contact
Priority	High
Pre-conditions	User must be logged in and have internet access
Post-conditions	User is sent an alert
Typical Course of Action
S#	Actor Action	System Response
1	Open desired contact name	Contact Page Opens
2	Click on send alert button	Alert is sent
Alternate Course of Action
S#	Actor Action	System Response
1	User sends alert without internet access	User is shown an error message









2.5.6	UC-Save Driver Record

Table 6: UC-Save Driver Report
	UC-Save Driver Report
Purpose	Saving a driver in apps history
Priority	High
Pre-conditions	User must have a booking on a ridesharing application
Post-conditions	Driver history is saved
Typical Course of Action
S#	Actor Action	System Response
1	User clicks on add driver page	Page Opens
2	Enters the driver’s information	Fields are filled
3	Click on save button	Saved successfully is shown
Alternate Course of Action
S#	Actor Action	System Response
1	User enters incomplete information	Error message is shown








2.5.7	UC-View Driver Reports

Table 7: UC-View Driver Reports
	UC-View Driver Report
Purpose	Seeing a report of a driver
Priority	High
Pre-conditions	User must be logged in
Post-conditions	Review is registered
Typical Course of Action
S#	Actor Action	System Response
1	User opens view review page	Page Opens
2	User submits a review	Successful message is shown
Alternate Course of Action
S#	Actor Action	System Response
1	Internet is not available	Error msg is shown










2.5.8	UC-See Threat Area

Table 8: UC-See Threat Area
	UC-See Threat Area
Purpose	Seeing the threat s map of an area
Priority	High
Pre-conditions	User must be logged in
Post-conditions	Threat map is shown
Typical Course of Action
S#	Actor Action	System Response
1	User clicks on see reports	Page Opens
2	User searches for their city	City reports are shown
Alternate Course of Action
S#	Actor Action	System Response
1	Internet connection is not available	Error message is shown









2.5.9	UC-Submit Area Report

Table 9: UC-Submit Report
	UC-Submit Area Report
Purpose	Submitting a review of an area
Priority	High
Pre-conditions	User must be logged in
Post-conditions	Review is registered
Typical Course of Action
S#	Actor Action	System Response
1	User opens submit review page	Page Opens
2	User submits a review	Successful message is shown
Alternate Course of Action
S#	Actor Action	System Response
1	GPS is disabled	User is prompted to enable GPS









2.5.10	UC-Hide App 

Table 10: UC-Hide App
	UC-Hide App
Purpose	Hiding the application from drawer
Priority	High
Pre-conditions	User must be logged in
Post-conditions	App is hidden
Typical Course of Action
S#	Actor Action	System Response
1	Click on hide application button	Application is hidden
Alternate Course of Action
S#	Actor Action	System Response
1		









2.6	Use Case Diagram
The following Use Case Diagram is a high-level representation of all the different use cases presented in tabular form in the previous section. 

 
fig (1) Use Case diagram  
2.7	Nonfunctional Requirements
In this section of the report, we will focus on the operational requirements of the application rather than the set behaviors we have implemented such as;

2.7.1	Performance Requirements
Table 11: Performance Requirements

 
 
Para
#	 
Initial Requirements
 
 
0	
App “should” be supported on all versions of Android above Android 6.0.
 
1	 
App “should” have the same startup time no matter how it is toggled on.
 
2	 
User “should” be able to view saved histories of their past rides on ridesharing services without the internet.
3	User ‘’shall’’ be able to save contacts of friends and family member







2.7.2	Safety Requirements.

                                               Table 12: Safety Requirements


Para
#	 
Initial Requirements
  
0	
User ‘’shall’’ be able to select what permissions the application has.
 
1	 
User “shall” use a secure password.
 
2	 
User “should” only provide accurate reviews of any threats they have encountered.
3	User “should” use the hide application feature if having the application is dangerous












2.7.3	Security Requirements

                                        Table 13:  Security Requirements

Para
#	 
Initial Requirements
  
0	
User ‘’shall’’ be able to select what permissions the application has.
 
1	 
App “shall” secure and hash user passwords and emails.
 
2	 
App “will not” use any user data for advertising that is not directly a part of Google Ads.
3	App ‘’will not” collect any user data if ads have been disabled.
 
4	 
App “cannot” be opened unless the user has specified a predetermined password or pattern.










2.7.4	Additional Software Quality Attributes

                                Table 14: Additional Software Quality Attributes

Para
#	 
Initial Requirements
  
0	
App “should” always be able to login the user
 
1	 
App “shall” always send a threat message when prompted by the user.
 
2	 
App “will not” sign in the user unless their details are correct
3	App ‘’will” always save the current driver.


2.8	Other Requirements
There are no other requirements for the application.








Chapter 3.	System Design

3.1	Application and Data Architecture
 
 
fig (2).   Component Diagram 

This Component Diagram represents the structure of our project. There is a basic login/Registration setup to authenticate the users before the app can be used as it contains sensitive personal information, the review system is a sophisticated implementation of a rating system which caters to the overall threat score and the history of drivers of popular pickup apps such as Careem and Uber. The alert text set by the user is shared to the default messaging app after required permissions have been granted no specific user info is shared to a third party or saved without consent of the user.

 
 fig (3). Activity Diagram

This activity diagram represents the behavioral aspect of our project. We tried to keep it as simple as possible as the main purpose of the app is to be used in high priority situations hence if the user makes a mistake, they shouldn’t be penalized in terms of time, we did this by keeping simple paths and high-level navigation which even an inexperienced user can easily navigate through.




3.2	Component Interactions and Collaborations
 
			    Fig (4)    Collaboration Diagram 


This is the collaboration diagram which represents how the different components of our project work together. It can be seen the first the user is authenticated and after that can use Alert or Report. In case of Report a form will be filled which will be saved to the database and in case of alert a message will be sent to the registered alert contact.  










3.3	System Architecture 

 
fig (5) System Architecture Diagram

We have a sophisticated System Architecture to fulfill our user requirements. We have two types of Storages being used continuously. Local Storage is managed by the user and is used for saving driver records and emergency contacts as this is deemed crucial information in all cases and updates such as real time news and threat scores are just a click away in Firebase Realtime storage managed by the developers. 

3.4	Architecture Evaluation	
So, in this project we used Android Studio for our project development as it has great visualization of the XML part of the project and provides code hints, a great debugging mode which are very useful for new programmers all while being free of charge. We also used REST API to retrieve information from http, in our experience it proved to be simpler than WEB API, used less resources which overall increased performance but we did feel the need to make several calls to retrieve data which in contrast to using JAVA API would have been more compact. We also decided to use Firebase as our basic database to store our reviews and used a basic free plan which gave us access to a wide range of services but had limited data migration.

3.5	Component-External Entities Interface
There is an option to remove ads hence a credit card verification system is in place but the payment is to be routed to the account of charitable foundations as the project is a service towards humanity so there would be no need to save any personal info of the user as there is nothing left to buy after removing ads. Other than that, a basic integration of firebase is implemented to securely transfer all data in a database. 

3.6	Screenshots/Prototype 

3.6.1	Workflow
The following diagram is a high-level representation of the workflow of the app which shows the flow of data and user movement through the app. The data flows through three main channels to fulfill functions Alert, Review and Threat Area.


 
fig (6) Workflow 

3.6.2	Screens 
Following are the screenshots from our application.


 	

This is our app's Sign-Up screen. We ask for some generic data which is required to distinguish users and we recommend accurate information as it can be detrimental in case of an emergency.	

7.1 Sign Up Screen


 	







This is our Login screen, we have added two different means of authentication, first Google+ sign in which uses your already signed in accounts for an easy and fast authentication and second a generic email and password login for those who take online security very seriously and don't want to use their own google account.	

7.2 Login Screen




 	





This is the app's home screen, which showcases all our primary functions, it greets our User in this case “Usama” and provides all functionality at one click, saving precious time.	

7.3 Home Screen



 	







When you click on live location you will be prompted to a map fragment which zooms in to your current location and at the bottom there is a share location button with which you can send your location to anyone you want.	

7.4 Live Location


 	







View Threat areas is the gem in our app which you will be using daily, whenever you are going somewhere and want to check its activity, just simply use this function.	

7.5 View Threat Areas





 	




.
There are two things you can do in the Reports section: either submit a new one or view the previous submissions for context	

7.6 Clicking on Reports
 	





You will be prompted to fill out these required fields which will on clicking the submit button would also ask you to rate your experience and after that save your report to our Realtime database system for further processing.	

7.7 New Area Report




 	





This is a recycler view implementation of all the reports the users have submitted, they can be filtered by city name and on click an exact location will be shown on the map.	

7.8 View Area Reports





 	














This feature helps users who want to hide the apps icon from the app drawer due to any reason considering the nature of our app.
	

7.9 Hide App




 
This is the news section, where we feed the user all the current information, we get through our implementation of a web scraper on which we set trending tags to keep the info up to date and relevant.
7.10 News View





 	







	
You will be prompted to fill out these required fields which will on clicking the submit button would also ask you to rate your experience and after that save your report to our Realtime database system for further processing.	

7.11 New Driver Report



 	




	





		
This is a recycler view of the user submitted driver reports which can be filtered by the respective car number.		
			

7.12 View Driver Reports




 	





	
This is our FAQ with precise and easy to understand answers for the common user questions.	

7.13     FAQ






3.7	Other Design Details

This is a minimal app in which we prioritized maximized ease of use, we provided extra space as padding in responsive textbox in the app so in case of a magnifier being used on top of it the text would not be distorted and would remain meaning full to help disabled users, but in case of a screen size below 5 inches some of the fragments may appear as a scroll view. We chose this design as a minimalistic design loads faster and doesn’t overwhelm the user [2].
 
Chapter 4.	Test Specification and Results

4.1	Test Case Specification

Table 15: TC-1 Registration
Identifier	TC-1
Related requirements(s)	UC-Registration
Short description	Registering a user in the application
Pre-condition(s)	User has the app installed and has an active internet connection
Input data	Name, Email, Password
Detailed steps	Enter all information in provided text fields then click Register
Expected result(s)	Registration successful message is shown
Post-condition(s)	User is registered.
Actual result(s)	Registration is successful
Test Case Result	Registration is successful










Table 16: TC-2 Login
Identifier	TC-2
Related requirements(s)	UC-Login
Short description	Logging a user into the application
Pre-condition(s)	User is already registered and has an internet connection.
Input data	Name, Email, Password
Detailed steps	Enter all information in provided text fields then click Login
Expected result(s)	Login successful message is shown
Post-condition(s)	User is Logged in.
Actual result(s)	Login is successful
Test Case Result	Login is successful
 













Table 17: TC-3 Update Profile
Identifier	TC-3
Related requirements(s)	UC-Update Profile
Short description	User can change his information
Pre-condition(s)	User must be logged in and have an active internet connection
Input data	Name, Email, Password
Detailed steps	Enter all information in provided text fields then click Update
Expected result(s)	Update successful message is shown
Post-condition(s)	User information is changed
Actual result(s)	User information is changed
Test Case Result	Registration is successful












Table 18: TC-4 Save Contact
Identifier	TC-4
Related requirements(s)	UC-Save Contact
Short description	User can save a contact to send distress messages to
Pre-condition(s)	User is logged in, has internet access 
Input data	
Detailed steps	Open contacts, click on add contact then select a contact
Expected result(s)	Saved successful message is shown
Post-condition(s)	Contact is saved
Actual result(s)	Saved successful message is shown
Test Case Result	Saved successful message is shown














Table 19: TC-5 Send Alert
Identifier	TC-5
Related requirements(s)	UC-Send Alert
Short description	Sending an alert to a saved contact
Pre-condition(s)	User must be logged in and have internet access
Input data	
Detailed steps	Open desired contact name and click on send alert button
Expected result(s)	Alert sent message is shown
Post-condition(s)	Contact is sent a message
Actual result(s)	Contact is sent a message
Test Case Result	Contact is sent a message














Table 20: TC-6 Save Driver Record
Identifier	TC-6
Related requirements(s)	UC-Save Driver Record
Short description	Driver record is saved
Pre-condition(s)	User must have a booking on a ridesharing application
Input data	Driver name, Car number, additional notes
Detailed steps	Enter all information in provided text fields then click Save
Expected result(s)	Save successful message is shown
Post-condition(s)	Driver history is saved
Actual result(s)	Driver history is saved
Test Case Result	Driver history is saved














Table 21: TC-7 Threat Areas
Identifier	TC-7
Related requirements(s)	UC-See Threat Areas
Short description	To see the threat Areas
Pre-condition(s)	User must be logged in
Input data	
Detailed steps	User clicks on see reports and views the available reports
Expected result(s)	Reports are shown
Post-condition(s)	Threat score is shown
Actual result(s)	Threat score is shown
Test Case Result	Threat score is shown














Table 22: TC-8 Submit Area Review
Identifier	TC-8
Related requirements(s)	UC-Submit Area Review
Short description	User can submit a review of an area
Pre-condition(s)	User must be logged in
Input data	Name, location, time of day, report information
Detailed steps	User opens submit review page; user then submits a review
Expected result(s)	Review registered message is shown
Post-condition(s)	Review is registered
Actual result(s)	Review is registered
Test Case Result	Review is registered
 













Table 23: TC-9 View Driver Report
Identifier	TC-9
Related requirements(s)	UC-View Driver Report
Short description	To check reviews of a driver
Pre-condition(s)	User must be logged in
Input data	Car Number
Detailed steps	User opens View driver details and views the required details
Expected result(s)	Review is shown
Post-condition(s)	Description is viewed
Actual result(s)	Description is viewed
Test Case Result	Description is viewed
      













Table 24: TC-10 Hide App
Identifier	TC-10
Related requirements(s)	UC-Hide App
Short description	Application is hidden from the application drawer
Pre-condition(s)	User is logged in and android 9 or below
Input data	
Detailed steps	Click on hide application button
Expected result(s)	Hide successful message is shown
Post-condition(s)	Application is hidden
Actual result(s)	Application is hidden
Test Case Result	Application is hidden











4.2	Summary of Test Results
We conducted a series of tests on different devices (Virtual Emulators) to check if the app is as optimized as it should be, during testing we found errors and resolved them simultaneously, some were harder to remove than others which took a lot of time. 


























Table 25: Summary of All Test Results
Module Name	Test cases run	Number of defects found 	Number of defects corrected so far	Number of defects still need to be corrected
Registration	TC-1	0	0	0
Login	TC-2	0	0	0
Update Profile	TC-3	0	0	0
Save Contact	TC-4	1	1	0
Send Alert	TC-5	1	1	0
Save Driver Record	TC-6	1	1	0
See Threat Area	TC-7	0	0	0
Submit Area Review	TC-8	1	1	0
See Driver Review	TC-9	3	3	0
Hide App	TC-10	0	0	0
Complete Application	TC- 1-10	7	7	0







Chapter 5.	Conclusion and Future Work

5.1	Project summary
This project attempted to tackle the problem of women’s safety from two angles. To help women avoid dangerous places and situations in the first place, and then helping them if they did find themselves in such a situation. In addition, it was supposed to mask the fact that women were using such an application to begin with. 

In developing these solutions, we asked both women we knew and ran a small survey asking other women of the kinds of features they would want in an application like this. The results of this showed that our application would need many, many features to even begin to tackle this complex issue. Many more of these issues aren’t solvable by any kind of application at all. All the same, our application does provide more than any competing application. 

5.2	Problems faced and lessons learned
The key problem developing this application was keeping up the motivation that this kind of application would be able to help someone. In some ways, developing an application like this almost feels like it makes light of the issues that many women face, providing them with a token solution that doesn’t help them. During our search however, we did find many stories of women who were in households so abusive that they couldn’t download such an application at all as they have been kept as prisoners in their own homes for years e.g., a woman in Hafizabad was kept locked in her house for more than 10 years [6] and in contrast many are kidnapped from their houses in similar cases we saw earlier this year when many non-Muslim women were kidnapped and forced to convert [1]. These women neither had the technology or the know-how to hide their attempts to seek help. It is then that we decided to both prioritize certain key features, while also making sure this app barely leaves a footprint on a user’s device.

5.3	Future work
An application like this is meant to be an ever-evolving process. There are several features that we considered for the application beforehand but decided to cut in favor of getting the most key features out on time. In the future we will add these features:

●	Pinging a user when they enter an area someone else submitted a report for recently.
●	Allowing users to rate certain users based on their reliability, then weighing their reviews more when assessing an area.
●	Integrating the application with current law enforcement.
●	Making a version of the application that is much easier to use and is available in Urdu.
●	Providing links to most recent relevant news articles about an area.
●	implementing classes of threats, so each threat generates a different response.  
References
References from the internet;
Alphabetically ordered with respect to title of topic.



[1] Mike Thomson, Abducted, shackled and forced. https://www.bbc.com/news/stories-56337182 

[2] Anastasia Diachenko, App Essential with a Minimal Design. https://ugem.design/blog/minimal-app-design 

[3] Wikipedia contributors, BeeSafe. https://en.wikipedia.org/w/index.php?title=BeeSafe&oldid=994321844 

[4] Wikipedia contributors, Domestic violence in Pakistan. https://en.wikipedia.org/w/index.php?title=Domestic_violence_in_Pakistan&oldid=1025095907 

[5] Wikipedia contributors, Guardly. https://en.wikipedia.org/w/index.php?title=Guardly&oldid=1023669203

[6] Amir Kayani, Hafizabad police rescue woman held captive for 10 years by brothers over inheritance dispute. https://www.dawn.com/news/1503867 

[7] Wikipedia contributors, Life360.https://en.wikipedia.org/w/index.php?title=Life360&oldid=1020854939

[8] Wikipedia contributors, Noonlight. https://en.wikipedia.org/w/index.php?title=Noonlight&oldid=952559296

[9] Dawn editors, Pakistan ranked fourth among worst countries for women. https://www.dawn.com/news/1373623

[10] Myra Imran, Report on violence against women statistics in 2020 launched. https://www.thenews.com.pk/print/801343-report-on-violence-against-women-statistics-in-2020-launched 









Appendix A	Glossary

We for the most part kept the language used in the document simple and precise,
There were some abbreviations used;

UC	– Use Case
TC	– Test Case
FAQ 	– Frequently Asked Questions 


Appendix B	Deployment/Installation Guide
This is a standalone application hence you only need the .apk file to install and use the app but for the complete functionality we would recommend that the device has an active internet connection.


Appendix C	User Manual
This app is made to be used in stressful situations hence we kept our UI as user friendly as possible, but still we understand the need to provide a User Manual as not everyone is accustomed to technology and a Manual also help the user to understand all the features of the app as well hence the app has a self-help section with which users can help themselves and still if that’s not enough we have prepared a video going through all the functionality of the app which will be available to the users.

 
 
 
 


