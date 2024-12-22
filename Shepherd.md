A shepherd runs on a node separate from the server node/s for which control decisions are to be issued.
A shepherd's role is to gather enough knowledge of the server node's execution behavior and use that knowldge to issue control decisions that would optimize certain effects of execution, like performance and energy efficiency.
The technique by which these optimal decisions are arrived at can be arbitrarily defined to be as simple or as complex as the developer needs.

## Log Processing
A shepherd processes a log memory buffer whenever it is full of log entries from the remote muster node.
The size of the buffer - hence the frequency of log processing - is defined upon shepherd specialization.
For example, a shepherd can request a single log entry at the start and/or end of some target execution.
Otherwise, a shepherd can request all log entries throughout execution. In this case, the shepherd will process each full memory buffer until the target execution completes.

## Control Optimization