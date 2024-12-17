Our lab has previously shown that there exist optimal control settings which enable energy savings on a network bound server, whereby this server is defined by a variety of underlying hardware, hosted software, and attendant network loads.
Arriving at such optimal control settings in a live deployment in which computational components are not known apriori is a subtle dynamic control problem that 
1) must account for the potential variability in hardware and software specifications that drive execution, 
2) must rely on a timely and sufficient supply of online data that describes execution, and 
3) must incur minimal processing and memory overhead on the system whose operation it is meant to optimize.

Learning models can recognize the relationships between system response, control change, and external variability that affects system execution, such as load change. 
As such, we believe that these types of dynamic control problems require an element of learning and adaptation.
Learned relationships can guide a dynamic control solution to predict when control change is needed and what that change should look like for a particular target execution scenario. 
We propose MustHerd as a framework for integrating learning and decision models into an online, feedback-based control system.
MustHerd is designed to generalize energy proportionality optimizations that we have observed and to reveal novel ones.
