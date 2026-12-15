# Windows Registry Forensics

## 1. Objective

To examine Windows Registry hives and forensic artefact keys to identify system configuration details, user activity, recently accessed files, application execution history, and persistence mechanisms.

The practical focuses on analysing the SYSTEM, SOFTWARE, SAM, SECURITY, and NTUSER.DAT registry hives for digital forensic investigation.

## 2. Theory and Concepts

### 2.1 Windows Registry

The Windows Registry is a hierarchical database that stores low-level operating system configurations, hardware settings, user preferences, and application information.

### 2.2 Important Registry Hives

| Registry Hive | Forensic Significance |
|---|---|
| SAM | Stores local user account information and security-related data. |
| SYSTEM | Contains boot configuration, hardware information, services, and control sets. |
| SOFTWARE | Stores installed application details and system-wide configurations. |
| SECURITY | Contains local security policy and security-related information. |
| NTUSER.DAT | Stores user-specific settings, preferences, and activity-related artefacts. |

### 2.3 Important Forensic Artefacts

- **RunMRU:** Records commands entered through the Windows Run dialog.
- **RecentDocs:** Maintains information about recently accessed documents.
- **Run Keys:** Identifies programs configured to execute automatically during system startup.

### 2.4 Forensic Significance

Windows Registry analysis helps investigators:

- Identify recently executed commands and applications.
- Examine recently accessed documents.
- Investigate application persistence mechanisms.
- Identify connected USB storage devices.
- Examine network configuration and connection profiles.
- Reconstruct aspects of user activity.

## 3. Requirements and Tools Used

**Operating System:** Windows

**Working Directory:** `C:\Forensics_Output\`

**Tools:**
- Windows Registry Editor (`regedit`)
- Command Prompt (`cmd`)
- PowerShell
- Windows Registry Query (`reg query`)

## 4. Practical Implementation

### Step 1: Create the Registry Analysis Directory

Open Command Prompt and execute:

```cmd
mkdir C:\Forensics_Output\Registry_Analysis
```

<img width="948" height="312" alt="Screenshot (951)" src="https://github.com/user-attachments/assets/04dc5889-b024-401c-9aed-e75741705d71" />

**Verification:**

```cmd
dir C:\Forensics_Output
```

The `Registry_Analysis` directory should appear in the output.

<img width="1247" height="1000" alt="Screenshot (952)" src="https://github.com/user-attachments/assets/664a207d-c177-4766-ac1b-4440ec068132" />

### Step 2: Access Windows Registry Editor

1. Press `Win + R`.
2. Type `regedit` and press Enter.
3. Navigate through the registry hierarchy.
4. Examine the primary registry locations:
   - `HKEY_LOCAL_MACHINE (HKLM)`
   - `HKEY_CURRENT_USER (HKCU)`

<img width="915" height="655" alt="Screenshot (950)" src="https://github.com/user-attachments/assets/5b97f4d7-3520-4837-9ebe-76f1de4232de" />

**Verification:** Registry Editor should open and display the hierarchical registry structure.

### Step 3: Examine Important Forensic Artefacts

The following registry paths were selected for examination.

**A. Recently Executed Commands (RunMRU)**

```text
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU
```

<img width="1244" height="1015" alt="Screenshot (972)" src="https://github.com/user-attachments/assets/4c091963-0f86-4828-96b5-f798ffade6d3" />

Purpose: Identifies commands entered through the Windows Run dialog.

**B. Recently Accessed Documents (RecentDocs)**

```text
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs
```

<img width="1253" height="1007" alt="Screenshot (973)" src="https://github.com/user-attachments/assets/69f04a4c-20fb-49de-914f-2accdf29bfdf" />

Purpose: Provides information about recently accessed documents.

**C. Application Persistence (Run Keys)**

```text
HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run
```

<img width="1252" height="1005" alt="Screenshot (976)" src="https://github.com/user-attachments/assets/ff6c0e50-6902-4e66-b85f-a7010df245c7" />

Purpose: Identifies applications configured to launch automatically during system startup.

**Verification:** Inspect the registry value names and associated data to identify relevant activity and application paths.

### Step 4: Export Registry Artefacts

1. Open Registry Editor.
2. Navigate to the required forensic artefact key.
3. Right-click the selected key.
4. Choose **Export**.
5. Save the exported file as:

```text
registry_artifact_export.reg
```

<img width="1259" height="979" alt="Screenshot (979)" src="https://github.com/user-attachments/assets/bbd6aaa9-4201-4ad6-bbcc-afb6b938708f" />

Save it inside:

```text
C:\Forensics_Output\Registry_Analysis\
```

<img width="1247" height="985" alt="Screenshot (980)" src="https://github.com/user-attachments/assets/3ab0bf2a-c3b0-4535-90b4-b1e022abb3cb" />
<img width="1250" height="1001" alt="Screenshot (981)" src="https://github.com/user-attachments/assets/20307271-1db1-4dbe-a4be-0a144c209ef3" />


### Step 5: Collect Registry Information Using Command Prompt

Execute the following command to query RunMRU entries:

```cmd
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU" /s > C:\Forensics_Output\Registry_Analysis\registry_log.txt
```

<img width="1250" height="349" alt="Screenshot (983)" src="https://github.com/user-attachments/assets/3628563d-03c2-4f8d-957e-678c01cd5813" />

This command retrieves the registry entries and redirects the output into a text file.

**Verification:**

Navigate to:

```text
C:\Forensics_Output\Registry_Analysis\
```

<img width="1250" height="349" alt="Screenshot (983)" src="https://github.com/user-attachments/assets/77e2d50a-a4bf-4553-999d-22b9b332398c" />

Confirm the presence of:
- `registry_artifact_export.reg`
- `registry_log.txt`

## 5. Observations and Results

- Successfully accessed Windows Registry Editor.
- Examined important registry locations associated with user activity and application execution.
- Identified RunMRU, RecentDocs, and Run Keys as relevant forensic artefacts.
- Exported selected registry keys for documentation.
- Generated a text log containing registry query output.

## 6. Conclusion

Windows Registry analysis provides valuable information for digital forensic investigations. By examining registry hives and specific artefact keys, investigators can identify user activity, application execution history, system configurations, and potential persistence mechanisms.

The practical demonstrated how to navigate, inspect, export, and document Windows Registry artefacts using Registry Editor and Command Prompt.

## 7. Skills Learned

- Windows Registry Navigation
- Registry Hive Identification
- Windows User Activity Analysis
- Registry Artefact Examination
- Application Persistence Analysis
- Registry Export and Documentation
- Command-Line Forensic Investigation
