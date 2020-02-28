Here are some security practices/guidelines that could be considered when developing the app. These are just research and something to think about as app security has become paramount, therefore integrating a few optimal changes within the code would significantly reduce the vulnerabilities within the app hence optimising the code overall. 

* Implement high-level authentication, which refers to passwords. As developers you could encourage the user to use strong passwords for a stronger authentication. To do this you could maybe ensure the app only accepts passwords that meet certain criteria’s set, for example password must include upper case letter, a special character, numbers, etc. if they do not meet these standards, the password should not be accepted as valid. Further, maybe a renewal of password can be though about, so the user must renew their passwords every six months or so. 

* Use authorised APIs only; otherwise this can allow unauthorised users privileges that can be used for malicious intents. For example, you could cache authorisation information which would help in reusing that information when making API calls and make it easier to use APIs. 

* Encrypt all data; every single data should be encrypted, therefore even if the data is lost there is nothing that can be read and used as they do not acquire the keys required for decrypting the data. 

* Design the code to make it easy updating and patching. 

* Although third-party libraries are quite prevalent amongst developers, you should still be cautious when using them. It is understandable that the libraries speed the development process of the app, they can still make the app vulnerable to malicious users i.e. hackers, as most libraries are injected with malicious code. For this reason, you should only use third-party libraries that have been tried and tested to avoid any security loopholes which could cause great damage. 