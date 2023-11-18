<h3>
<img src="https://raw.githubusercontent.com/code-dispenser/DevsRule/main/Assets/icon-64.png" align="center" height="48px"> Rule JSON
</h3>

This section of the wiki provides some general details regarding the JSON used for the rules. As stated in other areas of the wiki, the
simpliest way to create the JSON is by coding the rule and then using the **'Rule.ToJsonString'** to get a JSON-formatted string
which can then be saved to file or a database.

A **Rule** is comprised of one or more **'ConditionSets'** containing one or more **'Conditions'**, with each of these sections having its
respective properties.

### JSON properties at the Rule level
```
string   RuleName         // required
string   TenantID         // optional, can be omitted, defaults to "All_Tenants"
string   CultureID        // optional, can be omitted, defulats to "en-GB";
string   FailureValue     // optional, can be omitted, defaults to String.Empty
bool     IsEnabled        // optional, can be omitted, defaults to true;
object[] ConditionSets    // required
object	 RuleEventDetails // optional, can be omitted, defaults to null
```
### JSON properties at the ConditionSet level
```
string   ConditionSetName // required
string   SetValue         // optional, can be omitted, defaults to String.Empty
object[] Conditions       // required 
```

### JSON properties at the Condition level
```
string ConditionName         // required
string ContextTypeName       // required
string ToEvaluate            // required
string FailureMessage        // required
string EvaluatorTypeName     // required
bool   IsLambdaPredicate     // required
object AdditionalInfo        // optional, can be omitted, defaults to an empty Dictionary<string,string>,
object ConditionEventDetails // optional, can be omitted, defaults to null
```

### JSON properties for EventDetails
**Note:** Both RuleEventDetails and ConditionEventDetails are EventDetails.
```
string EventTypeName  // required;
string EventWhenType  // optional, can be omitted defaults to OnSuccessOrFailure
string PublishMethod  // optional, can be omitted defaults to FireOrForget;
```
The actual names used for the EvenWhenType and PublishMethod are the names of the enumerated types:
```
public enum EventWhenType : int
{ 
    Never               = 0,
    OnSuccessOrFailure  = 1,
    OnSuccess           = 2,
    OnFailure           = 3,
    
}
public enum PublishMethod : int
{
    FireAndForget = 0,
    WaitForAll    = 1  
}
```
**Note:** **EventWhenType.Never** disables the event from being raised. The others, as their names suggest, cause the event to be raised/published on success, failure or on either.
Events are raised once their repective result is known but prior to being returned. In the case of condition events the **'ConditionSet'** will raise the event before processing
the next condition. For rule events, the event will be raised once the overall result is known but prior to returning the result to its caller.

The **'PublishMethod'** as already mentioned in this wiki, determines whether or not the code should **'WaitForAll'** ```await Task.WhenAll```or just **'FireAndForget'** 
```_ = Task.Run``` when calling the event handlers. The default is **'FireAndForget'**, in both cases, any unhandled exceptions within the event handlers are just squashed.  

