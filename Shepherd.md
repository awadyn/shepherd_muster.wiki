A shepherd runs on a node separate from the server node/s for which control decisions are to be issued.
A shepherd's role is to gather enough knowledge of the target nodes' execution behavior and use that knowledge to issue control decisions.
These decisions are made to optimize certain outcomes of execution, like performance and energy efficiency.
The technique by which these optimizations are made can be arbitrarily defined to be as simple or as complex as the developer needs.

## Core Shepherd
```
defs.go  muster.go  local_muster.go  shepherd.go
```
A core shepherd encompasses functionality for log and control state management. 
This core functionality ensures that the shepherd's view of execution behavior on a remote node is consistent with the log and control state of that node.

The core functionality is enabled by precise coordination between the shepherd and each of its musters.
This coordination is implemented by maintaining a muster's state as a mirrored state, whereby a local muster - running on the shepherd node - mirrors the state of a corresponding remote muster - running on the target server node. 
A shepherd offloads log and control coordination tasks to its muster's local and remote mirrors.

## Specialized Shepherd
E.g. A shepherd specialized for Bayesian optimization of interrupt coalescing and dynamic voltage scaling control settings based on energy and performance execution behavior:
```
bayopt_main.go  bayopt_muster.go  bayopt_shepherd.go
```
A shepherd is specialized to serve specific optimization goals.
This specialization includes the choice of log metrics and buffer sizes, target control settings on the remote node, the method of log processing, and the method of control setting optimization.

### Log Processing
A shepherd deploys a log processing server that interfaces with the musters running on remote server nodes via grpc calls.
A shepherd processes a log memory buffer whenever the log processing server is signaled by a muster about a full log memory buffer.
The size of the buffer - hence the frequency of log processing - is defined upon shepherd specialization.
For example, a shepherd can request a single log entry at the start and/or end of some target execution.
Otherwise, a shepherd can request all log entries throughout execution. In this case, the shepherd will process each full memory buffer until the target execution completes.

### Control Optimization
A shepherd interfaces with an optimization server that is responsible for issuing new control settings for the server nodes that the shepherd is managing.
The choice of optimization mechanism is defined upon shepherd specialization.
It can range in complexity from a simple table lookup to a complex reinforcement learning agent computation.
