## Reflection:

Overall this lab wasn't difficult but it did take alot of time. There was alot of waiting for files to download/upload. pfSense is pretty easy but can be a bit confusing coming from VyOS. The rest was all stuff we've done before.

## Notes about pfSense:

1. Make sure every interface that a rule involves, has the same rule.

2. Most specific rules go to the top and become more general as they go down.

### My interface specific rules:

**DMZ**

<img width="980" height="385" alt="{0B93CF1F-7425-490A-9CFA-AAE955ACF3CF}" src="https://github.com/user-attachments/assets/f92762d2-84ed-412d-8b83-f005500095b2" />

**LAN**

<img width="991" height="319" alt="{5CB547BD-3A27-4BBB-B0CE-828799B5F32E}" src="https://github.com/user-attachments/assets/b742e51c-ffa6-41b6-aeb0-0a2e05e2c73c" />

**MGMT**

<img width="1005" height="265" alt="{8A59CEE5-2D74-46D9-A9C6-365F7A19EACA}" src="https://github.com/user-attachments/assets/aebd24c8-c0c0-46a7-af92-a0eca3db7a90" />

## Adding interfaces in ESXI/vCenter

1. add new virtual switch

<img width="797" height="354" alt="{C0161025-9061-4B32-9521-5391765CDDEC}" src="https://github.com/user-attachments/assets/54e9aaee-beec-4f14-bdd5-dd00202b5d60" />

2. add new port group

<img width="486" height="302" alt="{D42CA18B-912D-4E4F-9795-B60C7152E3E0}" src="https://github.com/user-attachments/assets/bcc1bf1d-98a0-4d26-843d-c16a80e0f6d4" />

3. Add new network cards to firewall

<img width="768" height="177" alt="{0FF2DFD6-9142-42EB-BFD3-658C59C801F0}" src="https://github.com/user-attachments/assets/9e6c8a02-c928-4708-bf52-028b409fce11" />

4. Configure pfSense

   1. Assign Interfaces

   2. Set Interface IPs

<img width="675" height="358" alt="{CC7D0D36-3C9A-405F-8B9D-8BED84101369}" src="https://github.com/user-attachments/assets/430dab25-6fe1-499b-9e9d-5ddf48879906" />
