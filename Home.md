Welcome to the SpringBoot-WomenForCode wiki!

			           PROJECT: WOMEN FOR CODE                            14/02/2017
Functionality of Code : 
1.	Writes a UserRequest with firstName and lastName as “Valentina Tereshkova” to the Mongodb database.

Technical Details of the project:
1.	Spring Boot Microapp
2.	Deployed the Spring boot microapp in the cloud space 
3.	Configured the Spring boot microapp with Jenkins. 
4.	Written Junits for the Code base 
 
women-for-code-0.1.0
PCF : My code in the Pivotal Cloud Foundry space (Space Name: development) 
 

URI Endpoint to hit: 
https://women-for-code.cfapps.io/add

Steps taken
1.	Download and install Jenkins as a service 
2.	Create a build and push it to Git 
3.	In Jenkins : configure the git repository path 
4.	Define the build configuration as below
 
5.	The configured Jenkins build looks like below: 

 


Project Blockers: Unable to configure Mongdb on the pcf cloud as I have to pay as I use it. 
The project works with an individual set up of mongodb on your local machine. 



Links: 
Github Code base link: 
https://github.com/sanikaj/SpringBoot-WomenForCode


