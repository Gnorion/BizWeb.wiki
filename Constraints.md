# Defining Constraints in Decision Tables

* Constraints are defined in the standard decision table by using the keyword “constraints”
* Constraints are used primarily in the validation engine to check that there are no rules that set (or test) a variable using a value that would break a constraint.
* Constraints specify the allowable values for an attribute
* Constraints on different variables may be grouped in a single decision table, or you can create a separate table for each attribute
* No action is required for validation-only constraints
* Constraints may also be used to specify the behavior when a constraint is broken at execution time 
* For execution time constraints just add the the optional “warn” or “stop” actions 
* NOTE Only the first rule column is used for the constraints. If there are multiple constraints for an attribute enter them separated by commas

## Example
Table DCM03 is a standard decision table containing the business rules.
The other table defines some constraints on the values
![image](https://github.com/Gnorion/BizVR/assets/75703354/1038c9fd-fd31-403b-b5f8-e8247ad8679d)

![image](https://github.com/Gnorion/BizVR/assets/75703354/556a9331-ef73-422d-a2e0-20703fb7a2ae)

The validation engine will produce messages like this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/f2db45d1-b6e0-4206-b27d-eb336cd10150)
