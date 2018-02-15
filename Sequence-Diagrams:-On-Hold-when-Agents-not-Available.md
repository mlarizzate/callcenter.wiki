## Script
![](https://github.com/mlarizzate/callcenter/raw/master/doc/OnHoldCallWhenNotAvailableAgent.png)
> title CallCenter<br>
> Customer -> Dispatcher: Call<br>
> note right of Dispatcher: Add to CallsQueue<br>
> Dispatcher -> CustomerDispatchStrategy:Find Available Agent<br>
> note right of IVR: Always Running Thread<br>
> CustomerDispatchStrategy -> CustomerDispatchStrategy:<br>
> note right of CustomerDispatchStrategy: Resolve which Agent is Free<br>
> note right of CustomerDispatchStrategy: Agent not Available<br>
> CustomerDispatchStrategy -> CustomerDispatchStrategy:<br>
> note right of CustomerDispatchStrategy: Resolve which IVR is FREE<br>
> CustomerDispatchStrategy -> Dispatcher: Returns IVR<br>
> note right of Dispatcher: Call polled from CallsQueue<br>
> Dispatcher -> IVR: Delegate Customer to IVR<br>
> note right of IVR: IVRStatus = Busy<br>
> note right of IVR: Attends Customer Call<br>
note right of IVR: AgentStatus = Available<br>
IVR->Dispatcher: Add First on CallQueue<br>

Diagram Performed in https://www.websequencediagrams.com/