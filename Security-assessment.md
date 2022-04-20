We need a proactive and systematic approach:

1. understand threats
2. assess risk
3. test security
4. detect breaches


## Lack of SSL Certificate
The first security risk is visible without any special security tools. Our website lacks an SSL certificate. It means all traffic is sent using the HTTP protocol that can be easily hijacked and manipulated.

![Lack of SSL certificate](https://dawidwozniak.online/SSL.png)

## XSS Injection
Next security tests can also be conducted without special tools. MiniTwit allows a user to enter some input, therefore, it might be potentially a security risk of XSS Injection. Fortunately, our project is well secure against such attempts.


![XSS Injection attempt](https://dawidwozniak.online/XSS.png)

## DDoS Mitigation Services
Based on the research about the services that we use, they don't provide any mitigation services in case of DDoS attacks. Our current response will be limited to `connection timeout` errors displayed to the user who wants to access the website during attack time.

## SQL Incjection
### Pentesting 
For pentesting we used two tools, [zaproxy](https://www.zaproxy.org) and [arachni](https://www.arachni-scanner.com).
Arachni was not able to detect anything serious. The only thing it detected was a `Missing 'X-Frame-Options header`.

Zaproxy on the other hand was able to find some more things. The full report can be found here *Insert link to report*

It suggested that our username field in `/register` and `/login` could be vulnerable to SQL injections. It suggested that the username `a AND 1=1 --` could be a possible vulnerability. Upon further investigation we have concluded that it is not a vulnerability, as our application will simply create a user with username `a AND 1=1 --`.