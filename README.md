# Blocking_Removable_Media
This project outlines and implements the blocking and configuration to block removable media.

# Environments and Technologies Used
VMware

Active Directory Domain Services

# Operating Systems Used
Windows Server 2022

# Configuration

### Step 1

* From Server Manager Dashboard, go to Tools > Group Policy Management.
![1](https://github.com/user-attachments/assets/79422e18-a8c3-4c7d-9f53-2515b85c74fa)

### Step 2
* On the Group Policy Management console, expand your Forest: "your forest name", then expand Domains if already not expanded.
* Multiple GPOs simplify GPO documentation and maintenance.
* Right-click your forest and select Create a GPO in this domain, and link it here.
![2](https://github.com/user-attachments/assets/ced0b9f0-5863-4110-ab5c-c1d47dc0a9c5)

### Step 3
* On the New GPO dialog box, type:
* Removable media, Click OK.

### Step 4
* Right-click Removable media and select Edit.

![4](https://github.com/user-attachments/assets/160ea050-2538-417c-a548-07620bd4b84a)

### Step 5
* On the Group Policy Management Editor window, navigate to Computer Configuration > Policies > Administrative Templates > System and select Removable Storage Access.
* On the details pane on the right side, right-click on Removable Disks: Deny write access and select Edit.

![5](https://github.com/user-attachments/assets/d9fdcc46-267b-4525-b79c-883bc5edebb1)

### Step 6
* From the Removable Disks: Deny write access dialog box, select Enabled.
* Click OK.

![6](https://github.com/user-attachments/assets/562b6eac-d9b9-4bc3-bd83-b83cf4fc3f80)

🎉Congratulations! You have implementated a a security policy that prevents users from saving, copying, modifying, or deleting files on portable storage devices like USB drives, SD cards, or external hard drives!🎉