Example of the minimum amount of JSON recognised by the **'ConditionEngine'**:
```
{
    "RuleName": "RuleWithMinimalFields",
    "ConditionSets": [
        {
            "ConditionSetName": "SetOne",
            "Conditions": [
                    {
                        "ContextTypeName": "DevsRule.Demo.BasicConsole.Common.Models.Customer",
                        "ConditionName": "Customer Name condition",
                        "ToEvaluate": "c => c.CustomerName == \"Danielle Baker\"",
                        "FailureMessage": "The customer name should Danielle Baker",
                        "EvaluatorTypeName": "PredicateConditionEvaluator",
                        "IsLambdaPredicate": true
                    }
                ]
        }
    ]
}
```
Example of JSON for a rule with just one condition set containing four conditions using both the named built-in and custom 
evaluators:
**'Note:'** The JSON was output from one of the rules shown in the demo project.
```
{
  "RuleName": "DeviceHealthRule",
  "TenantID": "All_Tenants",
  "CultureID": "en-GB",
  "FailureValue": "",
  "IsEnabled": true,
  "RuleEventDetails": {
    "EventTypeName": "DevsRule.Demo.BasicConsole.Common.Events.DeviceRuleEvent",
    "EventWhenType": "OnSuccessOrFailure",
    "PublishMethod": "WaitForAll"
  },
  "ConditionSets": [
    {
      "ConditionSetName": "ProbeHealth",
      "SetValue": "",
      "Conditions": [
        {
          "ConditionName": "ProbeCondition",
          "ContextTypeName": "DevsRule.Demo.BasicConsole.Common.Models.Probe",
          "ToEvaluate": "d => ((d.ResponseTimeMs < 10) AndAlso (d.ErrorCount < 3))",
          "FailureMessage": "Probe ID: @{ProbeID} is starting to fail",
          "EvaluatorTypeName": "PredicateConditionEvaluator",
          "IsLambdaPredicate": true,
          "AdditionalInfo": {},
          "ConditionEventDetails": null
        },
        {
          "ConditionName": "ValueCondition",
          "ContextTypeName": "DevsRule.Demo.BasicConsole.Common.Models.Probe",
          "ToEvaluate": "CalibrationTest",
          "FailureMessage": "Probe outside of expected norm",
          "EvaluatorTypeName": "ProbeValueConditionEvaluator",
          "IsLambdaPredicate": false,
          "AdditionalInfo": {
            "MeanValue": "50",
            "MinValue": "20",
            "MaxValue": "80"
          },
          "ConditionEventDetails": null
        },
        {
          "ConditionName": "BatteryCondition",
          "ContextTypeName": "DevsRule.Demo.BasicConsole.Common.Models.Probe",
          "ToEvaluate": "d => (d.BatteryLevel >= 5)",
          "FailureMessage": "Low battery",
          "EvaluatorTypeName": "PredicateConditionEvaluator",
          "IsLambdaPredicate": true,
          "AdditionalInfo": {},
          "ConditionEventDetails": {
            "EventTypeName": "DevsRule.Demo.BasicConsole.Common.Events.DeviceConditionEvent",
            "EventWhenType": "OnFailure",
            "PublishMethod": "WaitForAll"
          }
        }
      ]
    }
  ]
}
```
**'Note:'** As the JSON is written by the **'Rule'**, it has used **'Expression.ToString.** which will convert the expression, so for example, the original:
```
d => d.ResponseTimeMs < 10 && d.ErrorCount < 3
//was rewritten as
d => ((d.ResponseTimeMs < 10) AndAlso (d.ErrorCount < 3))
``` 
However, if your are manually creating the JSON, the orignal is should be fine. 

### ContextTypeName, EventTypeName & EvaluatorTypeName

**ContextTypeName** is the name of the data type that the condition expects. If you use the **'Rule.ToJsonString'** method, it will output the full type 
name i.e ```typeof(MyDataType).FullName```, In the example above, my data type was a **Probe**. As the full type name inludes all of the namespaces it was output as:
**DevsRule.Demo.BasicConsole.Common.Models.Probe**. The Probe type within the demo console is unique, and if the JSON was manually created, could have been named as 'Probe'.
Including more namespaces lessens the risk of any collision that could occur with types within other referenced assemblies.

When ingesting JSON, the **'ConditionEngine'** uses a cached list of all of the Types within the application and any referenced assemblies. It then utilises this list
to try and match on the name specified. Internally the engine employs the fully qualified name in order to create instances (closed generic) of the ```Condition<TContext>```. 
The algorithm simply adds a '.' to the start of the name (if there is no dots anywhere in name), making it be in at least one namespace, before trying to match using 
**'EndsWith'**

**EventTypeName** is the name of the event type. It is treated in the same manor as described for the **'ContextTypeName'**

For **EvaluatorTypeName**, it differs in that you need to register the name that you wish to use as well as its type. When a rule is being evaluated, the **'ConditionSet'** will
request an evaluator from the **'ConditionEngine'** (or more precisely via the delegate) using the **'Condition.EvaluatorTypeName'**. If an evaluator with this name is not
in cache and/or cannot be created an exception of type **MissingConditionEvaluatorException** will be raised, causing the condition set to pass a failing **ConditionResult**
containing the exception up the chain. In this instance if this was the first **'ConditionSet'** of many in a rule, the **'Rule'** would continue with the next **'ConditionSet'**. The
final **'ResultResult'** will contain any exceptions that occured during evaluation, as do the intermediary **'ConditionResults'**.

More information about the exception handling logic can be found in the **General guidance** section of this wiki.

### Rule.ToJsonString

Depending on your environment, it may be a simple process to create a console application referencing any DLL's containing the data types. You canthen use that as 
a testbed for creating and testing rules, outputting the JSON using the **'Rule.ToJsonString'** method.

This method has two optional parameters: 
```
    public string ToJsonString(bool writeIndented = false, bool useEscaped = true)
```
This method utilises the **'JsonSerializer'** from the **'System.Text.Json'** namespace. The **'writeIndented'** parameter simply sets one of the properties on the **'JsonSerializerOptions'** 
in order for it to pretty print the JSON. The **useEscaped** parameter, with a default of true, sets the escaping option (the Encoder used to be more precise), which escapes certain characters
using UTF-8 encoding for instance ```c => c.CustomerName == "SomeName"``` would be encoded as ```c =\u003E c.CustomerName == \u0022SomeName\u0022```, false disables this behaviour. It
is recommended to leave the default for **useEscaped** where possible.
