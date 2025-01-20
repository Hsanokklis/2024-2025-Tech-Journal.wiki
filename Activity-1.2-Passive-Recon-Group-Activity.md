_[Back](https://github.com/Hsanokklis/2024-2025-Tech-Journal/wiki/Module-1%3A-Passive-Recon)_

## Assignment Description: 

### Partners: Ainsley and Liam

Within your group - create a Shared Google Doc and:

* Select a company or organization to research: 
    * Medium-size is best
    * Let’s avoid non-profits
    * Not Champlain.edu

Gather all the interesting info you can about the organization based on its domain names and IP addresses

***


### Company: DEW Construction

## 1. [theHarvester](https://www.kali.org/tools/theharvester/) on Kali

_theHarvester is a tool for gathering subdomain names, e-mail addresses, virtual hosts, open ports/banners, and employee names from different public sources_

### dewconstruction.com

![{8B9B451A-EBC7-4BD2-A12A-4AB7B6AD658A}](https://github.com/user-attachments/assets/19dc0652-2c5f-4a60-a5a5-35318f4f65fb)

![{DC0EC2A8-1897-408F-8BD7-5D922D4E0FBA}](https://github.com/user-attachments/assets/92ae0e14-e1ef-4a34-92ed-f7d0bdb3d0e5)


![{DFC94E78-9BC6-4E75-9EEF-BB933C67F95D}](https://github.com/user-attachments/assets/a0f6e14c-c45d-4f0e-9fac-91dd1fbb30b8)

### dewcorp.com

![{B21BB3E6-06D4-4CB6-84F3-0C78D05BC580}](https://github.com/user-attachments/assets/ca920c57-18b9-4b08-ac55-a6aa08631649)

![{6997C177-587C-4E7D-8BF8-019C7650754F}](https://github.com/user-attachments/assets/83d435d6-00f1-4433-b737-a6042cda470b)

![{586F75BC-C17F-48FE-A4AF-BA3D0E5AFD1E}](https://github.com/user-attachments/assets/e8072551-7884-40c5-8b88-abebfab3ab5a)


## [Netcraft.com](https://www.netcraft.com/) 

_Netcraft can be used to scan a domain for the various technologies and IP addresses that the domain uses_

* https://sitereport.netcraft.com/?url=https://dewconstruction.com
* https://sitereport.netcraft.com/?url=https%3A%2F%2Fdewcorp.com
* https://sitereport.netcraft.com/?url=http://o13.ptr6055.dewconstruction.com

## [Metagoofil](https://www.kali.org/tools/metagoofil/)

_Metagoofil allows you to scan for documents from a domain_

![{BB5EF00C-9D20-4AD0-81D5-593A8C0016E3}](https://github.com/user-attachments/assets/8d2488ee-f773-488f-ab5c-e5ee6b4c8cfd)

_In this screenshot we can see the command for metagoofil being run, searching for the links of 10 different pdf files from a website, with an interval of 30 seconds between each pdf. (Liam)_ 

![{FCEAD411-C056-4C8E-AA54-7BF2549DD0FB}](https://github.com/user-attachments/assets/f44356e7-ffc0-4070-b5a9-a6471dd184e1)

_We created a script to curl the pdf files via the links that were pulled from metagoofil, allowing us to download and see the files. (Liam)_

![{8F5B421F-63AA-49E1-8177-7C58954F9221}](https://github.com/user-attachments/assets/fef03e74-794d-44ee-bfa1-413da9bd86bc)

_Here is the script running successfully, downloading the pdfs. (Liam)_

![{9513C571-17E6-48FB-8EFA-EAAA7D79C9DF}](https://github.com/user-attachments/assets/4bfe38cd-2794-4717-abba-0accf8112629)

_Here are the downloaded pdfs from dewconstruction.com, seen below is one of the scraped PDFs (Liam)

![{C4658199-61C6-4D4B-8B70-32BEBEEBEFBA}](https://github.com/user-attachments/assets/ef539adb-8a74-4ca2-8a56-0c445a488a16)

![{732141DE-12B3-4FE2-AD69-B94D5A70B9ED}](https://github.com/user-attachments/assets/44a82d46-3107-4791-86bd-20a5b4298f66)

_Now using exiftool we can look at the metadata that these pdfs retained. We can see the date they were made and modified, as well as what company created it for dew construction.(Liam)_


> ExifTool is a free open-source software program for reading, writing and manipulating, image, audio, video and PDF metadata.

## Notes for further recon 

### Website to look up IP addresses: https://networksdb.io/
* [34.122.173.240](https://networksdb.io/ip/34.122.173.240) - Google
* [173.254.17.190](https://networksdb.io/ip/173.254.17.190) - [Unified Layer](https://websitehosting.com/providers/unified-layer/)
* [149.72.170.154](https://networksdb.io/ip-addresses-of/sendgrid-inc) - [SendGrid Inc](https://sendgrid.com/en-us/solutions/email-api-v2?utm_source=google&utm_medium=cpc&utm_term=sendgrid%20email&utm_campaign=SendGrid_G_S_NAMER_Brand_Tier2&cq_plac=&cq_net=g&cq_pos=&cq_med=&cq_plt=gp&gad_source=1&gclid=Cj0KCQiAs5i8BhDmARIsAGE4xHx-JQbY2wbHxB9NMeTaZcTp24FN2bIwA6ZrbuBRQCze4Yqhe9107B4aAts-EALw_wcB&adobe_mc_sdid=SDID%3D1AFEF0472B4ED593-49AAAA4F9CE1123B%7CMCORGID%3D32523BB96217F7B60A495CB6%40AdobeOrg%7CTS%3D1736871797&adobe_mc_ref=https%3A%2F%2Fwww.google.com%2F)
* [64.223.70.226](https://networksdb.io/ip/64.223.70.226) - Vergennes Union High School (possible client!)\
* ### Additional websites found: 
* https://www.bluebeam.com/ - construction 
* https://www.twilio.com/en-us
* https://wpengine.com/
* https://www.linkedin.com/company/dewconstruction
### Helpful websites: 
* https://osintframework.com/
* https://start.me/p/L1rEYQ/osint4all 
* [WHOIS Database](https://www.godaddy.com/whois/results.aspx?itc=dlp_domain_whois&domain=dewconstruction.com) 
* https://synapsint.com/report.php
* https://securitytrails.com/domain/dewcorp.com/dns 
### Targets 
* Kristin Abbott TEL 802-764-2362
* Vergennes Union High School (possible client!)









