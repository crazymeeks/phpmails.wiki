**Welcome to the phpmails wiki!**  
  
**PHP Mail**  
Send email using Sendgrid. Gmail will be supported soon!  
  
**What's new?  **  
* You can now add cc and bcc when sending an email.  
  

**Requirements**
PHP 5.3 or > 
  
**Installation**  
1. Install using composer  
`composer require crazymeeks/phpmails  dev-master`  
  
If this command fails, copy this code in `autoload` of your `composer.json`  
`"crazymeeks/phpmails": "dev-master"` then execute `composer update` in your cmd/terminal   
  
**Configuration**  
  
**Using dotenv(.env) file**  
Create .env file in the root with the following content: 
`MAILER=sendgrid`  
`MAIL_PROTOCOL=TLS`  
`MAIL_PORT=587`  
`MAIL_API_KEY=yourmailerapikey`  
`MAIL_FROM=emailsender@example.com`  
`USERNAME=username`  
`PASSWORD=password`  
`MAIL_SUBJECT="This subject must enclosed with double quote"`  
  
**How to use?**  
  
Use Crazymeeks\Mailer\MailManager in you class    
`use Crazymeeks\Mailer\MailManager;`  
  
//instantiate the mailer manager  
`$mailer = MailManager::initialize();`  
  
**send email**  
``` 
$mailer->prepare('your.template.email', $data = ['name' => 'John', 'email' => 'johdoe@example.com'], function($mail){  
 	$mail->to('user1@gmail.com')  
 		 ->cc('user1@gmail.com', 'user2@gmail.com')  
 		 ->bcc('user3@gmail.com', 'user4@gmail.com')  
 		 ->category(array('My SendGrid mail category'))  
 		 ->subject('Test email');  
 })->mailsend();
```  
  

**prepare() method requires 2 parameters.**  
``` 
The first parameter is the the path to your custom email  
template file delimited by dot(.) custom template file  
should be in .phtml extension.  
Don't forget to remove .phtml extension when passing your template.  
  
The second parameter is the of data you need to pass to your view.
```  
  
**Your email template(email.phtml)**
``` 
<html> 
<body>  
	Name: <?php echo $name;?>  
	Email: <?php echo $email;?>  
</body>  
</html>  
``` 

**Report Bug**  
Email: jeffclaud17@gmail.com  
  
**Author**  
Jeff Claud[jeffclaud17@gmail.com]  
  
**Contributor**  
Jeffrey Mabazza[jeffrey_mabazza@yahoo.com.ph]