<h3>
<img src="https://raw.githubusercontent.com/code-dispenser/DevsRule/main/Assets/icon-64.png" align="center" height="48px"> Summary
</h3>

This section of the wiki goes into greater detail regarding using the library components with specifics surrounding the creation of 
custom evaluators, local and dynamic event handlers.

### DataContexts for rule conditions 
A **'Rule'** can have many **'ConditionSets**, a **'ConditionSet'** can have many **'Conditions'**, with each **'Condition'** specifying a
a data context/type during creation. The data type and/or instance of that type could be for one or more conditions. The way to assign a specific
instance of a data type to a specific condition is by setting the **'conditionName'** parameter of the **'DataContext'**.

Assuming a **'ConditionSet'** had four **'Conditions**' with the following types ConditionA&lt;Customer&gt; ConditionB&lt;Customer&gt; 
ConditionC&lt;Supplier&gt; and ConditionD&lt;Supplier&gt;

Assuming ConditionA wants the data for customer one, ConditionB the data for customer two, with ConditionC and ConditionD wanting the data
for supplier one.

**Note:** The contexts are not order specific.

using the **'RuleDataBuilder'** this could be achieved by:

```
    var supplierOne = DataStore.GetSuppler(1);
    var customerOne = DataStore.GetCustomer(1);
    var customerTwo = DataStore.GetCustomer(2)

    var ruleData = RuleDataBuilder.AddForAny(supplierOne)
                                  .AndForCondition("ConditionA", customerOne)
                                  .AndForCondition("ConditionB", customerTwo)
                                  .Create();
    
    //Or without using the RuleDataBuilder

    var supplierConditionContext    = new DataContext(supplierOne);
    var customerConditionAContext   = new DataContext(customerOne, "ConditionA")
    var customerConditionBContext   = new DataContext(customerOne, "ConditionB");

    var ruleData = new RuleData(new DataContext[] {supplierConditionContext, customerConditionAContext, customerConditionBContext});

```
Both **'AddForCondition'** and **'AndForCondition'** allow for the assignment of an instance of a data type to a specific condition. When using
the **'ConditionEngine.EvaluateRule'** method or the **'Rule.Evaluate'** method directly, a check will be made for for any unmatching 
**'conditionNames'**. If any are detected a **'MissingRuleContextsException'** will be raised containing the unmatched names, captured by, but
also causing the rule to return a failure.

**'AddForAny'** and **'AndForAny'** are both used to specify that the instance of the data data type will be used for any **'Condition'** expecting 
this data type, that do not have a matching condition name assigned.

**Note:** The **'Create'** method has an optional **'TenantID'** parameter for multitenant scenarios; if not specified the default of **'"All_Tenants"'*** is
used. This parameter sets the '**RuleData'** as being that belonging to the associated Tenant. The **'TenantID'** value, default or otherwise, is passed
to all evaluators and event handlers. 

**Note:** Regarding potential data mutations. Currently, the **'ConditionSet'** does not attempt to make any clone of the data before passing it for evaluation as the 
built-in evaluators only read data. However, a custom evaluator could potentially change the instance data that may be shared across conditions, prior to it being 
used and evaluated by another evaluator. You should bare this in mind when creating custom evaluators that have full access to the data context.

Condition events, on the other hand, receive a deep clone of the instance data via JSON serialization. 

**Note:** If condition events are to be used, the data passed for evaluation must, by default, be serializable using the default settings of the **'System.Text.Json'** 
serializer, if you want to access this data. Each event gets a serialized JSON-formatted string; the event handlers can then call the **'TryGetData'** method 
on the event to get a deserialized copy of the data (object).


### Local and dynamic event handlers

#### Events

Both **'Rule'** and **'Conditions'** can have an associated event. Events at the **'Rule'** level are created by implementing the **'RuleEventBase'**,and for **'Conditions'** you implement the **'ConditionEventBase'**. Both of these types of events can be handled by either a local event handler, a dynamic event handler or both.

**Note:** If you specify the wrong type of event i.e you create an event using RuleEventBase but specify in the rule that it is for a **'Condition'** or vice versa, the
event will not be able to be created due to the differing constructors. No exceptions are raised, and processing just continues without raising the event.

The types created by the implementation of the specific base type merely act as markers so you can create specific events for specific rules or conditions, for example:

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
#### Creating and registering local event handlers to receive the event

Events are consumed by local or dynamic handlers. Event handlers must satisfy the named delegate:

```
    public delegate Task HandleEvent<TEvent>(TEvent theEvent, CancellationToken cancellationToken) where TEvent : IEvent;
```

Local handlers are registered with the **'ConditionEngine'** to receive the event each time it is raised/published by the respective rule or condition, for example:

