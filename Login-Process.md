This application supports the common modules for the authentication of the users offered by ZfcUser, bjy-authorize, hybridauth, scn-social-auth.

### ZfcUser and bjy-authorize
This module helps you to handle the users in a simple database structure with two main tables:

- user (list of the users)
- user_role (groups of user)
- user_role_linker (join table for roles and users)

When a user try to register his account on ShineISP a new record is created in the user with main information like username, email, display_name, password, state. Then when a register.post event (Cms/Listeners/UserRegisterListener.php) is dispatched a new record is set in the user_role_linker table. This last record specify the role of the user.

### Registration
The registration form is shown when a user has not privileges to access to a specific "resource" like a webpage. The user has to input only his/her email and password and it will be redirected directly to his/her dashboard. 

### Login Layouts
The registration layout, the login layout, as well as other layouts are customizable by the "override" of the ZfcUser original layout module. The path of the layouts are located at /module/Base/view/zfc-user/user/

### Social Networks
Nowaday the social networks are one of the most important "tool" to grab new users and their services like the "application" are useful to connect our software to get the user data. The module that enable ShineISP to connect itself by the social media are hybridauth and scn-social-auth.
These modules handle many adapters that let you free to offer to your clients a way to register and login to your ShineISP website. 

### Social Network Layout
The layout of the social network module is located at /module/Base/view/scn-social-auth. 

