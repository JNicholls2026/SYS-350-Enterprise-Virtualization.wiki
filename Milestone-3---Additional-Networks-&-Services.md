## 1. Add 2 new virtual networks on your host - DMZ and MGMT

### Connect new adapters for those networks to your pfSense firewall

DMZ:

<img width="1151" height="563" alt="{C78198E5-D62D-41CD-9BAB-0C35ABA5008F}" src="https://github.com/user-attachments/assets/2789b091-5722-414a-af60-093293572913" />
<img width="361" height="125" alt="{3B70AFFA-1A81-4A63-90AE-12ED7618D36F}" src="https://github.com/user-attachments/assets/7c11867b-558b-4b49-b92f-3006453f6e13" />

MGMT:

<img width="1141" height="571" alt="{56D9D6F6-4EA3-448B-A9C2-73D8652C422D}" src="https://github.com/user-attachments/assets/c7b3c706-cb10-4545-9edd-8014245a8bfd" />
<img width="364" height="108" alt="{01BBB769-C96E-4726-9DC7-086A91881693}" src="https://github.com/user-attachments/assets/c0415db6-0afc-4d9d-bb00-6fdb95832abd" />


### Select appropriate subnet/network addresses for those networks and assign IPs to the pfSense interfaces

### Reference M1 where we created our initial SYS350 LAN network

## 2. Create a new VM: web01-yourname

### Place on DMZ network

### Configure appropriate IP addresses/settings

### Install a web service (e.g. Apache or NGINX)

### Create a simple web page on each with yourname, servername...

## 3. Create new Ubuntu server: Backup01-yourname

### Place on MGMT network

### Configure appropriate IP addresses/settings

## 4. Configure Firewall settings

### Allow your new DMZ and MGMT networks to access the Internet

### Allow MGMT and LAN to access DMZ

### But not vice versa! (DMZ should not be able to initiate connections to MGMT and LAN)

### Allow web (80,443) from anywhere to DMZ