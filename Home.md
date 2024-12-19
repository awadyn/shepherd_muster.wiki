## MustHerd Motivation
Our lab has previously shown that there exist optimal control settings which enable energy savings on a network bound server, whereby this server is defined by a variety of underlying hardware, hosted software, and attendant network loads.
Arriving at such optimal control settings in a live deployment in which computational components are not known apriori is a subtle dynamic control problem that must 
1) account for the potential variability in hardware and software specifications that drive execution, 
2) rely on a timely and sufficient supply of online data that describes execution, and 
3) incur minimal processing and memory overhead on the system whose operation it is meant to optimize.

We believe that these types of dynamic control problems require an element of learning and adaptation.
Learning models can expose relationships between system response, control change, and exogenous factors that affect execution (such as load change). 
Learned relationships can guide a dynamic control solution to predict when control change is needed and what that change should look like for a particular target execution scenario. 

We propose MustHerd as a framework for integrating learning with an online, feedback-based control system.
MustHerd is designed to generalize energy proportionality optimizations that we have observed and to reveal novel ones.

## MustHerd Components
![mustherd-overview](https://github.com/awadyn/shepherd_muster/blob/awadyn-misc/mustherd-overview.svg)
MustHerd operation is divided hierarchically: a shepherd manages musters, a muster manages sheep, a sheep manages log and control entities. 
* Control objects encapsulate control settings whose values can be optimized as per some optimization target.
* Log objects encapsulate representations of execution behavior that are parameterized by a set of metrics.
* A sheep object represents a computational resource (e.g. core, cache, container, memory unit, etc.) whose execution behavior can be recorded by potentially different logging frameworks and manipulated by potentially different control mechanisms.
* A muster object represents a node on which computational resources reside. It coordinates execution logging and the application of control on the different sheep of the node.
* A shepherd object represents the knowledge base of the system and encapsulates the coordination and management threads required for core system functionality - i.e. execution logging and control application - as well as threads that enable different specializations of log data processing and control optimization.

## MustHerd Operation
MustHerd exhibits two layers of operation: core and specialized operation.
Core operation consists of the dynamics of log and control synchronization.
Specialized operation consists of the specifics of control setting optimization and execution log processing.

