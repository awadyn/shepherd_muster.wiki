A remote muster runs on a remote server or worker node (relative to the shepherd) alongside a target application.
A remote muster must act in synchrony with its managing shepherd so that it reflects and actualizes control changes made by the shepherd on the target node.

The remote muster is the preliminary and core specialization of a muster.
A remote muster is designed to 1) access a logging framework running natively on the remote node and 2) access native control primitives on the remote node.
The choice of logging framework and control primitives as well as the mechanisms by which to access them are specified upon specializing the remote muster for its target role.


## Core Muster
```
defs.go  muster.go  remote_muster.go  muster_remote.go
```
The core muster functionality remains common between local and remote muster mirrors.
A core muster manages a set of target 'sheep' objects - computational resources - and their attendant log and control objects.
