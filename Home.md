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


## Bunker-[IP] - Web Server Menu

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/Apache2/BunkerIP-Menu-Web-Server.PNG)

**NOTE:** If you got Apache2 running in your server, You don't need tu run apache2 install in option 1


## Bunker-[IP] - Web Server Menu - Vhost/Domain


![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/Apache2/Apache2-vhost-create.PNG)

**NOTE:** With Bunker-[IP] You can create auto vhost/domain for your website. You can create multiple vhost/domain because Binker-IP Run a multisite.

**NOTE:** Basic Apache2 config always going to show in port 80, if you got that port running with nginx going to have some problems.


## Bunker-[IP] - Web Server Menu - HTML5/CSS3


![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/Apache2/Apache2-html5-css3-web.PNG)

**NOTE:** With this option Bunker-[IP] Install a Simple HTML5/CSS3 Web Template info from bunker. You can custom this theme.

**NOTE:** If you don't like this template, Bunker-[IP] Got some responsive templates with Bootstrap 5, check option menu 4.


## Bunker-[IP] - Web Server Menu - Bootstrap Web Template


![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/Apache2/apache2-template-bootstrap5-first-template.PNG)

**NOTE:** This option install a full Responsive Web Template with Bootstrap 5. You can check documentation from that template install in your dir.

**NOTE:** All this template are design and code from other people, not code from us. If you got any issue with the template check doc about the theme you choose.


## Bunker-[IP] - Web Server Menu - Check Sites DIR

**NOTE:** With Bunker-[IP] Multisites check, You can always see all domain you got in your Apache2 Web Server.

**NOTE:** You can Add, Delete and see in real time, what domain you are running with a web.

**NOTE:** If the domain is disable, not going to show the result in this view. All this vhost/domains are sites-availables.

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/Apache2/Apache-domain-multisite-domain-show.PNG)


## Bunker-[IP] - Web Server Menu - Install Certbot SSL

**NOTE:** With this option if you don't got install Certbot SSL in your system Bunker-[IP] Going to install it for you.

**NOTE:** If you got Certbot SSL Install in your system, you don't need this option  6.

**NOTE:** In can you got Certbot SSL Install in your system, you need to run option 7.

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/Apache2/apache2-running-ssl-web.PNG)


## Bunker-[IP] - Web Server Menu - Delete WebSite from Server

**NOTE:** With Bunker-[IP] You can always remove the domain you don't use or mistake domain create.

**NOTE:** You always can check vhost/domain before creating a new one for make sure you don't re-write docs/dir

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/Apache2/apache2-delete-vhost-domain-web.PNG)

**NOTE:** All vhost/domain you remove from Apache2 with Bunker-[IP] going to be free again for add a new website.

**NOTE:** You just need to create again the same vhost/domain


## Bunker-[IP] - Web Server Menu - Template with Bootstrap5

![alt text](https://raw.githubusercontent.com/Bunker-IP/BunkerIP-Help/main/bunker-img/Apache2/apache2-multisite-bootstrap5-templates-web.PNG)

**NOTE:** With Bunker-[IP] You can install bootstrap 5 templates full responsive web.

**NOTE:** CATEGORYS

1. Bussiness
2. Landing Web
3. DashBoards
4. Store
5. Corporate

**NOTE:** After you choose the template you need, you need to add a vhost/domain you want to install this template.

**NOTE:**  If the vhost/domain is not config, the template is not going to be install. You can always check for web status domain list.
