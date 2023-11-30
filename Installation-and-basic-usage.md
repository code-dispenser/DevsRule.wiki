<h3>
<img src="https://raw.githubusercontent.com/code-dispenser/DevsRule/main/Assets/icon-64.png" align="center" height="48px"> Installing the NuGet package.
</h3>

Use either the NuGet package manager GUI or command line and install the appropriate version of the package **'DevsRule.Core'** available on 
[nuget.org](https://www.nuget.org/)

### Basic usage

1. Initialise (new up) the **'ConditionEngine'**
2. Create a **'Rule'** programatically or via JSON.
3. Add the rule to the **'ConditionEngine'**.
4. Get the rule data for the **'Conditions'**.
5. Evaluate the **'Rule'** 


### Initialising the condition engine
The condition engine can be used either with or without an IOC container depending on your application's requirments.

If your application requires the use of custom evaluators requiring constructor-injected arguments or necessitates the use of dynamic event handlers,
then you will need to associate the condition engine with your choosen IOC container. The condition engine uses a call back function for this
association and uses it to resolve registered types when needed.

Dependent on which areas within your application that you would like to use the condition engine it is probably a good idea to use your choosen IOC
container and register the actual condition engine as a singleton/singleinstance. However, you can run multiple instances of the condition engine, 
each maintaining its own cache of rules if that better serves your purpose.

One of the condition engine's constructors accepts a ```Func<Type,dynamic>``` to allow the condition engine to call the IOC container.

Using the IOC container from the Microsoft.Extensions.DependencyInjection package, you can could register the condition engine as a singleton and
wire the callback function up using:
```     
services.AddSingleton<ConditionEngine>(provider => new ConditionEngine(type => provider.GetRequiredService(type));

// Or if you want to use the interface

services.AddSingleton<IConditionEngine,ConditionEngine>(provider => new ConditionEngine(type => provider.GetRequiredService(type)))
```

Or using Autofac (as shown):

```
builder.Register<ConditionEngine>(c =>
{
    var context = c.Resolve<IComponentContext>();
    return new ConditionEngine(type => context.Resolve(type));
}).SingleInstance();

// Or if you want to use the interface

builder.Register(c =>
{
    var context = c.Resolve<IComponentContext>();
    return new ConditionEngine(type => context.Resolve(type));
}).As<IConditionEngine>().SingleInstance();
```

Without an IOC container and/or without using your own custom type factory:
```
var conditionEngine = new ConditionEngine();
```

### Creating a rule
There are multiple ways to create a rule, for simple rules excluding the use of events, dependent on your programming style would be something like:

```
var studentCondition = new PredicateCondition<Customer>(conditionName: "IsStudent", 
                                                        conditionExpression: c => c.CustomerType.ToString() == "Student",
                                                        failureMessage: "@{CustomerName} is not a student");
    
var studentRateSe   = new ConditionSet(conditionSetName: "StudentRate", condition: studentCondition, setValue: "0.10");
var discountRule    = new Rule(ruleName: "DiscountRule",conditionSet:studentSet,failureValue: "0.00");

// Or

var discountRule = new Rule(ruleName: "DiscountRule",
                           conditionSet: new ConditionSet(conditionSetName: "StudentRate",
                                                          condition: new PredicateCondition<Customer>(conditionName: "IsStudent", conditionExpression: c => c.CustomerType.ToString() == "Student",
                                                                                                     failureMessage: "@{CustomerName} is not a student"),
                                                          setValue: "0.10"),
                           failureValue: "0.00",);
```
Or using the **'RuleBuilder'**
```
var discountRule = RuleBuilder.WithName("DiscountRule")
                            .ForConditionSetNamed("StudentRate", "0.10")
                                .WithPredicateCondition<Customer>("IsStudent", c => c.CustomerType.ToString() == "Student", "Customer @{CustomerName} is not a student")
                            .WithFailureValue("0.00")
                            .CreateRule();
```
The minimal amount of JSON omitting properties that have defaults assigned if not included, as of the above:
```
{
  "RuleName": "DiscountRule",
  "FailureValue": "0.00",
  "ConditionSets": [
    {
      "ConditionSetName": "StudentRate",
      "SetValue": "0.10",
      "Conditions": [
        {
          "ConditionName": "IsStudent",
          "ContextTypeName": "DevsRule.Demo.BasicConsole.Common.Models.Customer",
          "ToEvaluate": "c => c.CustomerType.ToString() == \"Student\"",
          "FailureMessage": "Customer @{CustomerName} is not a student",
          "EvaluatorTypeName": "PredicateConditionEvaluator",
          "IsLambdaPredicate": true
        }
      ]
    }
  ]
}
```
**Note:** The simpliest way to create the JSON is by using the **'Rule.ToJsonString'** method which will output the JSON with all of the properties and defaults.

### Adding the rule to the condition engine

For rules in code:

```
conditionEngine.AddOrUpdateRule(discountRule);
```

For rules in JSON:

```
var jsonString = discountRule.TojsonString();
/*
    * Write to file or database etc.
*/
var jsonString = await . . .

conditionEngine.IngestRuleFromJson(jsonString)

```
**'Note:'** Internally the **'IngestRuleFromJson'** method after converting the JSON to a rule calls the **'AddOrUpdateRule'** method.

### Get the rule data for the conditions

Either use the **'RuleDataBuilder'**:

```
var ruleData = RuleDataBuilder.AddForAny(DataStore.GetCustomer(1)).Create();
```

Or manually create an arrary of **'DataContexts'** and add them to a **'RuleData'** object:
```
var customerContext = new DataContext(DataStore.GetCustomer(1));
var ruleData        = new RuleData(new DataContext[] { customerContext });
```

### Evaluate the rule

```
var ruleResult = await conditionEngine.EvaluateRule("DiscountRule", ruleData);
```
**Note:** You can also evaluate a rule by calling the rules **'Evaluate'** method. For example, you could create the rule and call the **'Evaluate'** method 
without adding the rule to the condition engine, or get a copy of the rule from the condition engine and then evaluate it. 

**Altogether using the builders and no IOC container would be:**
```
var conditionEngine = new ConditionEngine();

var discountRule = RuleBuilder.WithName("DiscountRule")
                        .ForConditionSetNamed("StudentRate", "0.10")
                            .WithPredicateCondition<Customer>("IsStudent", c => c.CustomerType.ToString() == "Student", "Customer @{CustomerName} is not a student")
                        .WithFailureValue("0.00")
                        .CreateRule();

conditionEngine.AddOrUpdateRule(discountRule);
/*
    * Once the above has been done, at some point you call EvaluateRule:
*/
var ruleResult = await conditionEngine.EvaluateRule("DiscountRule", RuleDataBuilder.AddForAny(DataStore.GetCustomer(1)).Create());
```
**Note:** You can use the condition engines **'ContainsRule'** method to check for the existence of a rule
```
var doesDiscountRuleExist = conditiionEngine.ContainsRule("DiscountRule"); 
```
**Note:** All of the examples above have omitted the optional **'tenantID'** and **'cultureID'** arguments that can be assigned to a rule, and as such, these will have
been assigned their default values. The **'TenantID'** is for multitenant-aware applications with the **'CultureID'** being used to differentiate any rules/condition
failure messages that you want in different languages.

The rules when added to, or fetched from the condition engines cache, uses a cache key that is the combination of **'ItemName'**, **'TenantID'** and **'CultureID'**. If no values are specified for the respective optional parameters, **"All_Tenants"** and ***"en-GB"** will be used. In the example above the actual **'CacheKey'** used would have been **'DiscountRule_All_Tenants_en-GB'**

### Examples of rules with multiple condition sets and/or conditions and/or events
```
var storeCardRule = RuleBuilder.WithName("StoreCardApplicationMultipleContextRule")
                            .ForConditionSetNamed("AllRequirements")
                                .WithPredicateCondition<Customer>("AgeRequirement", c => new DateTime(c.DOB.Year, c.DOB.Month, c.DOB.Day).AddYears(18) < DateTime.Now, "You must be over 18 to apply")
                                .AndPredicateCondition<Address>("CountryRequirement", a => a.Country == "United Kingdom", "You must be a resident of the United Kingdom")
                                .AndPredicateCondition<OrderHistoryView>("OrderRequirement", o => o.TotalOrders > 5, "You must have made at least five purchases")
                            .WithoutFailureValue()
                            .CreateRule();

var customerDiscountRule = RuleBuilder.WithName("BaseCustomerDiscountRateRule")
                                .ForConditionSetNamed("StudentRate", "0.10")
                                    .WithPredicateCondition<Customer>("IsStudent", c => c.CustomerType.ToString() == "Student", "Customer @{CustomerName} is not a student")
                                .OrConditionSetNamed("PensionerRate", "0.15")
                                    .WithPredicateCondition<Customer>("IsPensioner", c => c.CustomerType.ToString() == "Pensioner", "Customer @{CustomerName} is not a pensioner")
                                .OrConditionSetNamed("SubscriberRate", "0.20")
                                    .WithPredicateCondition<Customer>("IsSubscriber", c => c.CustomerType.ToString() == "Subscriber", "Customer @{CustomerName} is not a paid subscriber")
                                .WithFailureValue("0.00")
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

```
**Note:** Please also refer to the demo project included in the solution's souce code in the Git repo.
Ideas and/or scenarios to make the demo project more realistic are welcomed, as is any feedback/contributions.

