1. 
### **Nueva Vulnerabilidad**

2. 
**Microsoft Virtual Hard Disk (VHDX) 11 - Remote Code Execution (RCE)**
This PowerShell script (`vdh.ps1`) demonstrates a **soft corruption
vulnerability** in Windows Virtual Hard Disk (VHDX) handling, related to
**CVE-2025-49683**.

**The script performs the following**:
- Creates a new dynamic VHDX file (virtual disk) of 10MB size.
- Mounts the VHDX as a new drive in the system.
- Initializes, partitions, and formats the virtual disk with NTFS.
- Dismounts the VHDX and applies **soft byte-level corruption** at an 8 KB
offset inside the VHDX file.
- Re-mounts the corrupted VHDX to observe potential filesystem or mounting
errors.
- Lists the contents of the corrupted volume to show the impact.
- Creates an **immediate restart batch script (`your-salaries.bat`)**
inside the mounted volume which forces a system restart when executed.
- Offers cleanup options to dismount and delete the corrupted VHDX file.

3. 
| Vulnerabilidad | Severidad | CVE | Impacto|
|-----------------|-----------|------|---------|
| Soft Corruption | 5.5 | 2025-49683 | Medio |
4. 
- **Run the script in an elevated PowerShell session** (Run as
Administrator - The already malicious authorized user):

```powershell
   .\vdh.ps1
```

**The script will**:

 - Create, mount, and format a new VHDX file.

- Corrupt the file at the byte level.

- Re-mount and attempt to read the volume.

- Create a batch file your-salaries.bat inside the mounted drive.

**To trigger an immediate restart, navigate to the mounted drive** 
 (e.g.,D:\) and run:


```
your-salaries.bat
```


- At script end, press 0 to clean up (dismount and delete the corrupted
VHDX), or press any other key to exit and keep the file for further
analysis.

5. [Fuentes](https://www.exploit-db.com/exploits/52394)

~~Gracias Por Ver~~
![hasbulla](https://pbs.twimg.com/media/FICN7aaXEAYN-7r.jpg:large)