```
    private async Task DeviceConditionEventHandler(DeviceConditionEvent deviceConditionEvent, CancellationToken cancellationToken) {/.../}

    private async Task DeviceRuleEventHandler(DeviceRuleEvent deviceRuleEvent, CancellationToken cancellationToken) {/.../}

    var conditionSubscription   = _conditionEngine.SubscribeToEvent<DeviceConditionEvent>(DeviceConditionEventHandler);
    var ruleSubscription        = _conditionEngine.SubscribeToEvent<DeviceRuleEvent>(DeviceRuleEventHandler);

```
When subscribing to receive an event you will be returned an **'EventSubscription'** for each event subscribed to. You can use this subscription to stop
receiving the associated event by calling its **'Dispose'** method at any time.

**Note:** Keep a reference to the **'EventSubscription'** as the event system uses a **'WeakReference'** to avoid potential memory leaks. Once the **'EventSubscription'** goes out of scope or you call dispose the registered handler will be removed.

#### Creating and registering dynamic event handlers to receive the event

Dynamic event handlers differ from the local handlers in that they are not part of any form or view-model, they are standalone classes that get instantiated
each time their associated event is raised/published. Dynamic event handlers are registered with an IOC container, that the **'ConditionEngine'** will contact
when an instance of a handler is required to process an event. Dynamic event handlers, given registration with an IOC container, can have any dependencies injected.

To create a dynamic event handler, you must implement the ```IEventHandler<TEvent>``` interface. The required interface method **'Handle'** satisfies the aforementioned 
delegate.

For example, to process the same events as the aforementioned local handlers:
```
    public class DeviceRuleEventHandler : IEventHandler<DeviceRuleEvent>
    {
        public async Task Handle(DeviceRuleEvent theEvent, CancellationToken cancellationToken) {/../}
    }

    public class DeviceBatteryEventHandler : IEventHandler<DeviceConditionEvent>
    {
        public async Task Handle(DeviceConditionEvent theEvent, CancellationToken cancellationToken) {/../ }

    }

    /*
        * Register with an IOC, for example the Microsoft.Extensions.DependencyInjection or Autofac
    */

    services.AddTransient<IEventHandler<DeviceRuleEvent>, DeviceRuleEventHandler>()
    services.AddTransient<IEventHandler<DeviceConditionEvent>, DeviceBatteryEventHandler>()

    //Or

    builder.RegisterType<DeviceRuleEventHandler>().As<IEventHandler<DeviceRuleEvent>>().InstancePerDependency();
    builder.RegisterType<DeviceBatteryEventHandler>().As<IEventHandler<DeviceConditionEvent>>().InstancePerDependency();
```
**Note:** Please see the demo project within the source code for these handlers in action.

### Conditions

Primarily, there are three types of conditions **'PredicateConditions'**, **'RegexConditions'** and **'CustomConditions'**; every condition has an associated
condition evaluator. Conditions also have an **'AdditionalInfo'** property which is a ```Dictionary>string,string>``` that can be used to pass additional
information to the evaluators, primarily for custom evaluators. The built-in **'RegexCondition'** and associated **'RegexConditionEvaluator'** make use of
this dictionary.

#### PredicateCondition

The **'PredicateCondition'** is designed for holding a **lambda predicate** that is used in the evaluation of the instance data, executed by the evaluator. The
condition engine has a PredicateConditionEvaluator for this purpose; however, you are free to create your own evaluators for any type of condition. When creating an instance
of a condition, you must provide the name of the evaluator that will be used. By default when creating an instance of the **'PredicateCondition'** the name of the evaluator, 
in this instance **'PredicateConditionEvaluator'** is automatically added to the underlying conditions **'EvaluatorTypeName'** property.

The **'PredicateCondition'** has an **'AdditionalInfo'** property of type ```Dictionary<string,string>``` that can be used for storing key-value pairs, which can then be 
accessed by a customer evaluator. This property is not used by the built-in evaluator.

#### RegexCondition

The **'RegexCondition'** allows for the evaluation of a regular expression against the instance data. Instead of a lambda predicate being stored within the conditions 
**'ToEvaluate'** property, a property path is stored. The built-in **'RegexConditionEvaluator'** is used to evaluate this condition. When creating an instance of the
**'RegexCondition'**, you can provide it with the .net **'RegexOption'** enumeration flags, as the **'RegexConditionEvaluator'** uses the .NET Regex engine, specifically
the **'Regex.IsMatch'** method to provide a true or false evaluation result for the containing condition set. The **'RegexOption'** flags are stored within the underlying
conditions **'AdditionalInfo'** dictionary/property.

When not using the **'RuleBuilder'**, you also have access to, two static **'Create'** methods on the **'RegexCondition'** that can simplify the creation of this type of 
condition. The **'Create'** method also allows using **'params'** argument to add further additional key-value pairs (string tuples) to
the underlying dictionary for use with a custom regex evaluator.

**Note:** Both of the **'Create'** methods will add the regex **'Pattern'** to the dictionary for the evaluator. If you use the public constructor, then you are responsible
for the creation of the **'AdditionalInfo'** dictionary. The constructor checks for the existence of a key within the dictionary named **'Pattern'** with its associated 
value holding the regex pattern. If this is not present a **'MissingRegexPatternException'** with be thrown. 

