# Defining Constraints in Decision Tables
BizVR allows you to define constraints on the values that variables may take. These constraints are used at design time to check if you have written any rules that might break a constraint either by testing a value that is not allowed or by setting a value that is not allowed.
This differs from actual business rules that you might write to check the values of variables - those rules are only effective at execution time. You might use both techniques in a decision model.

* Constraints are defined in the standard decision table by using the keyword “constraints”
* Constraints are used primarily in the validation engine to check that there are no rules that set (or test) a variable using a value that would break a constraint.
* Constraints specify the allowable values for an attribute
* Constraints on different variables may be grouped in a single decision table, or you can create a separate table for each attribute
* No action is required for validation-only constraints
* Constraints may also be used to specify the behavior when a constraint is broken at execution time 
* For execution time constraints just add the the optional “warn” or “stop” actions 
* NOTE Only the first rule column is used for the constraints. If there are multiple constraints for an attribute enter them separated by commas

## Example

Here's an example:

![image](https://github.com/Gnorion/BizVR/assets/75703354/8911a0e3-42fb-473b-badd-e69cc70ce09e)

In this decision there is one decision table (DCM03) that contains the business rules and a second table named "constraints on Color,Age,Category" that contains the constraints.

![image](https://github.com/Gnorion/BizVR/assets/75703354/681f1a65-fec7-4349-ae3d-0a2634bbc335)

![image](https://github.com/Gnorion/BizVR/assets/75703354/6dabd153-12da-4841-8049-a8d5972450fa)

At design time, the validation engine will detect these issues:
```
R1 DCM03  sets a value that breaks a constraint on attribute age 
age=999 does not meet any of these constraints in[0..100] or >1000

R1 DCM03 Business Rules sets a value that breaks a constraint on attribute category 
category='YY' does not meet any of these constraints in['AA'..'XX']

R1 DCM03 Business Rules tests a condition with a value that breaks a constraint on attribute color
if color ='purple' does not meet any of these constraints ='red' or ='green' or ='blue' or ='yellow'
```
Constraints apply independently to the variable they constrain.
If you have constraints that are conditional then they need to be defined as business rules in a decision table.

Most likely the definitions of the constraints would be a  part of the ontology that is shared by all decisions in a project in the same way that entity and attribute definitions can be shared.
