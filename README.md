# creating-a-backdoor-with-SET
creating a backdoor with SET - Ethical Hacking Techniques course

# AIM:
To Create a backdoor with Social Engineering Toolkit (SET)

## DESIGN STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode


### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:

Open terminal and try execute some kali linux commands

## EXECUTION STEPS AND ITS OUTPUT:
Social Engineering attacks are the various cons used by the hackers to trick people into providing sensitive data to the attackers. 
The command sudo setoolkit in the prompt gives menu with set prompt:
## OUTPUT
<img width="1326" height="670" alt="image" src="https://github.com/user-attachments/assets/31d3ebef-7c0f-495a-8e3d-6604fcea562f" />

<img width="902" height="598" alt="image" src="https://github.com/user-attachments/assets/73c1fb21-0ad7-4209-95f9-c99dd84971f1" />




The command sudo setoolkit in the prompt gives menu with set prompt. Select menu1 for Social Engineering Attacks:
## OUTPUT

<img width="910" height="254" alt="image" src="https://github.com/user-attachments/assets/1ecbbcd1-051a-4c63-8d45-abfcb01f8bde" />



It displays the following menu and select 2 for Website Attack Vectors:
## OUTPUT
<img width="1339" height="731" alt="image" src="https://github.com/user-attachments/assets/5a80eb22-eab1-4ecc-88b2-a93e3fcfa8d3" />



The Credential Harvester Attack Method displays the following menu. In this menu1 for Web Templates is selected:
## OUTPUT
<img width="1327" height="712" alt="image" src="https://github.com/user-attachments/assets/58be7760-c604-4dfb-8f5d-55ceb701d5d4" />

<img width="1331" height="701" alt="image" src="https://github.com/user-attachments/assets/9fbdafa1-a861-450a-8e51-8c733c22c4b2" />


It shows the following screen in which the ip address of the attacker need to be given which is the default value:
## OUTPUT
<img width="1358" height="684" alt="image" src="https://github.com/user-attachments/assets/0dada588-0285-4a1e-ab19-a37e15cc34ba" />




It shows the following screen in which the option Google can be selected:
## OUTPUT
<img width="1340" height="714" alt="image" src="https://github.com/user-attachments/assets/704a5f96-b4a8-492f-b746-47ad11117c20" />





SET starts my Kali Linux Webserver on port 80, with the fake Google account login page. The setup is done:
## OUTPUT

<img width="1920" height="1080" alt="Screenshot (474)" src="https://github.com/user-attachments/assets/623b6b69-744a-4e53-abef-eb9a3683c2a5" />
<img width="1054" height="174" alt="image" src="https://github.com/user-attachments/assets/9eb0eaa1-ce7c-40cf-bdd6-49a7299dd960" />



In windows IE, on giving the url http://192.168.1.2 (use appropriate IP address), the fake Google page is displayed. The victim can enter the username and password
## OUTPUT
<img width="1920" height="1080" alt="Screenshot (474)" src="https://github.com/user-attachments/assets/90ad4dee-23b6-4c7d-bb26-bb3b1d7626ae" />


SET logs the information regarding the Google credentials:
## OUTPUT
<img width="1920" height="1080" alt="Screenshot (475)" src="https://github.com/user-attachments/assets/5e8d51c4-ae0d-45a8-bd3b-747a9ae71045" />



SET logs the information in the xml file under /root/.set directory:
## OUTPUT
<img width="1340" height="392" alt="image" src="https://github.com/user-attachments/assets/87376b99-d8c3-49a9-bd97-46255d7b2e09" />













## RESULT:
The Social Engineering Toolkit (SET) is used to create backdoor is  examined successfully
