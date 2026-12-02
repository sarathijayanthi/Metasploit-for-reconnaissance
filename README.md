# Metasploit-for-reconnaissance
# Metasploit
Metasploit for reconnaissance in pentesting

# AIM:

To get introduced to Metasploit Framework and to  perform reconnaissance  in pentesting .

## DESIGN STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:

Open terminal and try execute some kali linux commands

## EXECUTION STEPS AND ITS OUTPUT:

Find out the ip address of the attackers system
## OUTPUT:

<img width="950" height="536" alt="image" src="https://github.com/user-attachments/assets/428508fb-4883-4810-b76a-d3eb7e458c23" />



Invoke msfconsole:
## OUTPUT:

<img width="937" height="527" alt="image" src="https://github.com/user-attachments/assets/a939fb94-9a2c-44bf-b8d3-0db230712321" />




Type help or a question mark "?" to see the list of all available commands you can use inside msfconsole.

## OUTPUT

<img width="1027" height="530" alt="image" src="https://github.com/user-attachments/assets/a3eb740c-7b89-46ed-a161-259a969e4a80" />



Port Scanning:
Following command is executed for scanning the systems on our local area network with a TCP scan (-sT) looking for open ports between 1 and 1000 (-p1-1000).
msf >  nmap -sT 192.168.1810/24 -p1-1000  (Replace with appropriate IP Address)
## OUTPUT:

<img width="757" height="282" alt="image" src="https://github.com/user-attachments/assets/6cc69f5b-f956-4f32-9648-cba501a6b43d" />


step4:
use the db-nmap command to scan and save the results into Metasploit's postgresql attached database. In that way, you can use those results in the exploitation stage later.

scan the targets with the command db_nmap as follows.
msf > db_nmap 192.168.181.0/24
## OUTPUT:

<img width="813" height="172" alt="image" src="https://github.com/user-attachments/assets/c93a75ba-a86d-4b30-85e4-2afbea03ad4a" />



Metasploit has a multitude of scanning modules built in. If we open another terminal, we can navigate to Metasploit's auxiliary modules and list all the scanner modules.
cd /usr/share /metasploit-framework/modules/auxiliary
kali > ls -l
## OUTPUT:
<img width="1199" height="446" alt="image" src="https://github.com/user-attachments/assets/650714bc-4e31-4549-a676-574189a6eeef" />



Search is a powerful command in Metasploit that you can use to find what you want to locate. 
msf >search name:Microsoft type:exploit
## OUTPUT:

<img width="1349" height="522" alt="image" src="https://github.com/user-attachments/assets/471586f2-b1f9-42eb-a1b6-216a650cbc6d" />


The info command provides information regarding a module or platform,

Before beginning, set up the Metasploit database by starting the PostgreSQL server and initialize msfconsole database as follows:
systemctl start postgresql
msfdb init
## OUTPUT:

<img width="1149" height="542" alt="image" src="https://github.com/user-attachments/assets/322bd3e4-7060-48de-a364-6f268f35d1b7" />



## MYSQL ENUMERATION
Find the IP address of the Metasploitable machine first. Then, use the db_nmap command in msfconsole with Nmap flags to scan the MySQL database at 3306 port.
db_nmap -sV -sC -p 3306 <metasploitable_ip_address>

## OUTPUT:

<img width="1152" height="233" alt="image" src="https://github.com/user-attachments/assets/32036714-7831-4338-a628-7dc0e8e56663" />


Use the search option to look for an auxiliary module to scan and enumerate the MySQL database.
search type:auxiliary mysql
## OUTPUT:

<img width="1359" height="522" alt="image" src="https://github.com/user-attachments/assets/97e7b01e-b85a-4d69-a48d-67df3bdf3ad0" />


use the auxiliary/scanner/mysql/mysql_version module by typing the module name or associated number to scan MySQL version details.
use 11
Or:
use auxiliary/scanner/mysql/mysql_version
## OUTPUT:

<img width="1360" height="373" alt="image" src="https://github.com/user-attachments/assets/1cd78fcf-7f4f-4f42-83b5-b3db4c0fd381" />



Use the set rhosts command to set the parameter and run the module, as follows:
## OUTPUT:
<img width="1116" height="323" alt="image" src="https://github.com/user-attachments/assets/2ff33eed-1342-41ad-9da8-d61fadb98ff3" />



After scanning, you can also brute force MySQL root account via Metasploit's auxiliary(scanner/mysql/mysql_login) module.
## OUTPUT:

<img width="1344" height="456" alt="image" src="https://github.com/user-attachments/assets/81b3cfac-2f18-4a9c-aa06-4042d44bd3f6" />



set the PASS_FILE parameter to the wordlist path available inside /usr/share/wordlists:
set PASS_FILE /usr/share/wordlistss/rockyou.txt
Then, specify the IP address of the target machine with the RHOSTS command.
set RHOSTS <metasploitable-ip-address>
Set BLANK_PASSWORDS to true in case there is no password set for the root account.
set BLANK_PASSWORDS true
## OUTPUT:

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6717fdb6-705a-40bc-9b7b-5ee78cd4ad37" />





## RESULT:
The Metasploit framework for reconnaissance is  examined successfully
