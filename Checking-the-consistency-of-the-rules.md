# Checking the consistency of the rules
There are a number of ways that rules can be inconsistent (or ambiguous)

In this example both rules have the same conditions but conflicting actions:

![image](https://github.com/Gnorion/BizVR/assets/75703354/fc50c3ed-b6c0-457e-baa9-71f5153494d8)

In this example the conditions for the rules are different but they overlap for large square things

![image](https://github.com/Gnorion/BizVR/assets/75703354/5b768820-616d-44f8-9025-90a5abec2e29)

It can be harder to spot overlaps when numeric ranges are involved.

In this example the conflict occurs when length and height are both 10:

![image](https://github.com/Gnorion/BizVR/assets/75703354/25407da9-c208-46d2-81c7-9bfb45404f10)

Finding these types of conflict is usually not too difficult - when the conflicting rules are in the SAME decision table.

## Conflicts Between Rules in Different Tables
But what if they are in different tables. For example consider these two tables:

![image](https://github.com/Gnorion/BizVR/assets/75703354/15bbdd46-ddc8-4a91-9c08-1db37c3c39a8)

![image](https://github.com/Gnorion/BizVR/assets/75703354/1ba43bd1-c272-4cf4-914d-6b87ad64a45d)

The conflict occurs because  
_Attribute group is set to 'A' by rule R1 DT01 and 'C' by rule R1 DT02 when  (height  <50) or (width  <50) and length in (50..100]_

Actually there are some other conflicts - can you find them?


## Conflicting Actions
In this example the conditions do not overlap, but the actions (within each rule) are in conflict:

![image](https://github.com/Gnorion/BizVR/assets/75703354/a24571bf-f8c0-45f9-895c-ae95cc20e088)

* _R1 DT03 attribute price is set to both 10 and 5 when this rule is executed_
* _R2 DT03 attribute price is set to both 10 and 15 when this rule is executed_

## Conflicting Conditions
Its also possible to create conditions that are in conflict - meaning the rule can never execute.

![image](https://github.com/Gnorion/BizVR/assets/75703354/915c4242-026e-47e1-b5ea-8eed615316e4)

_R1 DT01: condition length  in[0..100] excludes  >100_




