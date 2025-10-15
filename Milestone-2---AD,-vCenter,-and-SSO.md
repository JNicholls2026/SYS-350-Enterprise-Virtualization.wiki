## Lab Overview and Problems

### Important Commands Used:

**Add A Record in AD**
```
Add-DnsServerResourceRecordA -Name "HOSTNAME" -ZoneName "DOMAIN NAME" -IPv4Address "10.0.17.5"
```

**Show all A records in AD**
```
Get-DnsServerResourceRecord -ZoneName DOMAIN NAME -RRType a
```

**Show AD group memberships**
```
Get-ADUser jnicholls-adm | Get-ADPrincipalGroupMembership | Select-Object name
```

**Show all AD Domain Admins**
```
Get-ADGroupMember -Identity "Domain Admins" | Select-Object Name, SamAccountName
```

**Show all AD Enterprise Admins**
```
Get-ADGroupMember -Identity "Enterprise Admins" | Select-Object Name, SamAccountName
```

### Problems Encountered and Lessons Learned

**Fully Qualified Domain Name**

When installing vCenter, I left the Fully Qualified Domain Name blank because it was abreviated to FQDN. **DO NOT DO THIS**.

Because of this, I could not join it to the domain. It sounds obvious now but this was my first time doing this and it was listed as optional and since I didn't know what "FQDN" was, I left it blank.

From now on, if I do not know what something is I will research it even if it says "optional".

**vCenter Restarts**

Due to the long time it takes for vCenter to restart, you should try minimizing this by doing as much as you can per restart.

For example, I restarted twice to add it to the domain and then again to add the domain as an Identity Source

## Lab Process

<img width="991" height="616" alt="{B6562E33-C790-43C2-A51F-775F8CE93F6B}" src="https://github.com/user-attachments/assets/cfa8f924-d738-40b4-b2c6-7745fe57d41d" />
<img width="989" height="596" alt="{FD6A962D-3EA8-4363-97F4-575AD64A7D9E}" src="https://github.com/user-attachments/assets/ea131225-b006-4a81-a0b0-1ae46597d366" />
<img width="696" height="155" alt="{F0533B5D-2BB4-4E1F-9504-259998A9398A}" src="https://github.com/user-attachments/assets/ed47835d-c540-43e5-a51c-cf4f44a23c66" />
<img width="767" height="571" alt="{636099D3-1002-4C6A-8B76-B460C9607B06}" src="https://github.com/user-attachments/assets/18d36f23-54ec-491a-b87d-01de8ca9fac8" />
<img width="528" height="410" alt="{79916537-C441-43ED-B646-13626F785BBC}" src="https://github.com/user-attachments/assets/4d75efea-0f29-4f05-9ead-f9a1258b767f" />
<img width="992" height="409" alt="{981B752B-E9EA-4501-89BE-5CDA5F698290}" src="https://github.com/user-attachments/assets/2cf04b31-660a-43e2-8bc7-89a5fb949dcf" />
<img width="438" height="167" alt="{F42A8BD3-077F-4873-9895-D8BF91065657}" src="https://github.com/user-attachments/assets/ce291fbe-e303-4e07-8243-f01445fdf993" />
<img width="817" height="641" alt="{D26B6064-6626-4F5E-9F91-1A4ECA3DD928}" src="https://github.com/user-attachments/assets/5d25beb1-cbd9-428d-b058-df5c71cda554" />
<img width="735" height="260" alt="{FA00D361-3ADE-4F19-B9BF-F0C47D5CFC9A}" src="https://github.com/user-attachments/assets/ab903bb8-7196-47f3-a778-84df9fb7f6f7" />
<img width="1190" height="408" alt="{91B0E9A3-8E5B-4CF6-BAC2-AAC814CD1148}" src="https://github.com/user-attachments/assets/6d1de4b6-5e0d-4f77-945a-eb7a03fcbeeb" />
<img width="593" height="174" alt="{AC9EC5BD-38E9-4210-8CD6-6BAD9C45194A}" src="https://github.com/user-attachments/assets/0151ff6b-cc2d-4b23-96dd-380036b626fb" />
<img width="577" height="598" alt="{818B774D-7A5B-4B44-A590-1E55FFF988BE}" src="https://github.com/user-attachments/assets/1e16b99a-e40a-4fd3-8dd0-47ad8dcc9c33" />
<img width="474" height="261" alt="{19547F2D-F8F9-4B2C-B333-5054A8D27553}" src="https://github.com/user-attachments/assets/c3bc649e-7850-4a89-aacb-2c0afc64c4af" />
<img width="812" height="229" alt="{28B03BC1-2A49-4699-9438-7EA912C11F02}" src="https://github.com/user-attachments/assets/605a1d31-2fb9-4d3b-b28a-a8cf3d7b14b2" />
<img width="1170" height="477" alt="{718A0F94-8B73-4DAF-A134-E93FD486D9FB}" src="https://github.com/user-attachments/assets/3e1c5a11-4e8f-49c2-a959-e1d1dc7e1c82" />
<img width="623" height="499" alt="{22590EC5-D61E-48EA-A299-8A5F2054EEE5}" src="https://github.com/user-attachments/assets/73bea511-413a-454a-b1aa-daf9ebe94ef8" />
<img width="599" height="469" alt="{4CE6AAB1-684C-4D92-AB33-8ABD35468849}" src="https://github.com/user-attachments/assets/f3daed37-7caa-4b05-997c-5798f774b025" />

