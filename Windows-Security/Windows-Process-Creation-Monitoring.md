# Windows Process Creation Monitoring

## Objective
Monitor Windows process creation activities using Windows Security Event Logs and Splunk. Understand parent-child process relationships, investigate command-line activity, and identify potentially suspicious process execution.

## 1. Windows Event ID 4688

**Event ID 4688 – A new process has been created.**

Windows generates this event whenever a new process starts.

A process is an instance of a running program, such as:
- `notepad.exe`
- `cmd.exe`
- `powershell.exe`
- `chrome.exe`

### Important Event Fields

| Field | Description |
|---|---|
| New Process Name | Name and path of the newly created process. |
| Creator Process Name | Name and path of the process that started it. |
| Account Name | Account associated with the process creation event. |
| Process Command Line | Command and arguments used to start the process. |
| Token Elevation Type | Indicates the type of security token assigned to the process. |

## 2. Enabling Process Creation Auditing

Initially, Event ID 4688 events were not appearing as expected.

Process Creation auditing was enabled using an elevated Command Prompt:

```cmd
auditpol /set /subcategory:"Process Creation" /success:enable
```

The configuration was verified using PowerShell:

```powershell
auditpol /get /subcategory:"Process Creation"
```

The result confirmed that Success auditing was enabled.

## 3. Enabling Command-Line Logging

The Process Command Line field was initially empty.

Command-line logging was enabled through Windows Registry:

`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit`

A DWORD (32-bit) value was created:

`ProcessCreationIncludeCmdLine_Enabled`

Its value data was set to `1`.

After enabling this setting, newly generated Event ID 4688 events started recording process command-line information.

**Note:** Command-line logging can capture sensitive information if passwords or other secrets are passed as command arguments.

## 4. Monitoring Process Creation in Splunk

The following SPL search was used:

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4688
```

The search returned numerous process creation events, including background processes associated with Splunk.

To narrow the results, process names such as `notepad.exe` and `powershell.exe` were used as search terms.

### Important Fields Investigated

- New Process Name
- Creator Process Name
- Account Name
- Process Command Line

## 5. Parent-Child Process Investigation

A parent process starts another process, which becomes its child process.

Examples:

| Parent Process | Child Process | Analysis |
|---|---|---|
| `cmd.exe` | `notepad.exe` | Normal process activity. |
| `explorer.exe` | `notepad.exe` | Common desktop activity. |
| `splunkd.exe` | `splunk-powershell.exe` | Consistent with observed Splunk background activity. |
| `powershell.exe` | `conhost.exe` | Requires context and further investigation. |
| `winword.exe` | `powershell.exe` | Potentially
