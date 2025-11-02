## Making Nested ESXi

### 1. Make PTR Records before starting

```
Add-DnsServerResourceRecordA -ZoneName "james.local" -Name "nested01" -IPv4Address "10.0.17.20" -CreatePtr
```

```
Get-DnsServerResourceRecord -ZoneName james.local -RRType A
```

### 2. Configure Auto Start

Using the ESXi web console, make sure that your machines autostart in the correct order.

I will be doing

   1. pfSense

   2. mgmt01

   3. Domain Controller

   4. vCenter
  
Under “actions” for the VMs - Enable Autostart in the order listed

Then, go to Host-Manage-System-Autostart

Edit Settings - Enable Autostart on Host

Verify order is correct

### 3. Deploy ESXi with an OVA Template File

From vCenter - Deploy OVF Template (This will create a new VM from the Template)

   * Use locally downloaded file

   * Make sure to change the Virtual Machine Name to nested1

### 4. Add these nested hypervisors to your datacenter.

Right click your datacenter > Add Host