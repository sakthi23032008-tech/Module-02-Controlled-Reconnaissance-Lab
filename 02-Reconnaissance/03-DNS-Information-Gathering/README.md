# 03 - DNS Information Gathering

## 1. Objective
To understand DNS and retrieve different DNS records using nslookup.

## 2. Target Domain
example.com

## 3. Tools Used
- Windows Command Prompt
- nslookup

## 4. Commands Executed

1. nslookup example.com
2. nslookup -type=A example.com
3. nslookup -type=MX example.com
4. nslookup -type=NS example.com
5. nslookup -type=TXT example.com

## 5. Findings

### A Record
Retrieved IPv4 addresses:
- 172.66.147.243
- 104.20.23.154

### MX Record
Preference: 0
Mail exchanger: Root (.)

### NS Record
Retrieved nameservers:
- elliott.ns.cloudflare.com
- hera.ns.cloudflare.com

Note: A DNS timeout warning appeared, but nameserver information was returned.

### TXT Record
Two TXT responses were displayed by nslookup.

## 6. Conclusion
Successfully performed basic DNS information gathering using nslookup and observed A, MX, NS, and TXT DNS records.

## 7. Authorization
The practical used the publicly available example.com domain.
