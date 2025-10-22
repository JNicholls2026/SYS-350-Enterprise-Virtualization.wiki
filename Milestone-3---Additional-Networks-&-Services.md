## 1. Add 2 new virtual networks on your host - DMZ and MGMT

### Connect new adapters for those networks to your pfSense firewall

<img width="1030" height="302" alt="{6D40FB7C-C22B-4130-B1DF-6AC98D3F3321}" src="https://github.com/user-attachments/assets/fa35826d-ae7f-4b61-a8bb-eee239015f1f" />

<img width="848" height="672" alt="{AF05A616-6E04-4F16-8C2E-5F52669911CE}" src="https://github.com/user-attachments/assets/b378221c-ba29-41bd-a59c-1871fd4be9da" />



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