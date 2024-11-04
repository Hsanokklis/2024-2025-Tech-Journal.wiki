## What is it? 

* The Payment Card Industry Data Security Standard (PCI DSS) was developed to encourage and enhance card payment data security and ensure consistent data security globally. 

* PCI Security Standards Council 
   * American Express 
   * Discover Financial Services 
   * JCB International 
   * MasterCard 
   * Visa Inc 
   * Union Pay 
 
Entities that store, process or transmit cardholder card (CHD), sensitive authentication data (SAD) or could impact the security of the cardholder data environment (CDE)

### PCI Core Standards: 

* Build and maintain a secure network 
* Protect cardholder data 
* Maintain a vulnerability management program 
* Implement strong access control measures 
* Regularly monitor and test networks 
* Maintain an information security policy 
* Publish, train, and maintain PCI DSS guidelines 

## History of PCI DSS 

![image](https://github.com/user-attachments/assets/47532f52-0861-4165-a2f5-1dbb853d2ab1)

### PCI Version 1.0s 
* 1.1 Sep 2006, web application issues 
* 1.2 Oct 2008, wireless issues 
* 1.2.1 Aug 2009, Multiple Improvements 

### PCI Version 2.0s 
* 2.0, Oct 2010, Clarity and flexibility of the requirements

### PCI Version 3.0s  
* 3.0 Nov 2013, flexibility and shared responsibility 
* 3.1 April 2015, Supporting Guidance 
* 3.2 April 2016, customer payment information requirements 
* 3.2.1 May 2018, SSL/Early TLS 

## Who has to comply 

* Any business that handles card transactions (any store accepting card) 
* Financial institution that issue payment cards (bank) 
* Any third party vendor with access to cardholder data for their services
* Service providers that use cardholder data to be used by other institutions (data centers) 
* Payment processors (Square Inc) 

## Protecting Cardholder data 

* Protect Stored Cardholder Data 
  * Unless absolutely crucial for business function, cardholder data should not be stored 

* Encrypt transmission of Cardholder Data 
  * Firewalls serve to protect data internally, while encryption ensures it isn't observed or tampered with when transmitted.  

## Maintaining a Vulnerability Management Plan 

* Protect systems against malware and regularly update security programs 
   * Requires use of anti-virus and anti-malware software as well as regular updates to these protections. 
* Develop and maintain systems and applications once secured 
   * Security measures must be implemented at every stage of the software development process as to ensure all vulnerabilities are addressed 

## Implementing Strong Access Control Measures 
* Restrict access to cardholder data 
  * Organizations should have a process of approving access to cardholder data 
* Identify and Authenticate access 
  * All users with access to cardholder data must have a unique user user ID and password 
* Restrict physical access to cardholder data 
   * The physical environment in which card payments are accepted must be secured 

## Regularly Monitor and Test Networks 
* Track and monitor access to network resources/cardholder data
   * Full requirement provides guidelines for tracking, monitoring, and logging user activities, as well as keeping audit logs/trails. 

* Regularly test Security processes
   * Full requirement provides overview of conducting system scans and penetration tests to locate vulnerabilities. 

## Maintaining Information Security Policies 
 * Full requirement covers risk minimization, employee training and creation of a security policy applicable to an entire organization. 

## Enforcement mechanisms 

* Fines 
   * Between 5K and 100Ki 
* Legal Costs 
   * Laywer fees and settlements 
* Transaction Fees 
  * May be increased 
* Unemployment 
   * Punishment for negligence 
* Reputational Damage 
  * Lost sense of trust 
* Monitoring 
   * Examined monthly until eligible 

## how hard is it for organizations to comply? 

### Difficult 

* Determining Scale 
* Encrypting 
* Determining Vulnerabilities

## Easy 
* Implementing Stronger Controls 
* Recording Policies 
* Keeping Information Inside System
 
## Benefits 

* Enhanced Security 
   * PCI DSS mandates security practices that protect cardholder data, reducing the risk of breaches 

* Industry Standardization 
   * It creates a unified security standard across the global payment industry simplifying compliance. 

## Risks/Challenges 

* Complexity of Implementation 
* Evolving Threats 
* High Compliance Costs

_[back](https://github.com/Hsanokklis/2024-2025-Tech-Journal/wiki/SEC-345-%28Information-Assurance%29)_
