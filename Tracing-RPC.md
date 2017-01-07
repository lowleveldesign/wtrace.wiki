Starting from version 1.2 wtrace supports RPC and ALPC tracing. All client requests are shown, as well as [the most probable](http://stackoverflow.com/questions/41504738/how-to-correlate-rpc-calls-in-etw-traces) server responses. 

An example trace might look as follows:

```
4317.5999 (8424.15088) RpcClientCall/Stop  --- NamedPipes --> 6bffd098-a112-3610-9833-46c3f87e345a (\PIPE\wkssvc) 11
4317.7007 (8424.15088) RpcClientCall/Start --- LRPC --> 53825514-1183-4934-a0f4-cfdc51c3389b (LSMApi) 0 NULL
4317.8605 (8424.15088) RpcServerCall/Start <-- LRPC --- 53825514-1183-4934-a0f4-cfdc51c3389b (LSMApi) 0 NULL (96.5612)
4317.9506 (96.5612) RpcServerCall/Stop  <-- LRPC --- 53825514-1183-4934-a0f4-cfdc51c3389b (LSMApi) 0 NULL (96.5612)
4317.9738 (8424.15088) RpcClientCall/Stop  --- LRPC --> 53825514-1183-4934-a0f4-cfdc51c3389b (LSMApi) 0 NULL
4318.0247 (8424.15088) RpcClientCall/Start --- NamedPipes --> c8cb7687-e6d3-11d2-a958-00c04f682e16 (\PIPE\DAV RPC SERVICE) 17
4318.3643 (8424.15088) RpcClientCall/Stop  --- NamedPipes --> c8cb7687-e6d3-11d2-a958-00c04f682e16 (\PIPE\DAV RPC SERVICE) 17
4318.3937 (8424.15088) RpcClientCall/Start --- NamedPipes --> c8cb7687-e6d3-11d2-a958-00c04f682e16 (\PIPE\DAV RPC SERVICE) 17
4318.4732 (8424.15088) RpcClientCall/Stop  --- NamedPipes --> c8cb7687-e6d3-11d2-a958-00c04f682e16 (\PIPE\DAV RPC SERVICE) 17
4318.4821 (8424.15088) RpcClientCall/Start --- NamedPipes --> c8cb7687-e6d3-11d2-a958-00c04f682e16 (\PIPE\DAV RPC SERVICE) 5
4318.5838 (8424.15088) RpcClientCall/Stop  --- NamedPipes --> c8cb7687-e6d3-11d2-a958-00c04f682e16 (\PIPE\DAV RPC SERVICE) 5
```

Let's disassemble the first request: `4317.5999 (8424.15088) RpcClientCall/Stop  --- NamedPipes --> 6bffd098-a112-3610-9833-46c3f87e345a (\PIPE\wkssvc) 11`:

- 4317.5999 - time in ms from the trace start
- (8424.15088) - process and thread ID of the client
- RpcClientCall/Stop - event name
- NamedPipes - protocol used in the RPC communication
- 6bffd098-a112-3610-9833-46c3f87e345a - InterfaceUuid 
- (\PIPE\wkssvc) - RPC endpoint name
- 11 - procedure number

You may later check in [RpcView](http://rpcview.org/) which method exactly was called by our process. For example:

![rpcview-screenshot](https://raw.githubusercontent.com/lowleveldesign/wtrace/master/docs/rpcview-screenshot.png)

You may also send the output of the wtrace to **[procmon](https://technet.microsoft.com/en-us/sysinternals/processmonitor)** using **[send2procmon](https://github.com/lowleveldesign/send2procmon)**, for example (procmon must be running and recording):

```
> .\wtrace notepad | select-string "Rpc.*Call" | send2procmon
```
