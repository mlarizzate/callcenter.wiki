# Call Performing Diagram
![](https://github.com/mlarizzate/callcenter/raw/master/doc/CallProcessDiagram.png)
## Script
> title CallCenter<br>
> Customer -> Dispatcher: Call<br>
> note right of Dispatcher: Add to CallsQueue<br>
> Dispatcher -> CustomerDispatchStrategy:Find Available Agent<br>
> CustomerDispatchStrategy -> CustomerDispatchStrategy:<br>
> note right of CustomerDispatchStrategy: Resolve which Agent is Free<br>
> CustomerDispatchStrategy -> Dispatcher: Returns Agent<br>
> note right of Dispatcher: Call polled from CallsQueue<br>
> Dispatcher -> Agent: Delegate Customer to Agent<br>
> note right of Agent: AgentStatus = Busy<br>
> Dispatcher -> Dispatcher:<br>
> note right of Dispatcher: Runs Agent Thread<br>
> note right of Agent: Attends Customer Call<br>
> note right of Agent: AgentStatus = Available<br>

Diagram Performed in https://www.websequencediagrams.com/
