We need a proactive and systematic approach:

1. understand threats
2. assess risk
3. test security
4. detect breaches


## Lack of SSL Certificate
The first security risk is visible without any special security tools. Our website lacks an SSL certificate. It means all traffic is sent using the HTTP protocol that can be easily hijacked and manipulated.

![Lack of SSL certificate](https://dawidwozniak.online/SSL.png)

## SQL Incjection
### Pentesting 
For pentesting we used two tools, [zaproxy](https://www.zaproxy.org) and [arachni](https://www.arachni-scanner.com).
Arachni was not able to detect anything serious. The only thing it detected was a `Missing 'X-Frame-Options header`.

Zaproxy on the other hand was able to find some more things. The full report can be found here *Insert link to report*

It suggested that our username field in `/register` and `/login` could be vulnerable to SQL injections. It suggested that the username `a AND 1=1 --` could be a possible vulnerability. Upon further investigation we have concluded that it is not a vulnerability, as our application will simply create a user with username `a AND 1=1 --`.