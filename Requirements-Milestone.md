Defined below are the requirements for the StyleMail project. Requirements have been listed in the general order we would implement them. Because the requirements are organized by individual design from the Design Milestone, whole numbers in the Requirements Milestone represent an individual design from the Design Milestone and therefore features are grouped by design. When content from the [Design Milestone](https://github.com/SCCapstone/StyleMail/wiki/Design-Milestone) is mentioned in the requirements, the design mockup referenced is linked. Images of the design mockups have also been embedded for convenient reference.  

Proof of Concept requirements have been **bolded** below and have been added to the repo as issues with label:enhancement, milestone:Proof of Concept.  

# 0. **Housekeeping**  
0.1. **Deploy app to Google Cloud Platform**  
0.2. **Incorporate Bootstrap into the user interface of the web application**  
0.3. **Implement Firebase as the backend of the web application**  

# 1. **Home Page**  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/Home.jpg" height=1161 width=675/>  

1.1. **Users will be able to be linked to sign into their account via a button (which will navigate to the [Sign In](https://github.com/SCCapstone/StyleMail/blob/master/login.jpg) page)**  
1.2. **Users will be able to be linked to create a new account via a button (which will navigate to the [Sign Up](https://github.com/SCCapstone/StyleMail/blob/master/login.jpg) page)**  
1.3. **Users will be able to be linked to the [Contact Us](https://github.com/SCCapstone/StyleMail/blob/master/helpcontact.jpg) page**  
1.4. **Users will be able to be linked to the [Help](https://github.com/SCCapstone/StyleMail/blob/master/helpcontact.jpg) page**  
1.5. **Users will be able to view preview images of a few sample templates that could be created using StyleMail**  
1.6. **Users will be able to read a small paragraph summary of StyleMail’s main features**  

# 2. **Sign In / Sign Up Page**  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/login.jpg" height=1197 width=571/>  

2.1. **Users can sign in (their credentials will be verified with those in the Firebase database)**  
2.1.1. **Users will sign in with an email address from first creating account**  
2.1.2. **Users will sign in with password from first creating account**  
2.1.3. **Users will also have the option to sign in with their Google, Facebook, or Twitter account**  
**2.1.4. Users will have an option to create an account (which will navigate to the Sign Up page) or click on the forgot password link (which will send the user an email containing a link to reset their password)**  
2.2. **Users can create an account (their information will be stored as a new user in the firebase database)**  
2.2.1. **Users will enter their first name**  
2.2.2. **Users will enter their last name**  
2.2.3. **Users will enter a valid email address (will be checked for validity)**  
2.2.4. **Users will enter a valid phone number (will be checked for validity)**  
2.2.5. **Users will enter a birth date (only users 13 years or above will be allowed to create an account)**  
2.2.6. **Users will enter a valid password (must be at least 6 characters in length and include one uppercase letter or one numeric character for added security)**  
2.2.7. **Users can use either use their Facebook, Google, or Twitter accounts to create an account**  
2.2.8. **Users must agree to StyleMail’s Terms of Use and Privacy Policy**  
2.2.8.1. **[Terms of Use](https://github.com/SCCapstone/StyleMail/blob/master/termsofuse.PNG) and [Privacy Policy](https://github.com/SCCapstone/StyleMail/blob/master/termsofuse.PNG) pages will be linked**  
2.2.9. **Users can use the sign in link (which will navigate them to the [Sign In](https://github.com/SCCapstone/StyleMail/blob/master/login.jpg) page) if they navigated to the wrong page.**  
2.3. **Users can reset their password (if they signed up with a non Gmail/Facebook/Twitter account-these accounts would require the user to change their password with those respective services, not through StyleMail; Firebase will send a password recovery email)**  
2.3.1. **Users will enter email address to have reset password link and instructions on resetting their password to their email account**  
2.3.2. **Users will be able to click on the Create Account page if they navigated to the wrong page (which will navigate them to the [Sign Up](https://github.com/SCCapstone/StyleMail/blob/master/login.jpg) page)**  

# 3. Profile Edit Page  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/profileedit.PNG" height=1188 width=645/>  

3.1. Users can edit their account information and credentials that are stored in the firebase database  
3.2. Users can change/view their first and last name  
3.3. Users can change/view their email (if they signed up with a non Gmail/Facebook/Twitter account)  
3.3.1. Users can add additional emails to their account to send mail from (to separate between work and personal accounts)  
3.4. Users can change/view phone number  
3.5. Users can change/view country  
3.6. Users can change/view profile picture  
3.7. Users can check account activity (login dates and times, dates and times their StyleMail account sent emails and to which email addresses)  
3.8. User can return to the [Templates List](https://github.com/SCCapstone/StyleMail/blob/master/templateslist.jpg) page  

# 4. Privacy Policy & Terms of Use Pages  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/termsofuse.PNG" height=1182 width=254/>  

4.1. Privacy Policy  
4.1.1. Users will be able to read about what information is collected through StyleMail  
4.1.1.1. Information collected includes, but is not limited to: first name, last name, email, birthday, country, profile picture, Google/Facebook/Twitter information, IP address/location of where StyleMail is being used  
4.1.2. Users will be able to read how their information is used  
4.1.2.1. To provide, maintain, and improve the StyleMail editor  
4.1.2.2. To control unauthorized use  
4.1.2.3. To analyze trends/patterns of user interaction with StyleMail  
4.1.3. Users can view their controls and choices of StyleMail  
4.1.3.1. User may opt-out of the services  
4.1.3.2. User may edit their communication preferences  
4.1.3.3. User may block cookies  
4.1.4. Users can view any added changes to privacy policy statement  
4.1.5. Users will view the consent and acceptance of privacy policy statement  
4.1.6. Users will be able to click on the [Contact Us](https://github.com/SCCapstone/StyleMail/blob/master/helpcontact.jpg) page link for further communication  
4.2. Terms of Use  
4.2.1. Users will be able to view the Terms condition  
4.2.1.1. Signing up for StyleMail entails agreeing to the Terms  
4.2.1.2. Term will continue as long as account is active/not-terminated  
4.2.2. Users will be able to view terms of closing your account  
4.2.2.1. Acknowledgement that if account is terminated, user account may be permanently deleted  
4.2.3. Users will be able to view information regarding term changes  
4.2.3.1. If there is a change, users will be notified by the last email address used for the account  
4.2.4. Users will be able to view terms regarding account and password  
4.2.4.1. StyleMail is not responsible for any losses/stolen account information  
4.2.5. Users will be able to view terms relating to account disputes  
4.2.5.1. Users’ may be subject to their account suspended in the case of a dispute  
4.2.6. Users will be able to follow the link to the [Privacy Policy](https://github.com/SCCapstone/StyleMail/blob/master/termsofuse.PNG) page  
4.2.7. Users will be linked to the [Contact Us](https://github.com/SCCapstone/StyleMail/blob/master/helpcontact.jpg) page for further communication  

# 5. Help/Contact Page  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/helpcontact.jpg" height=1192 width=1345/>  

5.1. Users can fill out the contact form with the following information: (Emails sent to site admin using EmailJS javascript library)  
5.1.1. User’s first name  
5.1.2. User’s last name  
5.1.3. User’s email  
5.1.4. User’s message/question  
5.1.5. Any additional comments  
5.2. Users can choose from preselected reasons for contacting  
5.2.1. User may have an issue with template/website  
5.2.2. User may need more information  
5.2.3. User may be requesting template that we do not offer  
5.2.4. User may choose the “Other” option  
5.3. Users can see contact information for StyleMail  
5.3.1. StyleMail’s Phone Number will be listed  
5.3.2. StyleMail’s address for mailing/funding will be listed  
5.3.3. StyleMail’s email address will be listed  
5.4. Users will be able to navigate to the [All Templates](https://github.com/SCCapstone/StyleMail/blob/master/templateslist.jpg) menu page from this page  
5.5. Users will be able to navigate to the [Saved Templates](https://github.com/SCCapstone/StyleMail/blob/master/savedtemplates.PNG) menu page from this page via a navigation bar  
5.6. Users will be able to navigate to the [Contact](https://github.com/SCCapstone/StyleMail/blob/master/helpcontact.jpg) menu from this page via a navigation bar  
5.7. Users will be able to navigate to the [Profile Edit](https://github.com/SCCapstone/StyleMail/blob/master/profileedit.PNG) page from this page via a navigation bar  
5.8. Users will be able to sign out of their StyleMail account from this page using the navigation bar  

# 6. Saved Templates Page  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/savedtemplates.PNG" height=792 width=1495/>  

6.1. Users will be able to jump to the [Template Customization](https://github.com/SCCapstone/StyleMail/blob/master/templatecustomization.jpg) page for any of their saved templates  
6.2. Users will be able to delete saved templates directly from the saved templates page (CRUD)  
6.3. Users will be able to search for a saved template by its title using a search bar  
6.4. Users will be able to sort saved templates by the date they were saved to the user’s account  
6.5. Users will be able to see the title of each saved template and the date it was saved  
6.6. Users will be able to navigate to the Activity section of the [Profile Edit](https://github.com/SCCapstone/StyleMail/blob/master/profileedit.PNG) page to see a log of which templates were sent by date and time  
6.7. Users will be able to navigate to the [All Templates](https://github.com/SCCapstone/StyleMail/blob/master/templateslist.jpg) menu page from this page  
6.8. Users will be able to navigate to the [Saved Templates](https://github.com/SCCapstone/StyleMail/blob/master/savedtemplates.PNG) menu page from this page via a navigation bar  
6.9. Users will be able to navigate to the [Contact](https://github.com/SCCapstone/StyleMail/blob/master/helpcontact.jpg) menu from this page via a navigation bar  
6.10. Users will be able to navigate to the [Profile Edit](https://github.com/SCCapstone/StyleMail/blob/master/profileedit.PNG) page from this page via a navigation bar  
6.11. Users will be able to sign out of their StyleMail account from this page using the navigation bar  

# 7. Template List Page  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/templateslist.jpg" height=1123 width=1183/>  

7.1. Users will have the option to create a blank template  
7.2. Users will be able to search for StyleMail templates by their title via a search bar  
7.3. Users will be able to view already generated template samples  
7.4. Templates will be listed in a grid with their titles and an image thumbnail as a preview  
7.5. Clicking on the thumbnail of a template will open the template in the [Template Customization](https://github.com/SCCapstone/StyleMail/blob/master/templatecustomization.jpg) page where the user will be able to customize the template before emailing, printing, or saving  
7.6. Users will be able to navigate to the [All Templates](https://github.com/SCCapstone/StyleMail/blob/master/templateslist.jpg) menu page from this page  
7.6. Users will be able to navigate to the [Saved Templates](https://github.com/SCCapstone/StyleMail/blob/master/savedtemplates.PNG) menu page from this page via a navigation bar  
7.8. Users will be able to navigate to the [Contact](https://github.com/SCCapstone/StyleMail/blob/master/helpcontact.jpg) menu from this page via a navigation bar  
7.9. Users will be able to navigate to the [Profile Edit](https://github.com/SCCapstone/StyleMail/blob/master/profileedit.PNG) page from this page via a navigation bar  
7.10. Users will be able to sign out of their StyleMail account from this page using the navigation bar  

# 8. Template Share Page  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/Sharesave.PNG" height=936 width=1304/>  

8.1. User will be able to send StyleMail creations through email (Emails sent using the EmailJS javascript library)  
8.1.1. User will directly enter recipient email addresses that will be receiving the creation (separated by a delimiter such as a semicolon)  
8.1.2. User will be notified via a pop-up notification when the email containing the StyleMail creation was sent successfully to the defined recipient(s)  
8.2. User will be able to download StyleMail creation as a PDF file  
8.3. User will be able to print their StyleMail creation  
8.4. Users will be able to navigate to the [All Templates](https://github.com/SCCapstone/StyleMail/blob/master/templateslist.jpg) menu page from this page  
8.5. Users will be able to navigate to the [Saved Templates](https://github.com/SCCapstone/StyleMail/blob/master/savedtemplates.PNG) menu page from this page via a navigation bar  
8.6. Users will be able to navigate to the [Contact](https://github.com/SCCapstone/StyleMail/blob/master/helpcontact.jpg) menu from this page via a navigation bar  
8.7. Users will be able to navigate to the [Profile Edit](https://github.com/SCCapstone/StyleMail/blob/master/profileedit.PNG) page from this page via a navigation bar  
8.8. Users will be able to sign out of their StyleMail account from this page using the navigation bar  

# 9. Template Customization Page  
<img src="https://github.com/SCCapstone/StyleMail/blob/master/templatecustomization.jpg" height=894 width=1242/>  

9.1. Users will be able to customize their chosen template:  
9.1.1. Users will be able to choose a font for the text on their creation  
9.1.2. Users will be able to choose a background color for their creation  
9.1.3. Users will be able to choose a font color for the text on their creation  
9.1.4. Users will be able to choose an image style for their creation  
9.1.5. Users will be able to input the text they would like to appear on their creation in a text area  
9.2. Users will be able to choose to save their customized template (which will navigate them to the [Template Share](https://github.com/SCCapstone/StyleMail/blob/master/Sharesave.PNG) Page)  
9.3. Users will be able to cancel customization (and return to the [Templates List](https://github.com/SCCapstone/StyleMail/blob/master/templateslist.jpg) page)  
9.4. Users will be able to navigate to the [All Templates](https://github.com/SCCapstone/StyleMail/blob/master/templateslist.jpg) menu page from this page  
9.5. Users will be able to navigate to the [Saved Templates](https://github.com/SCCapstone/StyleMail/blob/master/savedtemplates.PNG) menu page from this page via a navigation bar  
9.6. Users will be able to navigate to the [Contact](https://github.com/SCCapstone/StyleMail/blob/master/helpcontact.jpg) menu from this page via a navigation bar  
9.7. Users will be able to navigate to the [Profile Edit](https://github.com/SCCapstone/StyleMail/blob/master/profileedit.PNG) page from this page via a navigation bar  
9.8. Users will be able to sign out of their StyleMail account from this page using the navigation bar  