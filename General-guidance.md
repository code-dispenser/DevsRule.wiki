<h3>
<img src="https://raw.githubusercontent.com/code-dispenser/DevsRule/main/Assets/icon-64.png" align="center" height="48px"> What, when, why and how's. 
</h3>

### Exceptions

During the creation and/or ingestion of **'Rules'** the condition engine will throw exceptions when necessary to prevent or at least lessen the number of 
potentially errant rules being cached and used. Once a **Rule** has been added to internal cache, exceptions that may occur during the evaluation of a **Rule** 
are not thrown to the caller, instead, they are added to the **ConditionResult** and **RuleResult** that is the result of an evaluation.

A rule consists of condition sets, with each set having one or more conditions. The condition set uses short-circuit **'And'** logic between each condition in the set, while the rule using short-circuit **'Or'** logic between each set. Simply put, all conditions within a set need to pass evaluation in order for the result coming from the set to be true, and will fail immediately on a failing condition. 

With the **'Or'** logic in the rule, if the first set of many returns a successful result, no further processing is necessary. Conversely, if the first condition set returns a failing result, the next set within the rule is processed, and so forth.

The above logic is necessary to understanding what happens if unhandled exceptions are encountered during condition evaluations.

The pseudo code path taken:
```
await ConditionEngine.EvaluateRule 
	=> await Rule.Evaluate (for each condition set) 
		=> await ConditionSet.EvaulateConditions (for each condition) 
			=> await Condition.EvaluateWith(evaluator, data, cancellationToken) 
```

If an exception occurs during the evaluation of a condition, the exception is added to a failed **'ConditionResult'**, and due to the short-circuit **'And'** logic used by the **'ConditionSet'**, the result is returned to the **'Rule'**. If the **'Rule'** has another **'ConditionSet'** it then requests the set to evaluate its conditions. Eventually a **RuleResult** is returned. In the scenario just described assuming the second **'ConditionSet'** returned a successful **'ConditionResult'**, the overall result will be a success despite the exception occurring. The **'RuleResult'** is an overview of what has occured, and its properties include a list of all failure messages and a list of all execution exceptions. The **'RuleResult'** also contains an **'EvaluationChain'** property which is a chain of all of the **'ConditionResults'** in the order that the evaluations occurred, each containing various properties regarding the evaluation. In this instance the **'ConditionResult'** from the erroneous condition evaluation will have its **'Exception'** property set with the exception that occurred.

**Note:** Given that you can create custom condition evaluators, if an exception occurs within your custom evaluator, it is for you to decide how to proceed. Each 
condition evaluation returns an **'EvaluationResult'** to the calling **'ConditionSet'**. For example, you could handle the exception but return an **'EvaluationResult'** with its **'IsSuccess'** set to **true**, but with its **'Exception'** property containing the error. This exception would eventually bubble up to and be contained within the **'RuleResults'** list of exceptions.

The rationale behind the logic was to cater for scenarios where you may be processing something in **ConditionSet** one which is the primary 'Something', but may fail, for example, contacting something over the network or internet within a custom evaluator.**'ConditionSet'** two serves as a secondary evaluation path. In these scenarios it may not be appropriate to just stop processing on an error in the first condition within the first set. This logic will undoubtedly not be favourable to everyone, but I am open to suggestions, and potentially, configuration options could be added to determine this runtime behaviour.

**Note:** Regarding events. The base event types for rules and conditions both have an **'ExcecutionExceptions'** property that gets populated with any exceptions that have occurred so the event handler can take any appropriate actions. Please also note that in the event that, for example, you assign the wrong event type to either the **'Rule'** or **'Condition'**, this would cause an exception, however, in this instance the event would not be able to be created, and as such is just squashed. If you find events that are not being handled, it is most likely due to the event not being raised/published due to erroneous configurations.

### Enums in predicate lambda conditions

Currently enumerated types are not directly supported within a predicate lambda expression. The workaround is to use **'ToString()'** on the enumerated type and test against the enumerated types descriptive name for example:
```
public enum CustomerType : int
{
    Ordinary   = 0,
    Student    = 1,
    Pensioner  = 2,
    Subscriber = 3
}

var customerCondition = new PredicateCondition<Customer>("TypeCondition", c => c.CustomerType.ToString() == "Subscriber", "You need to be a subscriber to access this section");

```

### Use the builders and/or static methods

#### EventDetails

To configure an event for either a **'Rule'** or a **'Condition'** you need to assign **'EventDetails'** to the respective entity. The event details has a static```EventDetails.Create<TEvent>``` method for the creation of event details. The **'TEvent'** is the event that your create by either implementing the **'RuleEventBase'** or **'ConditionEventBase'**. The **'Create'** has two parameters, both enums, **'EventWhenType'** and **'PublishMethod'** which by default, if not assigned are set to **'EventWhenTypw.OnSuccessOrFailure'** and **'PublishMethod.FireAndForget'**. 

**Note:** Ensure that you set the correct event type to either the **Rule** or **Condition** when using events.

**Rules**, **ConditionSets** and **Conditions** can all be created individually and combined or created via builders. To keep the snippet short an example of adding eventing details to a condition or rule is as follows:

```
var condition = new PredicateCondition<OrderView>("DiscountCondition",o => o.PurchaseAmount > 200.00M, "A purchase amount of @{PurchaseAmount} does not qualify for a discount",
                                                  EventDetails.Create<DiscountConditionEvent>(EventWhenType.OnSuccess,PublishMethod.FireAndForget));

var rule = new Rule("DiscountRule","0.00M",EventDetails.Create<DiscountRuleCondition>(EventWhenType.OnSuccessOrFailure,PublishMethod.FireAndForget));
```
Using the **'RuleBuilder'** to create the whole rule would be:
```
 var rule = RuleBuilder.WithName("DiscountRule",EventDetails.Create<DiscountRuleEvent>(EventWhenType.OnSuccessOrFailure,PublishMethod.FireAndForget))
                       .ForConditionSetNamed("CustomerDiscount", "0.15M")
                             .WithPredicateCondition<OrderView>("DiscountCondition",o => o.PurchaseAmount > 200.00M, "A purchase amount of @{PurchaseAmount} does not qualify for a discount,
							        EventDetails.Create<DiscountConditionEvent>(EventWhenType.OnSuccess,PublishMethod.FireAndForget));
                       .WithFailureValue("0.00M")
                       .CreateRule();
```
**Note:** With multiple condition sets when using a returned value, suchas discount rate as of the example above, each condition set can have a **'SetValue'**. In a multi-set scenario it is the **'SetValue'** of the successful set that is used to set the **'SuccessValue'** the returned **'RuleResult**. Please take this into account when creating rules as the order of the condition will likely be of importance to you.
**'ConditionSets'** and **'Conditions'** are evaluated in the order that they are added.