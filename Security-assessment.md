We need a proactive and systematic approach:

1. understand threats
2. assess risk
3. test security
4. detect breaches

# Pentesting
For pentesting we used two tools, [zaproxy](https://www.zaproxy.org) and [arachni](https://www.arachni-scanner.com).
Arachni was not able to detect anything serious. The only thing it detected was a `Missing 'X-Frame-Options header`.

Zaproxy on the other hand was able to find some more things. The full report can be found here *Insert link to report*

# Security risk detected
## Lack of SSL Certificate
The first security risk is visible without any special security tools. Our website lacks an SSL certificate. It means all traffic is sent using the HTTP protocol that can be easily hijacked and manipulated.

![Lack of SSL certificate](https://dawidwozniak.online/SSL.png)

## XSS Injection
Next security tests can also be conducted without special tools. MiniTwit allows a user to enter some input, therefore, it might be potentially a security risk of XSS Injection. Fortunately, our project is well secure against such attempts.


![XSS Injection attempt](https://dawidwozniak.online/XSS.png)

## DDoS Mitigation Services
Based on the research about the services that we use, they don't provide any mitigation services in case of DDoS attacks. Our current response will be limited to `connection timeout` errors displayed to the user who wants to access the website during attack time.

## Password policy
The current setup doesn't limit the number of attempts to re-enter passwords for a given username. It brings a security risk of brute force attacks for our users. It might be even more tempting for attackers as we don't apply any rules to ensure strong passwords for our users.

## Backup policy
Our server configuration doesn't allow us to create automated backups, so we rely only on our irregular manual backups. In case of some issues, we'll recover a version of the database probably from about a week ago. 

## SQL Incjection
Our security tool report suggested that our username field in `/register` and `/login` could be vulnerable to SQL injections. It suggested that the username `a AND 1=1 --` could be a possible vulnerability. Upon further investigation we have concluded that it is not a vulnerability, as our application will simply create a user with username `a AND 1=1 --`.

# Risk assessment matrix
| Probability  | S1: Negligible | S2: Marginal        | S3: Critical        | S4: Catastrophic    | Estimated Maximum Event Count |
|--------------|----------------|---------------------|---------------------|---------------------|-------------------------------|
| P5: Certain  | acceptable: 0  | **unacceptable: 0** | **unacceptable: 0** | **unacceptable: 0** | 1000000                       |
| P4: Likely   | acceptable: 0  | **unacceptable: 0** | **unacceptable: 0** | **unacceptable: 0** | 10000                         |
| P3: Possible | acceptable: 0  | acceptable: 0       | **unacceptable: 0** | **unacceptable: 0** | 100                           |
| P2: Unlikely | acceptable: 0  | acceptable: 0       | acceptable: 0       | **unacceptable: 0** | 1                             |
| P1: Rare     | acceptable: 0  | acceptable: 0       | acceptable: 0       | acceptable: 0       | 0                             |