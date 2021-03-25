In `RuleSequence` an order of rules execution depends on 2 things:

- the priority of rules list 
- the order these rules were added to `RuleSequence`.

```kotlin
ruleSequence
    .addLast(rule1, rule2)
    .add(rule3,  rule4)
    .addFirst(rule5,  rule6)
```
In case above rules will be execute in following order: `rule5, rule6, rule3,  rule4, rule1, rule2`
