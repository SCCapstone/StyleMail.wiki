# 1. Is it a SPA or traditional? or a mix? Explain.  
The StyleMail web application will be a mixture with a SPA being the main functionality of the web app and a few separate stand-alone web pages not part of the SPA. The entry point for the SPA would be the sign-in button on the home page. After clicking the home button, the user would be taken to the web application, starting with the sign-in page. The home page, terms of use page, privacy policy page, and contact page would be traditional stand-alone web pages separate from the SPA because they do not utilize the functionality of the SPA and are for the most part purely informational, static pages with little to no interactivity (typically buttons that serve as links). The remainder of the pages (sign in, create an account, reset password, edit profile, all templates list, saved templates list, customize template, share template) are associated with a particular user so it is necessary for them to be part of the SPA which is only accessible after logging in.  

# 2. List of URLs you will implement. Explain any search arguments in English. Link (actual hyperlink) each URL to the page it shows in your Detailed Design milestone.   
We have acquired the domain 'stylemail.app' from [Google Domains](https://domains.google/).  
[https://stylemail.app/home](https://github.com/SCCapstone/StyleMail/blob/master/Home.jpg)  
[https://stylemail.app/contact](https://www.figma.com/file/oqx54dGaVBhJMPM2KMDYtE/About-Help-Contact-Page)  
[https://stylemail.app/](https://github.com/SCCapstone/StyleMail/blob/master/Home.jpg) (Also routes to the home page)  
[https://stylemail.app/signin](https://github.com/SCCapstone/StyleMail/blob/master/login.jpg)  
[https://stylemail.app/create](https://github.com/SCCapstone/StyleMail/blob/master/signup.png)  
[https://stylemail.app/reset](https://github.com/SCCapstone/StyleMail/blob/master/resetpw.png)  
[https://stylemail.app/profile](https://github.com/SCCapstone/StyleMail/blob/master/profileedit.PNG)  
[https://stylemail.app/privacy](https://github.com/SCCapstone/StyleMail/blob/master/termsofuse.PNG)  
[https://stylemail.app/conditions](https://github.com/SCCapstone/StyleMail/blob/master/termsofuse.PNG)  
[https://stylemail.app/templates](https://github.com/SCCapstone/StyleMail/blob/master/templateslist.jpg)  
[https://stylemail.app/savedtemplates](https://github.com/SCCapstone/StyleMail/blob/master/savedtemplates.PNG)  
[https://stylemail.app/customize](https://github.com/SCCapstone/StyleMail/blob/master/templatecustomization.jpg)  
[https://stylemail.app/share](https://github.com/SCCapstone/StyleMail/blob/master/Sharesave.PNG)  

# 3. If implementing a REST API, document it. List all methods, parameters, and give an English description of what they do.  
We do not plan on using a REST API because we plan to import and use the [Firebase Web SDK](https://firebase.google.com/products/realtime-database) to use a Firebase Realtime Database within our web application (a JSON Tree document-based database that can be accessed by importing the Firebase SDK without the need of a REST API).  

However, if we were to decide later on to make and use a REST API, here is what our API methods and parameters would look like:  
https://data.stylemail.app/api/v1/users - Get all user data (GET)  
https://data.stylemail.app/api/v1/users/{userid} - Get a specific user's data (GET)  
https://data.stylemail.app/api/v1/create - Create a new record in database (POST)  
https://data.stylemail.app/api/v1/users/update/{userid} - Update a specific user's data (PUT)  
https://data.stylemail.app/api/v1/users/delete/{userid} - Delete a specific user's data (DELETE)  
https://data.stylemail.app/api/v1/templates - Get all templates  
https://data.stylemail.app/api/v1/templates/{templateid} - Get a specific template  
https://data.stylemail.app/api/v1/create - Create a new record in database (POST)  
https://data.stylemail.app/api/v1/templates/update/{templateid} - Update a specific template (PUT)  
https://data.stylemail.app/api/v1/templates/delete/{templateid} - Delete a specific template (DELETE)  

# 4. The Views of your app. Typically a webpage includes multiple views. For example, this webpage has a Header, Menu, and Content views (at least).  
## Home Page  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/home.png" height=498 width=640/>  

## Sign In Page  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/login.png" height=469 width=640/>  

## Sign Up Page  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/signup.png" height=549 width=640/>  

## Reset Password Page  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/resetpw.png" height=452 width=640/>  

## Saved Templates Page  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/savedtemplates.png" height=375 width=640/>  

## Profile Edit Page 1  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/profile1.png" height=308 width=640/>  

## Profile Edit Page 2  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/profile2.png" height=305 width=640/>  

## Profile Edit Page 3  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/profile3.png" height=352 width=640/>  

## Profile Edit Page 4  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/profile4.png" height=317 width=640/>  

## Template Customization Page  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/edittemplate.png" height=507 width=640/>  

## Contact Page  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/contact.png" height=542 width=640/>  

## Terms of Use/Privacy Policy Page  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/toupp.png" height=640 width=290/>  

## Templates List Page  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/alltemplates.png" height=568 width=640/>  

## Template Share/Save Page  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/sharesave.png" height=458 width=640/>  

# 5. The Database schema: set of tables/documents with list of attributes and their types. Describe each table and attribute in English.  
**(Bold indicates a node in the JSON tree (Firebase databases are document-based JSON trees)**  

**Profile - How we define our users**  
Name: string - User’s name  
Email: string - User’s email address  
Username: string - user’s username  
Password: string - user’s password  
Phone Number: string - user’s phone number  
Birthdate: string - user’s birthdate  
Unique id: int - internal id created to connect user and templates  
Twitter: boolean - true/false if user logins in with twitter  
Facebook: boolean - true/false if user logins in with facebook  
Google: boolean - true/false if user logins in with google  
**Twitter - User’s Twitter identification**  
Login used: boolean - connect user with their twitter login if used  
Username: string - user’s twitter username  
Password: string - user’s twitter password  
**Facebook - User’s Facebook identification**  
Login used: boolean - connect user with their facebook login if used  
Username: string - user’s facebook username  
Password: string - user’s facebook password  
**Google - User’s Google identification**  
Login used: boolean - connect user with their google login if used  
Username: string - user’s google username  
Password: string - user’s google password  
**Saved Templates - A user’s saved templates**  
Unique id: int  - same as profile id to identify user with their saved templates  
Template id: int - unique template id created to identify between them  
Template type: string - description name of template  
**Templates - All available templates**  
Template id: int - unique id created to identify template  
Template type: string - description name of template  
**Saved emails - Saved emails for each user that they send their StyleMail creations to**  
Unique id: int  - same as profile id to identify user with their saved templates  
Emails: string - saved email addresses profile used when sending creations  

# 6. List of common queries you expect will be needed. Do any of them need to join tables?  
a. Show user information  
b. Show user saved templates - _this will join profile and saved templates_  
c. Show all available templates  
d. Count how many templates are saved for a user - _this will join profile and saved templates_  
e. Count how many templates there are in all  
f. Count how many profiles StyleMail has in all  
g. Show all emails that profile has sent StyleMail creations to - _this will join profile and saved emails_  