<h3>
<img src="https://raw.githubusercontent.com/code-dispenser/DevsRule/main/Assets/icon-64.png" align="center" height="48px"> Summary
</h3>

This section of the wiki explains the various parts that make up the overall DevsRule library package as well as explain parts of
the source code structure to make it easier to cross-reference anything that is unclear. 

The source code is split into logical groupings of functionality, see the folder 'Areas' within the source code, this section will align with those
areas.

### Caching
#### InternalCache

This internal class is responsible for caching Rules and the names and types of the condition evaluators used to evaluate the conditions.
Interaction with the cache is through public methods on the **'ConditionEngine'**.

The internal caching is done via the use of a ```ConcurrentDictionary<CacheKey,CacheItem>```

#### CacheKey
This is a simple record type that uses the combination of its properties (strings) **'ItemName''**, **'TenantID'**, and '**CultureID'** to form a key for the cached item. 
Both **'TenantID'** and **'CultureID'** can be safely ignored as if not specified will use the defaults of **'All_Tenants'** and **'en-GB respectively'**. The **'TenantID'** 
is for multitenant scenarios where you may want to store specific rules for specific tenants. **'CultureID'** is for failure messages within conditions that you wish to use a specific language for, that differs from
the rest. The combinations of **'ItemName'**, **'TenantID'**, and **'CultureID'** should enable you to create and store rules specific to your needs.

#### CacheItem
This is a simple wrapper that currently has one property: **'Value'**, the object to hold in cache.

### Engine
#### ConditionEngine
This class is responsible for converting rules in JSON formatted strings into Rules, adding and fetching items from the **'InternalCache'**, interacting with the 
internal **'EventAggregator'** to allow clients to register to receive events, publishing events via the **'EventAggregator'**, and initiating the rule evaluation 
process. The **'ConditionEngine'** via a callback function can also interact with an ICO container for applications requiring dynamic event handling and/or
customer evaluators requiring dependency injection.

The engine's primary tasks include the conversion of JSON into Rules and the creation of condition evaluators. It also serves as an API for the eventing and 
caching aspects of the solution

#### Evaluators
Condition evaluators are used to evaluate and process the information stored within each conditions **'ToEvaluate'** property, using the input data supplied. For every 
condition, an evaluator will be sought from cache. If the evaluator is not in cache, it will be created and added to cache. An open generic evaluator will be
closed with the conditions required data type (TContext) ```typeof(TContext)```.

Custom evaluators can be created as open or closed generic types and is registered accordingly with the engine. 
Custom evaluators can be implementations of the ```ConditionEvaluatorBase<TContext>``` abstract class or the ```IConditionEvaluator<TContext>``` interface which the
aforementioned abstract class inherits. The base class is the more useful of the two as it has helper methods for replacing any tokens within the conditions failure 
messages.

Evaluators requiring dependency injection can be registered with an IOC container, however, these still need registering with the condition engine so it can
request the evaluator from the IOC container when needed. The ConditionEngine is not an IOC container and and as such cannot create evaluators requiring constructor
injected properties.

#### PredicateConditionEvaluator
This class is an implantation of the ```ConditionEvaluatorBase<TContext>``` abstract class. Its purpose is to simply provide data to a compiled predicate 
within the condition, and to return an **'EvaluationResult'** indicating success or failure to the containing **'ConditionSet**'.

#### RegexConditionEvaluator
This class is an implantation of the ```ConditionEvaluatorBase<TContext>``` abstract class. The condition to be evaluated will contain the property path, 
a regex pattern and any .net **'RegexOptions'** that the evaluator can use. The evaluator gets the data for the property specified in the condition and then 
uses the .net **'Regex.IsMatch'** to evaluate the data. It returns an **'EvaluationResult'** indicating success or failure to the containing **'ConditionSet'**.

### Events
#### EventAggregator
This internal class is responsible for managing **'EventSubscriptions'**, requesting dynamic event handlers from any registered with an IOC container and for 
publishing rule and condition events. Interaction with the **'EventAggregator'** is via public methods on the **'ConditionEngine'**.

#### EventDetails
This class holds the ```Type``` of event that should be raised/published, an enumerated value indicating when the event should be published and how it should be 
published. The publishing method refers to whether or not the code should **'WaitForAll'** ```await Task.WhenAll```or just **'FireAndForget'** 
```_ = Task.Run``` when calling the event handlers.  

#### EventSubscription
This class is returned when you subscribe to an event. Its only responsibility is to enable unsubscribing from the event by calling its **'Dispose'** 
method or automatically if it goes out of scope. When subscribing to an event, you assign a handler to be used, and this is stored as a **'WeakReference'** 
within the **'EventAggregator'** and managed accordingly.

#### RuleEventBase
This is the base class that should be implemented when creating specific **'Rule'** events. The derived class ```Type``` acts as a marker in order to assign dedicated 
event handlers for each type of rule event.

#### ConditionEventBase
This is the base class that should be implemented when creating specific **'Condition'** events. The derived class ```Type``` acts as a marker in order to assign dedicated 
event handlers for each type of condition event.

