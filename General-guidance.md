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

The rationale behind the logic was to cater for scenarios where you may be processing something in **ConditionSet** one which is the primary 'Something', that often may fail for reasons outside of your control. For example, when contacting something over the network or internet via a custom evaluator, in this instance **'ConditionSet'** two serves as a secondary evaluation path. In these scenarios it may not be appropriate to just stop processing on an error in the first condition within the first set. This logic will undoubtedly not be favourable to everyone, but I am open to suggestions, and potentially, configuration options could be added to determine this runtime behaviour.

**Note:** Regarding events. The base event types for rules and conditions both have an **'ExcecutionExceptions'** property that gets populated with any exceptions that have occurred so the event handler can take any appropriate actions. Please also note that in the event, for example you assign the wrong event type to the **'Rule'** or **'Condition'**, this would cause an exception, however, in this instance the event would not be able to be created, and as such is just squashed. If you find events that are not being handled it is most likely due to the event not being raised/published due to erroneous configurations.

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

**Rules**, **ConditionSets** and **Conditions** can all be created individually and combined or created via builders, examples of adding eventing details to a condition or rule:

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
**Note:** With multiple condition sets when using a returned value, such as discount rate as of the example above, each condition set can have a **'SetValue'**. In a multi-set scenario it is the **'SetValue'** of the successful set that is used to set the **'SuccessValue'** of the returned **'RuleResult**. Please take this into account when creating rules as the order of the condition will likely be of importance to you.
**'ConditionSets'** and **'Conditions'** are evaluated in the order that they are added.

#### RuleBuilder

