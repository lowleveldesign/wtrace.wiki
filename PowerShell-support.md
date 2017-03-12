In order to filter wtrace output effectively you would need to use one of the cmdlets, which is able to process the piped data in real-time. Otherwise, PowerShell buffers all the output, and passes it through the pipeline after the first application exited. One of the cmdlets which is safe to use is the **Select-String** command. Three different ways of using wtrace in Powershell are listed below. 

### Very basic: just call wtrace.exe 

Wtrace.exe produces strings in the output. To filter all the `FileIO/Write` operations you may use the following construct:

```
> .\wtrace notepad | select-string -SimpleMatch "FileIO/Write"
```

**IMPORTANT**: if you are using pipeline in Powershell, use Ctrl+Break to stop tracing. When pipelines are used, Powershell kills all the native commands when Ctrl+C is pressed. 

### Quick and dirty: use wtrace assembly as a module

Rename wtrace.exe to wtrace.dll and load it as a module `Import-Module .\wtrace.dll`. You should have a new cmdlet available: **Invoke-Wtrace**, which will produce on the output objects of type `PowerShellWtraceEvent`:

```csharp
    public class PowerShellWtraceEvent
    {
        public double TimeStampRelativeInMSec { get; set; }

        public int ProcessId { get; set; }

        public int ThreadId { get; set; }

        public string EventName { get; set; }

        public string EventDetails { get; set; }
    }
```

You may later filter them in the way you want.

### Full support: PowerTrace module

[PowerTrace](https://github.com/lowleveldesign/PowerTrace) module loads wtrace as one of its nested modules. Simply clone the repo to your modules folder. After importing PowerTrace (`ImportModule PowerTrace`) you will have the **Invoke-Wtrace** command available in the session. PowerTrace gives you nice formatting of the output, and I hope that in the future it will contain some more interesting tracing commands.