Wtrace does not contain any filtering engine, and simply sends all its output to the Standard Output. It is then easy to pass this output to a filtering command, using the command line pipe operator. Below you may find sample filtering scenarios for Powershell and Classic Command Line.

### Powershell

In Powershell you should use one of the cmdlets, which is able to process the piped data in real-time. Otherwise, Powershell buffers all the output, and passes it through the pipeline after the first application exited. One of the cmdlets which is safe to use is the **Select-String** command. For instance to filter all the `FileIO/Write` operations one might use the following construct:

```
> .\wtrace notepad | select-string -SimpleMatch "FileIO/Write"
```

**IMPORTANT**: if you are using pipeline in Powershell, use Ctrl+Break to stop tracing. When pipelines are used, Powershell kills all the native commands when Ctrl+C is pressed. 

### Classic Command Line

A useful tool to use is the **findstr**. TO filter the `FileIO/Write` events you may execute:

```
> wtrace notepad | findstr  "FileIO/Write"
```