The **'RuleBuilder'** allows you to create rules with any number of **'ConditionSets'** and **'Conditions'**, comprising of any of the available **'Condition'** types, to be evaluated by both the built-in and/or custom evaluators.
Below are some examples taken from the scenarios within the source code availabe from the [Git repository](https://github.com/code-dispenser/DevsRule).

```
var storeCardRule = RuleBuilder.WithName("StoreCardApplicationMultipleContextRule")
                        .ForConditionSetNamed("AllRequirements")
                            .WithPredicateCondition<Customer>("AgeRequirement", c => new DateTime(c.DOB.Year, c.DOB.Month, c.DOB.Day).AddYears(18) < DateTime.Now, "You must be over 18 to apply")
                            .AndPredicateCondition<Address>("CountryRequirement", a => a.Country == "United Kingdom", "You must be a resident of the United Kingdom")
                            .AndPredicateCondition<OrderHistoryView>("OrderRequirement", o => o.TotalOrders > 5, "You must have made at least five purchases")
                        .WithoutFailureValue()
                        .CreateRule();


var deviceProbeRule = RuleBuilder.WithName("DeviceHealthRule", EventDetails.Create<DeviceRuleEvent>(EventWhenType.OnSuccessOrFailure, PublishMethod.WaitForAll))
                            .ForConditionSetNamed("ProbeHealth")
                                .WithPredicateCondition<Probe>("ProbeCondition", d => d.ResponseTimeMs < 10 && d.ErrorCount < 3, "Probe ID: @{ProbeID} is starting to fail")
                                .AndCustomCondition<Probe>("ValueCondition", "CalibrationTest", "Probe outside of expected norm", "ProbeValueConditionEvaluator",
                                                                new Dictionary<string, string> { ["MeanValue"]="50", ["MinValue"]="20", ["MaxValue"]="80" })
                                .AndPredicateCondition<Probe>("BatteryCondition", d => d.BatteryLevel >= 5, "Low battery",
                                                                EventDetails.Create<DeviceConditionEvent>(EventWhenType.OnFailure, PublishMethod.WaitForAll))
                                .WithoutFailureValue()
                                .CreateRule();

var discountRateRule = RuleBuilder.WithName("BaseCustomerDiscountRateRule")
                            .ForConditionSetNamed("StudentRate", "0.10")
                                .WithPredicateCondition<Customer>("IsStudent", c => c.CustomerType.ToString() == "Student", "Customer @{CustomerName} is not a student")
                            .OrConditionSetNamed("PensionerRate", "0.15")
                                .WithPredicateCondition<Customer>("IsPensioner", c => c.CustomerType.ToString() == "Pensioner", "Customer @{CustomerName} is not a pensioner")
                            .OrConditionSetNamed("SubscriberRate", "0.20")
                                .WithPredicateCondition<Customer>("IsSubscriber", c => c.CustomerType.ToString() == "Subscriber", "Customer @{CustomerName} is not a paid subscriber")
                            .WithFailureValue("0.00")
                            .CreateRule();
```
Not taken from the demo project but shows how you might include the **'RegexCondition'** in a rule, perhaps as part of a set of rules to be chained together:
```
var formattingRule = RuleBuilder.WithName("ClientDataCheckRule")
                                    .ForConditionSetNamed("FormatChecks")
                                        .WithRegexCondition<Client>("FirstNameCheck", c => c.FirstName, "^(?=.{2,50}$)[A-Z]+[''\\- ]?[A-Za-z]*[''\\- ]?[A-Za-z]+$",
                                                                    "Names should be between 2 and 50 characters in length with no spaces, only a single apostrophe or hypen is permitted.")
                                        .AndRegexCondition<Client>("SurnameCheck", c => c.Surname, "^(?=.{2,50}$)(?!.* {2})(?!.*-{2})[A-Z]+[''\\- ]?[A-Za-z]*[A-Za-z\\- ]+[A-Za-z]+$",
                                                                    "Surnames should be between 2 and 50 characters in length,no double spaces, apostrophes or hyphens are permitted.")
                                        .AndRegexCondition<Client>("NINOCheck", c => c.NINO, "^(?:[A-CEGHJ-PR-TW-Z]){1}(?:[A-CEGHJ-NPR-TW-Z]){1}(?:[0-9]){6}(?:[A-DFM]){0,1}$", "Must be a valid National Insurance Number")
                                .WithoutFailureValue()
                                .CreateRule();
```
**Note:** The **'RegexCondition'** uses a lambda expression that allows you to specify the property, used by the regex. This is stored as a property path (string) in the underlying conditions **'ToEvaluate'** property with the conditions **'IsLambdaPredicte'** property being set to false. If for example the Client object had an Address object as a property, with the Address object having a Town property that you wanted to check with a regular expression then your code would be ```c => c.Address.Town``` and the corresponding property path stored in the **'ToEvaluate'** property would be **'Address.Town'**, the source object Client in this instance, is not part of the path.

The JSON equivalent for this rule would be:
```
{
  "RuleName": "ClientDataCheckRule",
  "ConditionSets": [
    {
      "ConditionSetName": "FormatChecks",
      "SetValue": "",
      "Conditions": [
        {
          "ConditionName": "FirstNameCheck",
          "ContextTypeName": "Client",
          "ToEvaluate": "FirstName",
          "FailureMessage": "Names should be between 2 and 50 characters in length with no spaces, only a single apostrophe or hypen is permitted.",
          "EvaluatorTypeName": "RegexConditionEvaluator",
          "IsLambdaPredicate": false,
          "AdditionalInfo": {
            "Pattern": "^(?=.{2,50}$)[A-Z]+[''\\- ]?[A-Za-z]*[''\\- ]?[A-Za-z]+$"
          }
        },
        {
          "ConditionName": "SurnameCheck",
          "ContextTypeName": "Client",
          "ToEvaluate": "Surname",
          "FailureMessage": "Surnames should be between 2 and 50 characters in length,no double spaces, apostrophes or hyphens are permitted.",
          "EvaluatorTypeName": "RegexConditionEvaluator",
          "IsLambdaPredicate": false,
          "AdditionalInfo": {
            "Pattern": "^(?=.{2,50}$)(?!.* {2})(?!.*-{2})[A-Z]+[''\\- ]?[A-Za-z]*[A-Za-z\\- ]+[A-Za-z]+$"
          }
        },
        {
          "ConditionName": "NINOCheck",
          "ContextTypeName": "Client",
          "ToEvaluate": "NINO",
          "FailureMessage": "Must be a valid National Insurance Number",
          "EvaluatorTypeName": "RegexConditionEvaluator",
          "IsLambdaPredicate": false,
          "AdditionalInfo": {
            "Pattern": "^(?:[A-CEGHJ-PR-TW-Z]){1}(?:[A-CEGHJ-NPR-TW-Z]){1}(?:[0-9]){6}(?:[A-DFM]){0,1}$"
          }
        }
      ]
    }
  ]
}

```
#### RuleDataBuilder

The **'RuleDataBuilder'** is used to create an array of **'DataContext'** objects that are held within a **'RuleData'** object. This **'RuleData'** is passed into either the **'ConditionEngine.EvaluateRule'**, **'Rule.Evaluate'** and/or the **'ConditionSet.EvaluateConditions'** methods dependent on your chosen entry point.
The **'Condition.EvaluateWith'** methods accepts a single instance of the data type as specified in the conditions **'ContextType'** property.

You can either associate a specific instance of the reequired data type to the expecting condition or have the instance of the data type used for any condition expecting that data type, or a combination of both.

Please see the section [DataContexts for rule conditions](https://github.com/code-dispenser/DevsRule/wiki/Specific-usage-details#datacontexts-for-rule-conditions) on the 'Specific usage details' page for more details

The regex rule example shown earlier expects the same instance of the data type for all conditions, so in this instance it is not necessary to specify any named condition as the data is good for all. Using the DataRuleBuilder, the code would be:
```
var ruleData = RuleDataBuilder.AddForAny(clientData).Create();
// And then
var ruleResult = await conditionEngine.EvaluateRule("ClientDataCheckRule",ruleData) 
// Or
var ruleResult = await formattingRule.Evaluate(conditionEngine.GetEvaluatorByName,ruleData, conditionEngine.EventPublisher);
// Or
var conditionResult = await formatCheckConditionSet.EvaluateConditions(conditionEngine.GetEvaluatorByName,ruleData, conditionEngine.EventPublisher, cancellationToken);

```
For the **'storeCardRule'** shown earlier, which had three conditions each with a different data type. As there were no two conditions requiring the same data type, or more specifically, requiring a specific instance of the data type, the **'AddForAny'** and **AndForAny** methods are fine, but you could also use named contexts:
```
var ruleData = RuleDataBuilder.AddForAny(customerData)
                              .AndForAny(addressData)
                              .AndForAny(orderHistoryData).Create();
// Or written as

var ruleData = RuleDataBuilder.AddForCondition("AgeRequirement",customerData)
                              .AndForCondition("CountryRequirement",addressData)
                              .AndForCondition("OrderRequirement", orderHistoryData).Create();

```
**Note:** In the examples above I used **'conditionEngine.GetEvaluatorByName'** and **'conditionEngine.EventPublisher'** as arguments for the evaluate methods, both of the specified methods on the **ConditionEngine** satisfied the public delegate, used in the methods paramters.

