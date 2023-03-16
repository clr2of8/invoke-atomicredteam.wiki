The Atomic Runner functionality allows you to run a configurable list of atomic tests unattended in a way that aids prevention and detection reporting. The scripts are designed to run all the tests you have listed in the CSV. The CSV file can specify custom input arguments and execution timeout values as well.

This script works for Windows, Linux and MacOS. You need to have PowerShell Core installed on Linux/MacOS to use these scripts

# Setup and Configuration
## Install `Atomic Red Team` and `Invoke-AtomicRedTeam`

```powershell
IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing);
Install-AtomicRedTeam -getAtomics -Force -noPayloads
```
## Create a Schedule

## Enable Atomic Tests on the Schedule File

Edit the schedule file to enable some atomics to run (these will all run every X minutes as calculated using the **scheduleTimeSpan** and the number of atomic tests enabled on your schedule). By default, the schedule will be located at **<basePath>\\AtomicRunner\\AtomcRunnerSchedule.csv**

Example **AtomicRunnerSchedule.csv**:
|Order|Technique|TestName|auto_generated_guid|supported_platforms|TimeoutSeconds|InputArgs|AtomicsFolder|enabled|notes|
|---|---|---|---|---|---|---|---|---|---|
||T1003.001|Dump LSASS.exe Memory using ProcDump|0be2230c-9ab3-4ac2-8826-3199b9a0ebf8|windows|120|"@{""output_file""=""C:\Users\art\lsassd.dmp""}"|Public|TRUE||
||T1007|System Service Discovery|89676ba1-b1f8-47ee-b940-2e1a113ebc71|windows|120||Private|TRUE||

* The Order column is only used for your convenience if you want to sort the schedule in Excel.
* You can set a custom timout value with the TimeoutSeconds column.
* The example shows how to pass custom InputArgs to the atomic.
* Notes is only for your reference and not used programmatically.

# Execute Atomics Tests from the CSV Schedule