Script I Used (NOT WRITTEN BY ME)

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
# a good time to complete via remote ssh
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
Write-Host "Create a deployer user: Enter Password"
$pw = Read-Host -AsSecureString
New-LocalUser -Name deployer -Password $pw -AccountNeverExpires -PasswordNeverExpires:$true
Add-LocalGroupMember -Group Administrators -Member deployer
Write-Host "Pull down unattend.xml and then sysprep the box"
wget https://raw.githubusercontent.com/gmcyber/480share/master/unattend.xml -Outfile C:\Unattend.xml
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
Write-Host "Set Power to High Performance"
powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
```

<img width="375" height="253" alt="{4D46927E-ABD5-420D-BB1F-1B67DA7D6A9C}" src="https://github.com/user-attachments/assets/9c208f01-2c46-447c-98fe-cf9bdd683c70" />
<img width="801" height="223" alt="{FF7D5B8C-DBDD-4F2E-B703-311D93AD3CB4}" src="https://github.com/user-attachments/assets/becb88e9-0c34-482f-81cb-1d6fa9166307" />
<img width="669" height="330" alt="{042373BF-C7E8-44F8-AF13-3FE9B8ECE4FA}" src="https://github.com/user-attachments/assets/63239321-210c-4722-9438-ecd7f8db553a" />
<img width="602" height="229" alt="{215F080A-E9B6-4510-AE49-D04AD75AA4E6}" src="https://github.com/user-attachments/assets/4abb24bd-f903-4587-8a86-273da7ddacad" />
<img width="789" height="276" alt="{C6C4137C-3931-46C7-B173-8CD34A4117D5}" src="https://github.com/user-attachments/assets/91344853-0902-4770-b6c5-99e81de77d7b" />
<img width="959" height="216" alt="{F7F51785-E655-4401-8329-29D28D82E565}" src="https://github.com/user-attachments/assets/d9f25baf-f592-4c1c-a8f4-3e02868bc080" />
<img width="925" height="140" alt="image" src="https://github.com/user-attachments/assets/fcd66ae6-42c5-4893-9f11-7204b6ddf563" />
<img width="703" height="442" alt="{3A4B22A3-6F16-435B-9593-36FABAC5DC8A}" src="https://github.com/user-attachments/assets/71753804-8175-41a4-9c53-9091dd458539" />
<img width="944" height="383" alt="{A9649B6E-7242-4B45-9969-FD3A7006E14D}" src="https://github.com/user-attachments/assets/b1ba2236-928b-46b0-9725-740e548b844e" />
<img width="863" height="198" alt="{BBB19915-07CE-40AC-8A54-317329A4F5EC}" src="https://github.com/user-attachments/assets/9d74a2ac-cd17-4e35-9ef8-aab10d045c25" />
<img width="1180" height="93" alt="{2B26A22F-B407-49F5-9267-38DE51439D79}" src="https://github.com/user-attachments/assets/269b1a91-5c7e-4aa6-af04-9d0317570df0" />
<img width="1184" height="713" alt="{0E7E2F1C-A6DA-41B5-99EE-18671952AB0B}" src="https://github.com/user-attachments/assets/ac158f88-60a7-439d-bb23-5596440ba05c" />
<img width="1105" height="762" alt="{687C383C-491A-4329-A6A3-4715BD4B7815}" src="https://github.com/user-attachments/assets/d08b468e-c99b-4501-a540-45b8d24dc07a" />
<img width="880" height="359" alt="{4E03446B-B85B-4236-9894-FBD22AE83A7C}" src="https://github.com/user-attachments/assets/b4370e0f-2a44-44e2-bbf8-3edb540bdaaf" />
<img width="1033" height="640" alt="{35ACF553-111D-42F5-A2F5-D0BA5656D660}" src="https://github.com/user-attachments/assets/09c47ba2-b0cf-4a2c-9c7f-a22196b46852" />
<img width="1256" height="498" alt="{D0024364-B7F8-42A9-940B-E8BBA2746430}" src="https://github.com/user-attachments/assets/95716467-7d79-419b-9cca-08fc3b5a6c79" />
<img width="467" height="139" alt="{FD2490F4-39F5-4803-98CB-7A3FD9EE8094}" src="https://github.com/user-attachments/assets/7bb0ea7f-c652-4014-a7ba-bb8c13ca512f" />
<img width="828" height="307" alt="{53140892-482A-4404-8767-59E58B449684}" src="https://github.com/user-attachments/assets/1b117ef2-09f5-4e1d-b9b1-38bfd891b0b3" />
<img width="802" height="607" alt="{A5969265-8B02-4159-BB7B-2BFA76CBEB9F}" src="https://github.com/user-attachments/assets/04cbe019-de6e-4223-9fa2-67bec715b29f" />
<img width="882" height="299" alt="{EEE381FF-97DD-4752-AFC8-18596F4256E6}" src="https://github.com/user-attachments/assets/74295883-977a-4ffe-8240-ec876fe80801" />
<img width="1212" height="867" alt="{3EFA4772-500C-4C8D-B696-ACC7D018DDBF}" src="https://github.com/user-attachments/assets/ca9d8571-0938-4c07-b74a-59331ae4e41b" />
<img width="1215" height="863" alt="{DE1541E9-9E1E-4444-A4AC-B22ADE2BD9BC}" src="https://github.com/user-attachments/assets/8931174e-86b6-40a1-8d28-455ceaf58226" />
<img width="1222" height="869" alt="{7FE99C7E-A932-4C1A-BD8F-CA9952935438}" src="https://github.com/user-attachments/assets/2a25bff9-6701-4db4-9bdc-4af74b6c3e97" />
<img width="851" height="723" alt="{0894A91F-4397-4FA0-95AA-D40A5F37334C}" src="https://github.com/user-attachments/assets/b640c37e-4f4b-4910-9732-8930d9377464" />
<img width="1231" height="821" alt="{192452BC-63E7-484C-879E-8C29736EF80C}" src="https://github.com/user-attachments/assets/7c7060b0-6e52-4ea8-ab5e-309a1986c507" />
<img width="1087" height="381" alt="{DDCBAAAE-18F8-4042-B3D4-EC85D2EC1D88}" src="https://github.com/user-attachments/assets/084b09e8-dd7a-45d1-9eea-a34add248d03" />
<img width="1242" height="869" alt="{B320AC10-966D-49BC-A9E9-25F3F65AE45D}" src="https://github.com/user-attachments/assets/db2cb2c0-e5a9-41e7-b35e-116042d02b72" />
<img width="1222" height="878" alt="{82297D0B-5AB5-48DF-9A49-E2B940082911}" src="https://github.com/user-attachments/assets/d5558916-b0b3-4b48-a435-26c88d490b0f" />
<img width="657" height="114" alt="{6B7DD42D-B58C-4FB4-8EA0-B3B26E3BC897}" src="https://github.com/user-attachments/assets/30429357-6603-47b1-bb3e-0ebbcb1bb8fa" />
<img width="1202" height="754" alt="{F22869C0-FACA-4A58-888E-8376686653F5}" src="https://github.com/user-attachments/assets/dd017f36-0fe6-4f1a-92b8-bbe0c05fd3dc" />
<img width="1129" height="549" alt="{15CD9AF7-56EF-406E-B4ED-8AAD2C4C1179}" src="https://github.com/user-attachments/assets/1cc40600-4155-4e59-82eb-c4e5337bf20f" />
<img width="1138" height="552" alt="{BB01E26E-7D49-4424-82E9-BE5C9BCF007D}" src="https://github.com/user-attachments/assets/070c8429-0767-4a34-a0b4-9906d3d12690" />
<img width="1003" height="550" alt="{F3984801-F6A6-46F3-BCD9-6331DFFB454E}" src="https://github.com/user-attachments/assets/f132b820-33cf-4d9f-aacc-288ea7a59165" />
<img width="766" height="272" alt="{BF30CCB5-5539-4CD7-B77C-4AD2FF71067C}" src="https://github.com/user-attachments/assets/25c4d8dc-577d-47ee-8647-170613b35fef" />
<img width="730" height="314" alt="{11620C2A-7CD1-4E40-95EA-A6E84ED31509}" src="https://github.com/user-attachments/assets/76ec79a1-2739-4df7-b625-a5f4c2e6d7ca" />
<img width="1064" height="630" alt="{E9F215E9-18E7-4F42-A187-23897C6E7055}" src="https://github.com/user-attachments/assets/55bd51fe-b925-4488-bb4d-36c5554eb554" />
