# Microsoft Purview Information Protection Scanner: Beginner Learning Notes

> **Learning goal:** Understand what the scanner does, install it in a lab, and run your first safe discovery scan.

## 1. What does it do?

Imagine an organization has thousands of files stored on a file server. Some contain credit card numbers, employee details, or confidential information. Checking them manually would take forever.

**The Microsoft Purview Information Protection scanner** is a Windows service that can:

1. **Discover** files in supported on-premises network shares and SharePoint Server libraries.
2. **Inspect** file content for sensitive information using supported detection rules.
3. **Classify and label** matching files using Microsoft Purview sensitivity labels.
4. **Protect** files, including encryption, when the configured label and policy require it.

**Simple example:** A file on `\\FILESERVER\HR` contains employee identification information. A configured rule recognizes the content and the scanner can apply the appropriate sensitivity label.

**Remember:** The scanner is mainly for on-premises repositories. It is not the EDM Upload Agent, and it is not how you scan SharePoint Online or OneDrive as scanner repositories.

## 2. How does it work?

`On-premises files -> Scanner reads content -> Purview classification rules -> Discovery report or sensitivity label/protection`

The scanner needs a Windows service, a SQL database for its configuration and operational data, authentication to Microsoft Purview, and access to the file locations.

## 3. Before installation: checklist

- [ ] Supported **64-bit Windows Server** for production (a supported Windows client may be used for non-production evaluation).
- [ ] Suitable server resources (Microsoft's starting guidance: **4 cores, 8 GB RAM, about 10 GB free temporary space**).
- [ ] Supported **SQL Server** instance; SQL Server Express is suitable for a small lab.
- [ ] An **Active Directory scanner service account**, normally synchronized to Microsoft Entra ID, with the required permissions.
- [ ] Local administrator and SQL installation permissions for the person installing the scanner.
- [ ] Access to the intended file shares or supported on-premises SharePoint Server repositories.
- [ ] Appropriate Microsoft 365 licensing, Microsoft Entra authentication, and a sensitivity label published to the scanner account.
- [ ] Latest supported **full Microsoft Purview Information Protection client** (not the PowerShell-only installation).

For production, check all detailed [prerequisites](https://learn.microsoft.com/en-us/purview/deploy-scanner-prereqs) before starting.

## 4. Installation: simple step-by-step

### Step 1: Create a scanner cluster

1. Open [Microsoft Purview](https://purview.microsoft.com/) with an appropriate administrator role.
2. Go to **Settings > Information Protection > Information protection scanner**.
3. Under **Clusters**, select **Add**.
4. Name your cluster, for example `LabScanner`, and save.

**Why?** A cluster is the named configuration for your scanner.

### Step 2: Create a content scan job

1. Open **Content scan jobs > Add**.
2. For a safe first lab, select a **Manual** schedule and turn **Enforce sensitivity labeling policy** **Off**.
3. Save the job.
4. Open its **Repositories** tab and add a test location, such as `\\FILESERVER\TrainingFiles` (replace with your actual share).

**Why?** The scan job tells the scanner *where* to look and *what* to do. Start in discovery mode so your first test does not change file labels.

### Step 3: Install the full client

1. Download the supported Microsoft Purview Information Protection client from the [Microsoft Download Center](https://www.microsoft.com/download/details.aspx?id=53018).
2. Run `PurviewInfoProtection.exe` as administrator and complete setup.
3. Open **Windows PowerShell as Administrator** and verify the module:

```powershell
Import-Module PurviewInformationProtection
Get-Command Install-Scanner
```

**Why?** The client provides the scanner components and PowerShell commands.

### Step 4: Install the scanner Windows service

Use the actual SQL Server instance and cluster name for your environment. For a local SQL Express lab:

```powershell
Install-Scanner -SqlServerInstance 'localhost\SQLEXPRESS' -Cluster 'LabScanner'
```

When prompted, enter the scanner service account in **DOMAIN\username** format and its password. The installing account must have the necessary SQL permissions.

Open **Services** and confirm that **Microsoft Purview Information Protection Scanner** exists.

**Why?** This creates the Windows service and its SQL database.

### Step 5: Configure authentication

The scanner must authenticate to Microsoft Entra so it can retrieve its policies and run unattended. This requires an Entra app registration, appropriate permissions and a token configured with `Set-Authentication` (or the documented certificate-based option, where supported).

Follow the official [Get a Microsoft Entra token for the scanner](https://learn.microsoft.com/en-us/purview/deploy-scanner-configure-install#get-a-microsoft-entra-token-for-the-scanner) procedure for your tenant. Do not paste secrets, passwords, or tokens into your GitHub repository.

**Why?** Installing the Windows service alone does not authorize cloud policy access.

### Step 6: Run a test scan

1. Verify that the scanner service account can read the test share.
2. Keep the scan job **Manual** and **Enforce sensitivity labeling policy = Off** for your first discovery test.
3. Start the job in the Purview scanner interface, or use the PowerShell command:

```powershell
Start-Scan
```

4. Review the scanner job status, logs and discovery results.
5. Only after validating results, configure and test labeling rules in a controlled folder before enabling enforcement.

**Why?** First discover what would be detected; then decide whether to apply labels.

## 5. Quick command reference

| Command                                        | Meaning                                                     |
| ---------------------------------------------- | ----------------------------------------------------------- |
| `Import-Module PurviewInformationProtection` | Load the PowerShell tools.                                  |
| `Install-Scanner`                            | Install the scanner service and SQL configuration database. |
| `Set-Authentication`                         | Configure scanner authentication.                           |
| `Start-Scan`                                 | Start a one-time scan.                                      |

## 6. Common problems

| Problem                            | What to check                                                                              |
| ---------------------------------- | ------------------------------------------------------------------------------------------ |
| `Install-Scanner` not recognized | Full client installed? Module imported? Correct PowerShell session?                        |
| SQL installation fails             | Correct instance name, connectivity and SQL permissions?                                   |
| Scanner cannot access files        | Service account permissions on the share and NTFS folder?                                  |
| Authentication fails               | Entra app registration, permissions, token and account configuration?                      |
| No files detected                  | Repository path, supported file type, job settings and scan logs?                          |
| Labels are not applied             | Is enforcement off? Are labels published to the scanner account, with matching conditions? |

## 7. Knowledge check

1. **Where does the scanner run?** On a Windows machine, normally Windows Server in production.
2. **Why does it need SQL Server?** To store scanner configuration and operational data.
3. **What should you do before enabling labeling?** Run a discovery test and review results.
4. **Does it replace the EDM Upload Agent?** No. The EDM Upload Agent uploads protected reference data for Exact Data Match; the scanner examines files in supported repositories.

## 8. Key takeaway

**The scanner is an automated inspector for on-premises files.** It finds sensitive content and, when configured, applies Purview sensitivity labels and protection.

## Official Microsoft references

- [Overview of the scanner](https://learn.microsoft.com/en-us/purview/deploy-scanner)
- [Scanner prerequisites](https://learn.microsoft.com/en-us/purview/deploy-scanner-prereqs)
- [Configure and install the scanner](https://learn.microsoft.com/en-us/purview/deploy-scanner-configure-install)
- [Install the Information Protection client](https://learn.microsoft.com/en-us/purview/information-protection-client)
- [Install-Scanner PowerShell reference](https://learn.microsoft.com/en-us/powershell/module/purviewinformationprotection/install-scanner)

*These are learning notes. Use the official deployment instructions and your organization's security policies for production installation.*
