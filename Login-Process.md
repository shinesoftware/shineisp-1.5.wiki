This application supports the common modules for the authentication of the users offered by ZfcUser, BjyAuthorize, Hybridauth, ScnSocialAuth, GoalioForgotPassword.

### ZfcUser and bjy-authorize
This module helps you to handle the users in a simple database structure with two main tables:

- user (list of the users)
- user_role (groups of user)
- user_role_linker (join table for roles and users)

The main url path to access to the user module is:
    
    http://www.myshineisp.com/user

By this link your users can login, register, or see their dashboard. 

### How it works?
When a user try to register his account on ShineISP a new record is created in the user table with the main information like username, email, display_name, password, state. Then when a register.post event (Cms/Listeners/UserRegisterListener.php) is dispatched a new record is set in the user_role_linker table. This last record specify the role of the user.

### Simple Registration
The registration form is shown when a user has not the privileges to access to a specific "resource" like a webpage. The user has to write only his/her email and password and it will be redirected directly to his/her dashboard. The password are encrypted by the **crypt** function and saved in the password field of the **user** table.

### Login and BjyAuthorize module
The login process is handled by the ZfcUser module and by the BjyAuthorize module. Every modules as well as the Cms module handle the permissions to the resource using a simple array configuration in the module.config.php.

```php
return array(
    'bjyauthorize' => array(
        'guards' => array(
            'BjyAuthorize\Guard\Route' => array(
                array('route' => 'ROUTEPATH', 'roles' => array('ROLE')),
	    ),
      ),
),
```

### Login Layouts
The registration layout, the login layout, as well as other layouts are customizable by the "override" of the ZfcUser original layout module. The path of the layouts are located at /module/Base/view/zfc-user/user/

### Forgot password?
The restore of the password is handled by the GoalioForgotPassword module that let you offer to your client a way to get a mail message for reset their password with a new one. The path of the mail messages is located at /module/Base/view/goalio-forgot-password/email/forgot.phtml and the layout of the form is located at /module/Base/view/forgot/

### Social Networks
Nowaday the social networks are one of the most important "tool" to grab new users and their services like the "application" are useful to connect our software to get the user data. The module that enable ShineISP to connect itself by the social media are hybridauth and ScnSocialAuth.
These modules handle many adapters that let you free to offer to your clients a way to register and login to your ShineISP website. 

### Set the Social Network application profiles
In order to use the Social Network adapter you have to create in each prefered service an application and then the service will release a "Client Id" and "Secret". Then you have to write the **Client Id** and the "secret" code into your ShineISP application. 

If you don't create or set the following files in ShineISP configuration you will get this error:

    Your application id and secret are required in order to connect to [social media]

For instance, if you need the facebook connection into your ShineISP application you have to create a local file in the /config/autoload/scn-social-auth.local.php and insert the facebook_client_id and the facebook_secret in this way:

```php
$settings = array(
    /**
     * Facebook Client ID
     *
     * Please specify a Facebook Client ID
     */
    //'facebook_client_id' => 'your-client-id',

    /**
     * Facebook Secret
     *
     * Please specify a Facebook Secret
     */
    //'facebook_secret' => 'your-secret',
)
```
Then you have to enable it by the /config/autoload/scn-social-auth.global.php

```php
    /**
     * Facebook Enabled
     *
     * Please specify if Facebook is enabled
     */
    'facebook_enabled' => true,
```

For all the Social Adapters you have to read the ScnSocialAuth documentation. The link is posted below.

### Social Network Layout
The layout of the social network module is located at /module/Base/view/scn-social-auth. 

### Links
These are the main modules used by the ShineISP v.2. We would like thank all the authors and the community for these useful modules:

- ZfcUser https://github.com/ZF-Commons/ZfcUse
- BjyAuthorize https://github.com/bjyoungblood/BjyAuthorize
- Hybridauth https://github.com/hybridauth/hybridauth
- ScnSocialAuth https://github.com/SocalNick/ScnSocialAuth
- GoalioForgotPassword https://github.com/goalio/GoalioForgotPassword

### ShineISP v.2.0 - Registration and Login Module 

here you can see a video preview of the module: http://youtu.be/pm4NdqT0mvQ