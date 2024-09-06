**Command injection allows a user to enter, prepend or append an executable command to unsanitized input.  It happens all the time.**

We first created a new php file called `grepper.php` and included the following source code: 

![image](https://github.com/user-attachments/assets/bc8aef5c-e312-4946-a21a-84ebcfe07e8f)

NOTE: It is important to note that you must first unzip rockyou.txt.gz in order to use rockyou.txt 

`gunzip /usr/share/wordlists/rockyou.txt.gz`

Now we run our adhoc webserver

`php -S 127.0.0.1:9000`

Then we could browse and use grepper.php to search for a string of interest that belongs in rockyou.txt

**Though semicolon usage in prose may be underappreciated and perhaps baffling to you, it is critical in command injection.  The ";" is in essence a command separator.  By including it in the right place in an vulnerable application you can inject a series of your own commands.**

Using this php file we can run commands of our choosing. Below is an example of what this would look like by using a semicolon:  

![image](https://github.com/user-attachments/assets/1f0f14d4-8165-4c84-bd70-7d339ec7caff)

![image](https://github.com/user-attachments/assets/1310119d-daa8-4cdd-89a5-6941717b0f97)

