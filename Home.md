![alt text](https://dnsbl.evilnet.org/assets/img/bunker-ip-small-logo.png)

# Bunker-[IP] How to Guide Documentation.

## Main Menu

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/MainMenu.jpg)

In this Main Menu, you can check all options available with Bunker-[IP] and install selected packages. 
You can select a number to run the script in the section you need it.

```
cd BunkerIP
sh bunker.sh
```

**NOTE:** Recomendation to run the script for Firewall and Web Server: **sudo** privileges.

**NOTE:** Bunker-[IP] all script is on a directory named: **BunkerIP**


## Bunker-[IP] MENU

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/BunkerIP-Menu.JPG)

In this section you can use Bunker-[IP] RBL Security System.

You can Search IP Address on a list of RBL.

Add a new RBL Domain in your **rbl-list.bunker**

You can check the RBL List to make sure all is correct.

Can update all the time this **rbl-list.bunker** with Add and Delete URL RBL.

Check all the IP Address you got add in **ip.bunker** with a RBL Match or Manual adding.


## Bunker-[IP] - SEARCH

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/BunkerIP-search.JPG)

You can search a IP for a positive match in some RBL add on the **rbl-list.bunker**

If the IP Got a positive result on a RBL Domain, going to be add it in **ip.bunker**

Bunker-[IP] don't add duplicate match or duplicate manual adding.

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/BunkerIP-Search-NO-Duplicate.JPG)

**NOTE:** If the IP You are searching is add on ip.bunker because is the second time you scan the same ip address.

**NOTE:** Going to see a Warning Message, the IP address is not going to be add on **ip.bunker** because the ip address is already add it.

**NOTE:** If the ip address you scan got a vhost/domain name, is going to show in result. **Remember:** Only IP Address are adding on RBL System for better results.


## Bunker-[IP] - Add URL BRL in Bunker

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/BunkerIP-Add-RBL-Domain.JPG)

**NOTE:** This command add a new RBL Domain in the **rbl-list.bunker** This list don't add duplicate domains RBL.


![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/BunkerIP-Add-RBL-Domain-NO-Duplicate.JPG)

**NOTE:** If the RBL Domain is add in **rbl-list.bunker** going to display a message info.

**NOTE:** In case you want to remove the RBL Domain from **rbl-list.bunker** You can do it very easy.

**REMEMBER:** if you remove a RBL Domain from **rbl-list.bunker** the script for RBL not going to search the IP in that Domain.

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/BunkerIP-Delete-RBL-Domain.JPG)

**NOTE:** This option can be use on RBL who are not working and want to remove from **rbl-list.bunker**

## Bunker-[IP] - Bunker Display All the IP in **ip.bunker**

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/BunkerIP-IP-Bunker-LIST.JPG)

**NOTE:** This Command show all the IP Address listed in **ip.bunker** DB this list is from a positive RBL Match or Manual Add

## Bunker-[IP] - Check Display Bunker RBL List

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/BunkerIP-Check-RBL-List.JPG)

**NOTE:** This list display is from **rbl-list.bunker** Where all RBL Domain are add.


## Bunker-[IP] Version - Display Version

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/BunkerIP-Version-Display-Doc.JPG)

**NOTE:** With this command you make sure you are up to date all the time!

## Bunker-[IP] Firewall MENU

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/firewall/BunkerIP-Menu-Firewall.JPG)

**NOTE:** For use this option in Bunker-[IP] You need **sudo** or **root** access.

**NOTE:** Normal User with out sudo or root access, can use RBL Scan for add ip in **ip.bunker** for wait the admin to add in firewall.

## Bunker-[IP] Firewall Status

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/firewall/BunkerIP-Firewall-Status.JPG)

**NOTE:** This option show all IP Address add in **ip.bunker** and after that add in rules for DENY ALL in UFW (Ubuntu FireWall)

**NOTE:** This display only IP. if you want to look ports need to run a manual command on terminal. NOT with Bunker-[IP]

**NOTE:** The Number you see in the list is the real numbered rule in UFW

## Bunker-[IP] Firewall Add Manual IP

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/firewall/BunkerIP-Firewall-Manual-Add.JPG)

**NOTE:** You can always add a IP address in **ip.bunker** DB and that IP After run Firewall command is going to be add in DENY ALL Rules UFW.

**NOTE:** This ip you add manual can be or not listed in a RBL list. But you can always make you ownd personal list for spam ip address.

**NOTE:** NO Duplicated IP Address is going to be add in **ip.bunker** DB

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/firewall/BunkerIP-Firewall-Manual-Add-NO-Duplicate.JPG)

**NOTE:** Going to see a Warning Message telling you this IP Address Exists

## Bunker-[IP] - Firewall Delete

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/firewall/BunkerIP-Firewall-Delete.JPG)

**NOTE:** This command remove the IP Address you enter from ip.bunker DB and UFW Rule DENY ALL IN

**NOTE:** You can use this command for remove IP Address add it manual or in Positive Match Results from RBL Bunker Search

## Bunker-[IP] - Firewall Auto Insert

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/firewall/BunkerIP-Firewall-Auto-Insert-IP-Bunker-Deny-All.JPG)

**NOTE:** This option insert all the ip address in **ip.bunker** DB to the UFW (Ubuntu FireWall) Deny All Rule

More info coming soon...
Working on DATA