<h1>Active Directory Backup and Disaster Recovery Lab</h1>

<h2>Description</h2>
This project documents multi-tiered backup, recovery, and high-availability disaster recovery (DR) procedures for a simulated enterprise Active Directory environment (corp.lab).
<br>
<br>
Building upon a dual-Domain Controller topology featuring a Windows Server 2022 GUI primary controller (DC01) and a Windows Server 2022 Core secondary controller (DC02), this lab validates object-level recovery, bare-metal System State restoration via Directory Services Restore Mode (DSRM), and emergency FSMO role seizure.
<br>
<br>


<h2>Utilities Used</h2>

- <b>Active Directory Domain Services (AD DS) & Recycle Bin</b> 
- <b>Windows Server Backup (wbadmin)</b>
- <b>Active Directory Administrative Center (ADAC)</b>
- <b>NTDSUTIL (Metadata Cleanup)</b>
- <b>Windows PowerShell & Robocopy</b>
- <b>• Oracle VM VirtualBox (Snapshots)</b>

<h2>Environments Used </h2>

- <b>Windows Server 2022 GUI (Primary Domain Controller — DC01)</b>
- <b>Windows Server 2022 Core (Replica Domain Controller — DC02)</b>
- <b>Domain: corp.lab</b>
- <b>• Isolated Internal Virtual Network</b>

<h2>Walk-through:</h2>
<br>
<p align="center">
1. Gracefully shut down both DC01 and DC02 in VirtualBox so they are completely powered off to prevent Active Directory database corruption or USN rollback. <br />
 <br>
2. Created offline baseline snapshots (Baseline_Before_DR_Lab) for both VMs in VirtualBox Manager prior to executing any destructive disaster recovery tests. <br />
 <br>
<img src="https://github.com/user-attachments/assets/32a44ab5-5728-4f4f-a383-8294ccf2c067" height="80%" width="80%" alt="Launch VMs"/>
<br />
<br />
3. Powered both VMs back on and forced an immediate forest-wide replication cycle on DC01 (repadmin /syncall /AePdq) to ensure both domain controllers were completely synchronized. <br />
 <br>
4. Activated the Active Directory Recycle Bin across the corp.lab forest via PowerShell (Enable-ADOptionalFeature). <br />
 <br>
5. Stripped accidental deletion protection from the target Organizational Unit (OU=HR,OU=Staff,DC=corp,DC=lab) and recursively deleted the container along with all child user accounts. <br />
 <br>
<img src="https://github.com/user-attachments/assets/4af0147a-6579-4aae-8361-41b00be8e099" height="80%" width="80%" alt="Server Network"/>
<br />
<br />
6. 6. Restored the parent HR OU container first, then piped a filtered Get-ADObject query matching the LastKnownParent attribute into Restore-ADObject to bulk-recover all deleted user accounts with their SIDs and group memberships intact. 
 <br>
7. Provisioned an offsite network backup repository on DC02 Core by creating a local folder (C:\BackupRepository) and sharing it over the network (\\DC02\Backups) via PowerShell (New-SmbShare).
 <br>
8. Attached a dedicated 40 GB virtual disk (E:) to DC01 for local staging and installed the Windows-Server-Backup feature.
 <br>
<img src="https://github.com/user-attachments/assets/11ee8e29-8147-4756-a59f-0c93214158ef" width="80%" alt="Active Directory"/>
<br />
<br />
9. Captured a full System State backup (ntds.dit, Registry, SYSVOL, and boot files) to the local staging drive using wbadmin start systemstatebackup.<br/>
<br />
10. Mirrored the WindowsImageBackup folder over the internal virtual network to \\DC02\Backups using robocopy for offsite redundancy.  <br/>
 <br>
<img src="https://github.com/user-attachments/assets/9c2c1acf-352d-4513-8b5f-b728289683d3"  height="80%" width="80%" alt="DNS Forward Lookup"/>
 <br>
<img src="https://github.com/user-attachments/assets/938185e3-7ced-4391-8919-b51d22e797ba" height="80%" width="80%" alt="DNS reverse Lookup"/>
<br />
<br />
11. Configured DC01 to boot into Directory Services Restore Mode (DSRM) using bcdedit /set safeboot dsrepair and restarted the server to simulate a corrupted database. <br/>
 <br>
<img src="https://github.com/user-attachments/assets/3abf43e3-26fe-427a-86aa-e08b73a43298" height="80%" width="80%" alt="Static IPv4"/>
<br />
<br />
12. Authenticated locally in DSRM, retrieved the backup timestamp identifier via wbadmin get versions, and executed wbadmin start systemstaterecovery to roll back the Active Directory database.
 <br>
<img src="https://github.com/user-attachments/assets/11ee8e29-8147-4756-a59f-0c93214158ef" width="80%" alt="Active Directory"/>
<br />
<br />
13. Cleared the safeboot flag (bcdedit /deletevalue safeboot) and rebooted DC01 into normal mode, confirming replication catch-up from DC02.
 <br>
<img src="https://github.com/user-attachments/assets/11ee8e29-8147-4756-a59f-0c93214158ef" width="80%" alt="Active Directory"/>
<br />
<br />
14. Forcefully powered off DC01 in VirtualBox to simulate a catastrophic hardware failure while it held all five FSMO roles.
 <br>
<img src="https://github.com/user-attachments/assets/11ee8e29-8147-4756-a59f-0c93214158ef" width="80%" alt="Active Directory"/>
<br />
<br />
15. Logged into DC02 Core and forcefully seized the Schema Master, Domain Naming Master, PDC Emulator, RID Master, and Infrastructure Master roles via PowerShell (Move-ADDirectoryServerOperationMasterRole -Force).
 <br>
<img src="https://github.com/user-attachments/assets/11ee8e29-8147-4756-a59f-0c93214158ef" width="80%" alt="Active Directory"/>
<br />
<br />
16. Executed ntdsutil (metadata cleanup) on DC02 Core to purge DC01's orphaned server and NTDS objects from Active Directory Sites and Services.
 <br>
<img src="https://github.com/user-attachments/assets/11ee8e29-8147-4756-a59f-0c93214158ef" width="80%" alt="Active Directory"/>
<br />
<br />
17. Removed DC01's leftover Host (A) resource record from the corp.lab DNS zone using Remove-DnsServerResourceRecord to prevent client authentication timeouts.
 <br>
<img src="https://github.com/user-attachments/assets/11ee8e29-8147-4756-a59f-0c93214158ef" width="80%" alt="Active Directory"/>
<br />
<br />
18. 1. Powered off both virtual machines in VirtualBox Manager and restored the Baseline_Before_DR_Lab offline snapshots for DC01 and DC02 to cleanly revert the environment back to its original dual-DC state.
 <br>
<img src="https://github.com/user-attachments/assets/11ee8e29-8147-4756-a59f-0c93214158ef" width="80%" alt="Active Directory"/>
<br />
<br />

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
