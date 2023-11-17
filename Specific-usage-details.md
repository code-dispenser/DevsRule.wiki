<h3>
<img src="https://raw.githubusercontent.com/code-dispenser/DevsRule/main/Assets/icon-64.png" align="center" height="48px"> Specific Usage Details
</h3>

### DataContexts for rule conditions 
A **'Rule'** can have many **'ConditionSets**, a **'ConditionSet'** can have many **'Conditions'**, with each **'Condtions'** expecting an instance 
of a some data ```Type```. The data type and/or instance of that type could be for one or more conditions. The way to assign specific instance of a data type
to a specific condition is by setting the **'conditionName'** paramater of the **'DataContext'**.

Assuming a **'ConditionSet'** had four **'Conditions**' with the following types ConditionA&lt;Customer&gt; ConditionBA&lt;Customer&gt; 
ConditionC&lt;Supplier&gt; and ConditionD&lt;Supplier&gt;

Perhaps ConditionA wants the data for customer one, ConditionB the data for customer two, with ConditionC and ConditionB wanting the data
for supplier one.

The contexts are not order specific, using the **'RuleDataBuilder'** this could be achieved by:

```
var supplierOne = DataStore.GetSuppler(1);
var customerOne = DataStore.GetCustomer(1);
var customerTwo = DataStore.GetCustomer(2)

var ruleData = RuleDataBuilder.AddForAny(supplierOne)
                              .AndForCondition("ConditionA", customerOne)
                              .AndForCondition("ConditionB", customerTwo)
                              .Create();
//Or without

var supplierConditionContext    = new DataContext(supplierOne);
var customerConditionAContext   = new DataContext(customerOne, "ConditionA")
var customerConditionBContext   = new DataContext(customerOne, "ConditionB");

var ruleData = new RuleData(new DataContext[] {supplierConditionContext, customerConditionAContext, customerConditionBContext});

```
**'AddForCondition'** or **'AndForCondition'** both allow for the assignment of a data instance to a specific condition. When using the **'ConditionEnginge.EvaluateRule'**
method or the **'Rule.Evaluate'** method directly, a check will be made for for any unmatching **'conditionNames'**. If any are detected
a **'MissingRuleContextsException'** will be raised containing the unmatched names, captured by, but also causing the rule to return a failure.

**'AddForAny'** or **'AndForAny'** both mean that the instance of this data will be used for any **'Condition'** expecting this data type, that do not have
a matching condition name assigned.

**Note:** The **'Create'** method has an optional **'TenantID'** parameter for multitenant scenarios; if not specified the default of "All_Tenants" is used. This sets
the '**RuleData'** as being for the specified Tenant. This **'TenantID'** value, default or otherwise, is passed to all evaluators and event handlers. 

**Note:** Regarding potential data mutations. Currently, the condition set does not attempt to make any clone of the data before passing it for evaluation as the 
built-in evaluators only read data. However, a custom evaluator could potentially change the instance data that may be shared accross conditions, prior to it being 
used and evaluated by another evaluator.

Condition events, on the other hand, clone the data instance via JSON serialization. If condition events are to be used, the data passed for evaluation must, by 
default, be serializable using the default settings of the **'System.Text.Json'** serializer, if you want to access this data. Each event gets a serialized JSON-formatted 
string; the event handlers can then call **'TryGetData'** on the event to get a deserialized copy of the data (object).


### Local and dynamic event handlers

Both **'Rule'** and **'Conditions'** can have an associated event. Events for the **'Rule'** level are created by implementing the **'RuleEventBase'**, for **'Conditions'**  
you implment the **'ConditionEventBase'**. Both of these types of events can be handled by either a local event handler, a dynamic event handler or both.

The types created by the implementaion of the specific base type merely act as markers so you can create specific events for specific rules or conditions, for exampe:

```
    public class DeviceRuleEvent : RuleEventBase
    {
        public DeviceRuleEvent(string senderName, bool successEvent, string successValue, string failureValue, string tenantID, List<Exception> executionExceptions) 
            
            : base(senderName, successEvent, successValue, failureValue, tenantID, executionExceptions) { }
    }

    public class DeviceConditionEvent : ConditionEventBase
    {
        public DeviceConditionEvent(string senderName, bool successEvent, Type contextType, string jsonContextData, string tenantID, List<Exception> executionExceptions, Exception? serializationException = null) 
            
            : base(senderName, successEvent, contextType, jsonContextData, tenantID, executionExceptions, serializationException){ }
    }
```

These events are then consumed by associated event handlers. For local event handlers, these would be methods that satisfy the delegate:

```
public delegate Task HandleEvent<TEvent>(TEvent theEvent, CancellationToken cancellationToken) where TEvent : IEvent;
```

These handlers are then registered with the **'ConditionEngine'** to receive the event each time it is raised/published, for example:

```
private async Task DeviceConditionEventHandler(DeviceConditionEvent deviceConditionEvent, CancellationToken cancellationToken) {/.../}

private async Task DeviceRuleEventHandler(DeviceRuleEvent deviceRuleEvent, CancellationToken cancellationToken) {/.../}

var conditionSubscription   = _conditionEngine.SubscribeToEvent<DeviceConditionEvent>(DeviceConditionEventHandler);
var ruleSubscription        = _conditionEngine.SubscribeToEvent<DeviceRuleEvent>(DeviceRuleEventHandler);

```
When subscribing to receive an event you will be returned an **'EventSubscription'** for each event subscribed to. You can use this subscription to stop
receiving the associated event by calling its **'Dispose'** method at any time.


