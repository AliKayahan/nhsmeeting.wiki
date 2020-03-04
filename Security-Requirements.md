*Security Checklist*
# Optimising Data Caching 
A mobile phone will often store cached data to enhance the performance and functionality, as a result making the data and mobile phone more vulnerable as attackers could easily penetrate and decrypt the cached data in order to steal the user account information. Having a password as a means to accessing the application mitigates the potential attacks and vulnerabilities related to the cached data. 

# Protect Local Storage Data 
Storing data locals gives attackers the chance to gain access to almost anything. Android and iOS store data differently. Sensitive information and data should not be stored within a local storage. 

Some iOS Applications Used to Store Data  
* NSUserDefaults – most common method of storing data for applications. 
* Plist files – stores multiple settings and configuration related information. 
* Keychain – this encrypts the data before saving it within a keychain. 
* CoreData and SQLite files – generalises and gives automatic solutions to common tasks related to data storage and management. 

# Preventing Client Side Injection 
Malicious code is pushed in the form of input, which then is consumed by the mobile application. This may be due to a weak input validation. To reduce the possibility of client-side injection attack you should; 

* Store the data onto the device 
* User sessions 
* Mobile application interfaces 
One of the most common way to store the app data and known to SQL injection exploits is SQLite.  

# Deploy Anti-tamper Techniques – Reverse Engineering 
Tampering with the application gives the attackers a way of authentication bypass, geolocation falsification, and theft of sensitive data. Implementing run time security is a priority as it may prevent attackers having leverage to get access to offline information and more. Accessing the runtime can replace the application implementations and alter it to their benefit for exploit\tation. For example, an attacker can access the app’s code structure and change it which therefore will change how the applications runs and functions. 

# High Level Security for Native Application 
Building native security adds another layer of security to the application;

* App authorisation and identification – code signing. 
* Application sandbox – this prevents applications from accessing sealed sections of memory that do not belong to the app. 
* Permissions – restricting access to features on the device allowed to run in the background. 
* ASLR – randomises data in the RAM, preventing exploits from taking control of the app. 

# Implement Principle of Least Privilege 
The app should allow performing the code with least permissions. For example if the function within the app does not need for it to access the user’s pictures, then you should not allow access to that. This will reduce the likelihood of security threats for the app. 

# Implement SSL/TLS Security Layer
The network connection between the app and the server should be properly secured otherwise the network will be vulnerable to man-in-the-middle attack. Unauthorised access can be counteracted via validating authenticity of security certificates; ensure the application code denies any request with invalid self-signed certificates and only accepts valid security certifications. To ensure the certificate is valid an example would be; extract the strings from the certificates, remembering that the strings are represented by the byte length followed by numerical bytes as well as unique encoding such as UTF-8. 

# Encrypt Mobile Communications 
The communication channel between the mobile app and the app server should be encrypted to prevent from possible attack such as snooping and man-in-the-middle attacks. Secure mediums such as SSL, TLS, and VPN can be sued to protect the transmission of data. That way if an attack is successful no data is at risk as it is decoded. 