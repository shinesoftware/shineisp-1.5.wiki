ShineISP uses the GoalioMailService module in order to set the email in outbound. In order to set your SMTP credentials you have to open the goaliomailservice.local.php file located at /config/autoload/goaliomailservice.local.php and edit the array item host, username, password.

```php
$settings = array(
    'transport_class' => 'Zend\Mail\Transport\Smtp',
    'options_class' => 'Zend\Mail\Transport\SmtpOptions',
    'options' => array(
        'host' => 'YOUR_SMTP_SERVER',
        'connection_class' => 'login',
        'connection_config' => array(
            'ssl' => 'tls',
            'username' => 'YOUR_USERNAME',
            'password' => 'YOUR_PASSWORD'
        ),
        'port' => YOUR_SERVER_PORT
    )
);
```

### Links
- GoalioMailService https://github.com/goalio/GoalioMailService