#### CustomCondition

The **'CustomCondition'** allows you to either create a condition with or without a lambda predicate, with an **'AdditionalInfo'** dictionary/property for custom evaluators.
The **'ToEvaluate'** string that usually holds the string version of the lambda predicate can used be used for any scheme, that your custom evaluator expects.


### Evaluators

As previously mentioned, as well as the built-in **'PredicateConditionEvaluator'** and **'RegexConditionEvaluator'** you are free to create your own evaluators for conditions.

Custom evaluators can either implement the ```IConditionEvaluator<TContext>``` interface or the abstract class ```ConditionEvaluatorBase<TContext>``` which inherits the 
interface.

The **'ConditionEvaluatorBase'** is the best choice as it contains a method to help with the replacement of tokens in any condition failure message. A failure message can 
have replacement tokens nominated by the syntax ```@{PropertyName}``` which get replaced by the value of the the respective property. For example, if the failure message 
was: ```"@{Name}, you do not qualify"``` and the Name property value was ```"John"``` then after replacing the token, the failure message would read: ```"John, you do not qualify".```

```
    var failureMeassage = result ? string.Empty : base.BuildFailureMessage(condition.FailureMessage, data!, MessageRegex);
```
**Note:** The **'MessageRegex'** shown in the method parameter above, is a static compiled regex pattern property of the **ConditionEvaluatorBase**, used to match the token.
This can be replaced with your own pattern if you want to change the token scheme used.

**Note:** The main requirement for an evaluator is that it return an **'EvaluationResult'** to its containing **'ConditionSet'**.
```
    public record EvaluationResult(bool IsSuccess, string FailureMeassage = "", Exception? Exception = null);
```
**Note:** If the the evaluation is unsuccessful and the **'FailureMessage'** is not set the **'ConditionSet'** when creating a **'ConditionResult'** will assign
the failure message from the **'Condition.FailureMessage'**

Evaluators can be generic or a closed generic i.e

```
    public class MyGenericTypeConditionEvaluator<TContext> : ConditionEvaluatorBase<TContext>
    {
        public override async Task<EvaluationResult> Evaluate(Condition<TContext> condition, TContext data, CancellationToken cancellationToken, string tenantID) {/../}
    }

    //Or closed over a specific data type

    public class MyCustomerConditionEvaluator : ConditionEvaluatorBase<Customer>
    {
        public override async Task<EvaluationResult> Evaluate(Condition<Customer> condition, Customer data, CancellationToken cancellationToken, string tenantID) {/../}
    }

```

Once you have created your evaluator you then need to register it with the **'ConditionEngine'**. The name you register is the name that is to be assigned to the 
**'EvaluatorTypeName'** property of the conditions that your custom evaluator will process.

#### Evaluators not requiring dependency injection

```
    //For open generics

    conditionEngine.RegisterCustomEvaluator("MyGenericTypeConditionEvaluator", typeof(MyGenericTypeConditionEvaluator<>));

    //Or for closed types

    conditionEngine.RegisterCustomEvaluator("MyCustomerConditionEvaluator", typeof(MyCustomerConditionEvaluator));//for closed types

```

Once registered every time a **'ConditionSet'** needs to call the **'Condition.EvaluateWith'** method on any condition in its collection, it will request the evaluator 
type from the condition engine. The engine will check its cache for one that is already instantiated, otherwise is will create, cache and then return the requested 
evaluator.

#### Evaluators requiring dependency injection

Evaluators requiring dependency injection are created and registered with both the **'ConditionEngine'** and your chosen IOC container.

For example:
```
    public class MyCustomGenericPredicateConditionEvaluator<TContext> : ConditionEvaluatorBase<TContext>
    {
        private readonly ISomeType _injectedType;

        public MyCustomGenericPredicateConditionEvaluator(ISomeType injectedType)
            
            => _injectedType = injectedType;
        
        public override async Task<EvaluationResult> Evaluate(Condition<TContext> condition, TContext data, CancellationToken cancellationToken, string tenantID) {/../}
    }
    /*
        * Register with an IOC, for example the Microsoft.Extensions.DependencyInjection or Autofac
    */
    services.AddTransient<MyCustomGenericPredicateConditionEvaluator<Customer>>()
    services.AddTransient<MyCustomGenericPredicateConditionEvaluator<Address>>()
    
    //Or

    builder.RegisterType<MyCustomGenericPredicateConditionEvaluator<Customer>>().InstancePerDependency();
    builder.RegisterType<MyCustomGenericPredicateConditionEvaluator<Address>>().InstancePerDependency();

    //Register with the condition engine

    conditionEngine.RegisterCustomEvaluator("MyGenericTypeConditionEvaluator", typeof(MyGenericTypeConditionEvaluator<>));

```
**'Note:'** the condition engine will request the closed type from the IOC container by creating a closed type from the ```typeof(TContext)``` for each **'Condition'**
during the evaluation process.