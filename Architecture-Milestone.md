**1. Is it a SPA or traditional? or a mix? Explain.**  
Our team plans to create a mixture with a SPA being the main functionality of the web app and a few separate web pages not part of the SPA. The user would enter the SPA after clicking the sign-in button. The home page, terms of use/privacy policy page, (list the other stand-alone webpages that aren’t part of the SPA) would be traditional web pages separate from the SPA because they do not utilize the functionality of the SPA. (I will add more and be more specific)  

**2. List of URLs you will implement. Explain any search arguments in English. Link (actual hyperlink) each URL to the page it shows in your Detailed Design milestone.**   
[https://stylemail.app/home](https://github.com/SCCapstone/StyleMail/blob/master/Home.jpg)  
[https://stylemail.app/contact](https://www.figma.com/file/oqx54dGaVBhJMPM2KMDYtE/About-Help-Contact-Page)  
[https://stylemail.app/]()  
[https://stylemail.app/signin](https://github.com/SCCapstone/StyleMail/blob/master/login.jpg)  
[https://stylemail.app/create]()  
[https://stylemail.app/reset]()  
[https://stylemail.app/profile]()  
[https://stylemail.app/privacy]()  
[https://stylemail.app/conditions]()  
[https://stylemail.app/templates]()  
[https://stylemail.app/savedtemplates]()  
[https://stylemail.app/customize]()  
[https://stylemail.app/share]()  

**3. If implementing a REST API, document it. List all methods, parameters, and give an English description of what they do.**  
We do not plan on using REST API. 

**4. The Views of your app. Typically a webpage includes multiple views. For example, this webpage has a Header, Menu, and Content views (at least).**  
### Home Page  
<img id="home" src="https://github.com/SCCapstone/StyleMail/blob/master/home.png" height=512 width=398/>  

### Sign In Page  
<img id="home" src="https://github.com/SCCapstone/StyleMail/blob/master/login.jpg" height=1197 width=571/>  

### Sign Up Page  
<img id="home" src="https://github.com/SCCapstone/StyleMail/blob/master/login.jpg" height=1197 width=571/>  

### Reset Password Page  
<img id="home" src="https://github.com/SCCapstone/StyleMail/blob/master/login.jpg" height=1197 width=571/>  

### Saved Templates Page  
<img id="home" src="https://github.com/SCCapstone/StyleMail/blob/master/login.jpg" height=1197 width=571/>  

### Profile Edit Page  
<img id="home" src="https://github.com/SCCapstone/StyleMail/blob/master/login.jpg" height=1197 width=571/>  

### Template Customization Page  
<img id="home" src="https://github.com/SCCapstone/StyleMail/blob/master/login.jpg" height=1197 width=571/>  

### Contact Page  
<img id="home" src="https://github.com/SCCapstone/StyleMail/blob/master/login.jpg" height=1197 width=571/>  

### Terms of Use/Privacy Policy Page  
<img id="home" src="https://github.com/SCCapstone/StyleMail/blob/master/login.jpg" height=1197 width=571/>  

### Templates List Page  
<img id="home" src="https://github.com/SCCapstone/StyleMail/blob/master/login.jpg" height=1197 width=571/>  

### Template Share/Save Page  
<img id="home" src="https://github.com/SCCapstone/StyleMail/blob/master/login.jpg" height=1197 width=571/>  

**5. The Database schema: set of tables/documents with list of attributes and their types. Describe each table and attribute in English.**  
Profile -- How we define our users  
Name: string -- User’s name  
Email: string -- User’s email address  
Username: string -- user’s username  
Password: string -- user’s password  
Phone Number: string -- user’s phone number  
Birthdate: string -- user’s birthdate  
Unique id?: int? -- internal id created to connect user and templates  
*** figured for these next three logins that they might use their accounts and based on the boolean it could connect to the correctly used account?  
Twitter: boolean -- true/false if user logins in with twitter  
Facebook: boolean -- true/false if user logins in with facebook  
Google: boolean -- true/false if user logins in with google  
Twitter -- User’s Twitter identification  
Login used: boolean -- connect user with their twitter login if used  
Username: string -- user’s twitter username  
Password: string -- user’s twitter password  
Facebook -- User’s Facebook identification  
Login used: boolean -- connect user with their facebook login if used  
Username: string -- user’s facebook username  
Password: string -- user’s facebook password  
Google -- User’s Google identification  
Login used: boolean -- connect user with their google login if used  
Username: string -- user’s google username  
Password: string -- user’s google password  
Saved Templates -- A user’s saved templates  
Unique id: int  -- same as profile id to identify user with their saved templates    
Template id: int -- unique template id created to identify between them  
Template type: string -- description name of template  
Templates -- All available templates  
Template id: int -- unique id created to identify template  
Template type: string -- description name of template  
Saved emails -- Saved emails for each user that they send their StyleMail creations to  
Unique id: int  -- same as profile id to identify user with their saved templates  
Emails: string -- saved email addresses profile used when sending creations  

**6. List of common queries you expect will be needed. Do any of them need to join tables?**  
Show user information  
Show user saved templates - this will join profile and saved templates  
Show all available templates  
Count how many templates are saved for a user - this will join profile and saved templates  
Count how many templates there are in all  
Count how many profiles StyleMail has in all  
Show all emails that profile has sent StyleMail creations to -- join profile and saved emails  