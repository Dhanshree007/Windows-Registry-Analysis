# Windows-Registry-Analysis
# Windows Registry Forensics: Analysis of Registry Hives and User Activity

## 1. Objective

To examine important Windows Registry hives, including SYSTEM, SOFTWARE, SAM, SECURITY, and NTUSER.DAT, to identify system configuration details, user activity, recently accessed files, program execution history, and potential persistence mechanisms during a forensic investigation.

## 2. Theory and Key Concepts

### Windows Registry

The Windows Registry is a hierarchical database that stores operating system settings, hardware configurations, user preferences, and application-related information. It plays an important role in digital forensic investigations by providing traces of system and user activity.

### Important Registry Hives

- **SAM (Security Account Manager):** Stores local user account information and related security data.
- **SYSTEM:** Contains system startup configuration, hardware information, services, and control settings.
- **SOFTWARE:** Stores information about installed applications and system-wide software configurations.
- **SECURITY:** Contains local security policies and security-related configuration information.
- **NTUSER.DAT:** Stores user-specific registry settings, preferences, and activity-related artifacts.

### Forensic Significance

Windows Registry artifacts can help investigators identify:

- Recently accessed files and documents.
- Programs executed by a user.
- Applications configured to launch automatically.
- USB device connection history.
- Previously connected network profiles.
- User-specific system configurations and activity.

## 3. Requirements and Tools Used

**Working Directory:** `C:\Forensics_Output\`

**Tools:**
- **Registry Editor (regedit):** Used to navigate and inspect Windows Registry keys and values.
- **Command Prompt (CMD):** Used for directory creation, registry queries, and output logging.
- **PowerShell:** Available for additional registry inspection and forensic data collection.

**Environment:** Windows Operating System.

## 4. Step-by-Step Execution Procedure

### Step 1: Create the Registry Analysis Output Directory

Open Command Prompt and execute:

```cmd
mkdir C:\Forensics_Output\Registry_Analysis
```

**Verification:**

```cmd
dir C:\Forensics_Output
```

Confirm that the `Registry_Analysis` directory has been created successfully.

### Step 2: Access the Windows Registry Editor

1. Press `Win + R` to open the Run dialog.
2. Type `regedit` and press Enter.
3. Navigate through the registry hierarchy.
4. Examine the primary registry locations:
   - `HKEY_LOCAL_MACHINE (HKLM)`
   - `HKEY_CURRENT_USER (HKCU)`

**Verification:** Confirm that Registry Editor opens successfully and displays the registry hierarchy.

### Step 3: Examine Important Forensic Registry Artifacts

Inspect the following registry locations to identify traces of user activity and system configuration.

**A. Recently Executed Commands (RunMRU)**

```text
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU
```

- Stores commands entered through the Windows Run dialog.
- Can provide information about commands previously entered by a user.

**B. Recently Accessed Documents (RecentDocs)**

```text
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs
```

- Maintains information about recently accessed documents.
- Can help identify files with which a user has interacted.

**C. Application Auto-Start and Persistence (Run Key)**

```text
HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run
```

- Contains entries for programs configured to launch automatically during system startup.
- Can help investigators identify potentially unwanted or suspicious startup applications.

**Verification:** Inspect the available registry values and associated data. Record relevant entries and timestamps where available. Note that timestamps are not available for every registry value.

### Step 4: Export and Document Registry Findings

**A. Export Registry Keys**

1. Open Registry Editor.
2. Navigate to the required forensic registry key.
3. Right-click the selected key and choose **Export**.
4. Save the exported file as:

```text
registry_artifact_export.reg
```

5. Store it in:

```text
C:\Forensics_Output\Registry_Analysis\
```

**B. Query and Log Registry Information**

Open Command Prompt and execute:

```cmd
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU" /s > C:\Forensics_Output\Registry_Analysis\registry_log.txt
```

This command retrieves the registry values under the specified RunMRU key and redirects the output into a text file for documentation.

**Verification:**

Navigate to the `Registry_Analysis` directory and confirm the presence of the exported `.reg` file and `registry_log.txt`.

**Evidence Preservation Note:**

Exporting registry keys is useful for documentation and further examination. However, exporting individual keys is not equivalent to acquiring the original registry hive files. In a formal forensic investigation, original evidence should be preserved, acquisition methods documented, and appropriate integrity verification performed using cryptographic hashes.

## 5. Observations and Results

- Successfully accessed Windows Registry Editor and navigated through important registry locations.
- Examined RunMRU, RecentDocs, and application auto-start registry keys.
- Identified registry locations containing information relevant to user activity and system configuration.
- Exported selected registry keys for further examination and documentation.
- Generated a text log containing the queried RunMRU registry information.
- Verified the presence of generated output files in the designated analysis directory.

**Note:** Actual registry entries and findings should be documented based on the values observed during practical execution. Empty keys or unavailable artifacts should be reported accordingly rather than treated as evidence of activity.

## 6. Screenshots and Evidence

Screenshots documenting the practical execution are maintained in a separate `screenshots` directory.

The screenshots may include:

- Registry Editor interface and examined registry keys.
- RunMRU and RecentDocs entries.
- Application auto-start registry location.
- Command Prompt commands and their outputs.
- Exported registry files and generated log file.

These screenshots provide visual documentation of the examination process and its results.

## 7. Conclusion

The practical demonstrated how Windows Registry analysis can support digital forensic investigations by providing information about user activity, recently accessed documents, program execution traces, and application persistence mechanisms.

Important registry locations were examined, and selected artifacts were exported and documented for further forensic analysis.

This exercise provided practical exposure to Windows Registry navigation, artifact identification, registry querying, evidence documentation, and the importance of maintaining evidence integrity.

---

**Category:** Digital Forensics | Windows Forensics | Registry Analysis

**Tools:** Windows Registry Editor | Command Prompt | PowerShell

**Environment:** Windows Operating System
