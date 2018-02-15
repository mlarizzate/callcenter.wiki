![](https://github.com/mlarizzate/callcenter/raw/master/doc/umlDiagram.png)

> [Agent|agentStatus:AgentStatus;incomingCalls;attendedCalls|delegateCustomer();getAgentType():AgentType ] <br>
> [Agent]->[enum AgentStatus|AVAILABLE;BUSY]<br>
> [OperatorAgent]<br>
> [SupervisorAgent]<br>
> [DirectorAgent]<br>
> [Agent]^-[OnHoldIVR|active|addToHoldQueue()]<br>
> [<<Runnable>>]^-.-[Agent]<br>
> [Agent]^-[OperatorAgent]<br>
> [Agent]^-[SupervisorAgent]<br>
> [Agent]^-[DirectorAgent]<br>
> [Agent]<>1-incomingCalls 0..*>[Customer]<br>
> [Agent]<>1-attendedCalls 0..*>[Customer]<br>
> [Customer|callDuration;holdedTime|createCustomerWithRamdomCallDuration(); generateCustomers()]<br>
> [<<CustomerDispatchStrategy>>;findEmployee();findOnHoldIvr()]^-.-[DefaultCustomerDispatchStrategy]<br>
> [Dispatcher|maxSupportedCalls:Integer;maxHoldedTimes:Integer;active:Boolean;agents:ConcurrentLinkedDeque Agent;customersCalls: ConcurrentLinkedDeque Customer; rejectedCustomers: Map Customer RejectReason;callAttendStrategy:CustomerDispatchStrategy; onHoldIVRList:ConcurrentLinkedDeque OnHoldIVR|runOnHoldIvrs();connectAgent();receiveCustomer(); dispatchCall(); rejects(); getRejectedCustomers();start(); getActive()]<br>
> [Dispatcher]->[DefaultCustomerDispatchStrategy]<br>
> [<<Runnable>>]^-.-[Dispatcher]<br>
> [Dispatcher]<>1-agents 0..*>[Agent]<br>
> [Dispatcher]<>1-customerCalls 0..*>[Customer]<br>
> [Dispatcher]<>1-agents 0..*>[OnHoldIVR]<br>
> [Dispatcher]->[enum RejectReason|CENTRAL_OVERLOAD; UNAVAILABLE_AGENTS; OTHER_REASON]<br>

Diagram Performed: https://yuml.me/diagram/scruffy/class/draw