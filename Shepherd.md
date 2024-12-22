A shepherd runs on a node separate from the server node/s for which control decisions are to be issued.
A shepherd's role is to gather enough knowledge of the server node's execution behavior and use that knowldge to issue control decisions that would optimize certain effects of execution, like performance and energy efficiency.
The technique by which these optimal decisions are arrived at can be arbitrarily defined to be as simple or as complex as the developer needs.

## Log Processing
A shepherd deploys a log processing server that interfaces with the shepherd's remote musters via grpc calls.
A shepherd processes a log memory buffer whenever the log syncing client on the remote node signals a full log memory buffer.
The size of the buffer - hence the frequency of log processing - is defined upon shepherd specialization.
For example, a shepherd can request a single log entry at the start and/or end of some target execution.
Otherwise, a shepherd can request all log entries throughout execution. In this case, the shepherd will process each full memory buffer until the target execution completes.

## Control Optimization
A shepherd interfaces with an optimization server that is responsible for issuing new control settings for the remote nodes that the shepherd is managing.
The choice of optimization mechanism is defined upon shepherd specialization.
It can range in complexity from a simple table lookup to a complex reinforcement learning agent call.

### Core Shepherd
The core shepherd functionality constitutes core shepherd initialization, logging, and control management.
The core functionality is enabled by precise coordination between the shepherd and each of its musters.
This coordination is in turn enabled by maintaining a muster's state as a mirrored state, whereby a local muster mirrors the state of a corresponding remote muster which runs on the server node targeted for optimization.
A shepherd offloads muster coordination tasks to that muster's local and remote mirrors, which synchronize the log and control state on the remote node with its representation on the shepherd node.