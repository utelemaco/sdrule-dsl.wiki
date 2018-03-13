#SDRule in two minutes

The basic structure of a rule is composed by six elements: 
1. **Id**
1. **Name**
1. **Description**
1. **Target**
1. **When**
1. **Then**

The _Id_ field should be the unique identifier and the _Name_ and _Description_ fields are used for documentation purposes. 

**Target element**

The _Target_ field accepts the values: **PROJECT**, **ITERATION**, **CASE**, **TASK** and **DELIVERY INTERVAL**. It is used to define the target of the rule.

Table below shows target values and the corresponding behavior.

| Target            | Rule behavior                                                                    | Implicit variable |
|-------------------|----------------------------------------------------------------------------------|-------------------|
| Project           | Applied to the only Project in Project the model (Project is a, singleton entity) | $project          |
| Iteration         | Applied to every Iteration in the Project                                        | $iteration        |
| Case              | Applied to every Case in the Project                                             | $case             |
| Task              | Applied to every Task in the Project                                             | $task             |
| Delivery          | Applied to every Delivery                                                        | $delivery         |
| Delivery Interval | Applied to every Delivery Interval                                               | $deliveryInterval |


**When and Then elements**

_When_ and _Then_ elements are used to specify how the rule is evaluated. These elements are DSL expressions that are evaluated to Boolean values (true or false). The _When_ element is used to configure when the rule should be evaluated or considered not applicable. The _Then_ element is used to define whether the rule is considered compliant or not compliant. Table below summarises how When and Then elements are combined to control rule’s evaluation.

| When  | Then  | Result         |
|-------|-------|----------------|
| true  | true  | compliant      |
| true  | false | non-compliant  |
| false | *     | non-applicable |