### Rules

#### Rule
The Rule class is responsible for holding one or more **'ConditionSets'**, with each set comprised of one or more **'Conditions'**. When the rule's **'Evaluate'** method is 
called from either the **'ConditionEngine'** or directly, the rule then delegates this call to each **'ConditionSet'** which in turn, calls the **'EvaluateWith'** method on each 
condition within the set, honouring short-circuiting 'And' logic i.e., if a condition evaluation fails, the next condition is not processed, with the failing **'ConditionResult'** 
returned to the rule.

A rule can have associated **'EventDetails'**, and the event, whether for **'OnSuccess', 'OnFailure', 'OnSuccessOrFailure'** is raised once the **'RuleResult'** is known but prior to
the **'RuleResult'** being returned. With **'FireAndForget'** publishing, the rule result will return before the handlers have finished, however, with **'WaitForAll'** the rule 
result will be returned after all handlers have completed.

Simple rules with only one **'ConditionSet'** and only one **'Condition'** can be created top-down using the constructors. More complex rules are created bottom-up by creating and
adding **'Conditions'** to **'ConditionSets'** and then adding the **'ConditionSets'** to the rule. Alternatively, the **'RuleBuilder'** can be used to simplify the creation of
rules.

The rule has a **'ToJsonString'** method that returns the rule as a JSON formatted string (with pretty print and escaping options) that can be used instead of manually creating 
JSON. If you are periodically checking a web API,file share or database for updated rules then you could create a simple console application for the creation and testing of rhe JSON rule
prior to deploying them to the file share or database, for example.

#### RuleBuilder
A helper class with a fluid interface to aid in the creation of **'Rules'** 

#### RuleDataBuilder
A helper class with a fluid interface used to create a **'RuleData'** object containing an array of **'DataContexts'** for **'Conditions'**, and an optional **'TenantID'** for multitenant
scenarios.
**Note:** The RuleData and DataContexts can be found in 'Common\Models\SimpleTypes.cs'

#### RuleResult
The object returned from the rule's **'Evaluate'** method. 
The rule result contains all information about the evaluation path, failure messages, exceptions, timings and overall result (true or false). If it is a successful result and the 
successful **'ConditionSet'** had a value assigned to its **'SetValue'** property, this can be extracted from the result.

The rule result contains the evaluation path/chain of all evaluated conditions' associated **'ConditionResults'** accessed via the **'EvaluationChain'** property.

If **'RuleResults'** are chained using the provided extension methods to run another **'Rule'**, on success or failure, then the itself will be part of the **'RuleResultChain'** property. 


#### ConditionSet
The condition set holds one or more **'Conditions'**. The main responsibility of the condition set is to request a condition evaluator via the passed-in delegate and to call the 
conditions **'EvaluateWith'** method, passing both the evaluator and the input data. The successful ConditionSet's **'SetValue'** property (if assigned a value) is used for the rule 
result's **'SuccessValue'**. In other words, a rule could have four condition sets, each set with a different **'SetValue'**; the **'SetValue'** of the first successful condition set is 
used for the rule's result. The rule uses short-circuit 'Or' logic between each set, so if the first set fails it would try the next and so on.

**Note:** Although the rule evaluation process will predominately be initiated via the condition engine, both the **'Rule'**, **'ConditionSet'** and **'Condition'** can run the evaluation
process independently.


#### Condition

The condition class holds all of the information, excluding the instance data for the evaluation.
A condition can have associated **'EventDetails'**, and the event, whether for **'OnSuccess', 'OnFailure', 'OnSuccessOrFailure'** is raised once the **'ConditionResult'** is known but prior
to the **'ConditionSet'** calling the next conditions **'EvaluateWith'** method, given a successful evaluation. If **'FireAndForget'** is used, there is no awaiting a completed Task,
**'WaitForAll'** on the other hand, will cause the **'ConditionSet'** to await the Task before trying the next condition.

**Note:** The **'Condition'** class is sealed with an internal constructor and as such cannot created directly. The classes **'PredicateCondition, RegexCondition' & CustomCondition** are used to 
create the conditions with the appropriate values.

#### PredicateCondition
Used to create a **'Condition'** that will have a compiled lambda predicate.

#### RegexCondition
Used to create a **'Condition'** that will have a property path and associated regular expression information instead of a compiled predicate.

#### CustomCondition
Used to create **'Condition'** that can have either a compiled lambda predicate or just a string expression and associated information to be evaluated by a custom evaluator.

**Note:** Custom evaluators can be created for all types of conditions, not just custom conditions, if you would like to override/extend the built-in predicate and regex evaluators. 

#### ConditionResult
The complete result of a condition evaluation. The result contains all information, failure messages, exceptions, timings and overall result (true or false) to pass up the evaluation chain.
If multiple evaluations were performed by the rule/condition set, the returning **'ConditionResult'** would contain the prior condition result in its **'EvaluationChain'** property and so on, 
until the end of the chain.
