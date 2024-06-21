# Simple Example Validating and Excel Decision Model (in DMN format)
![image](https://github.com/Gnorion/BizWeb/assets/116698180/871366f1-1218-4417-9e41-e20033a9fb7d)
![image](https://github.com/Gnorion/BizWeb/assets/116698180/986a4383-d3dc-48f2-8328-844acd86dce9)
![image](https://github.com/Gnorion/BizWeb/assets/116698180/78861bc8-bf4f-4eff-9a52-83d2f3fc3b32)
![image](https://github.com/Gnorion/BizWeb/assets/116698180/5a35de54-8831-4c7a-9608-66e806cd5e14)
![image](https://github.com/Gnorion/BizWeb/assets/116698180/52c64f99-873a-4078-be79-f9132a5b7e62)


# Validation Results
## Summary 
not available in standalone but it would look something like this

![image](https://github.com/Gnorion/BizWeb/assets/116698180/1c47f0d1-e8e4-401f-ae75-3ba150b07c57)

## Consistency
This section primarily will identify any rules that are in conflict.
Note when working with excel remember that rule 1 is actually row 2 in the spreadsheet (because of the headings)
For example
```
VALUE CONFLICT - between R3 and R7
Attribute Property Risk is set to 'Low' by rule R3 and 'Med' by rule R7 
when Property value  >=100000 and Type of Construction = 'Brick' and Prior Losses < 2000 and Age of Property =15

VALUE CONFLICT - between R4 and R5
Attribute Property Risk is set to 'Med' by rule R4 and 'High' by rule R5 
when Property value  >=100000 and Type of Construction = 'Brick' and Prior Losses >= 2000 and Age of Property =15

VALUE CONFLICT - between R5 and R6
Attribute Financial Stability is set to 'Poor' by rule R5 and 'Average' by rule R6 
when Years In Business[1..5] and Number of Bankruptcies = 1 and Years at Address =5
```
It will also highlight any variables tested in rules that never get set (either as a decision input or as the output of a rule)
Often this arises due to simple typos in the names and so VV will look for the closest matches. You can use the settings table to control the sensitivity.
```
Condition Coverage is tested in a rule but is never set in a rule nor declared as a decision input. How does it get its value?
Coverage could be input Coverage type with probability 76.19%
```
## Completeness
This section identifies missing rules. This is not necessarily a problem if your decision does not need to deal with those combinations of conditions but in general its better design the decision to return some meaningful response to all possible inputs. Even is its just a message saying "invalid input"
```
if Years In Business in[1..5] and Number of Bankruptcies in(0..1) and Years at Address<1 
then result not specified in ruleset Financial Stability

if Type of Construction not('brick','sticks','straw') and Prior Losses<2000 and Age of Property<5 and Property value>=100000 
then result not specified in ruleset Property Risk


```
## Redundancy
This section identifies opportunities to reduce the number of rules by showing rules that can be merged. Even if they can logically be merged, the business may have legitimate reasons for having two separate rules. In such cases you should ensure that the actions differ in some way. Maybe the two rules have different annotations even though their result is the same.
```
Property Risk: (R2): if Type of Construction = 'Brick' and Prior Losess >= 2000 and Age of Property < 5 then Property Risk is 'Low'    
R2 can be merged with R1 because these conditions 
Type_of_Construction:  ='Brick' and Prior_Losess:  <2000 and Age_of_Property:  <5 
can be combined with 
Type_of_Construction:  ='Brick' and Prior_Losess:  >=2000 and Age_of_Property:  <5

```
In this particular case, prior_losess is irrelevant to the rule

## Attributes
This section just lists all the attributes that are used as conditions for rules and which are not outputs from other rules.
Essentially these are the inputs required for the decision to operate.
Note: These may or may not match up with what you have shown on your DRD since in excel the DRD and decision tables are not connected in any way.
```
Coverage
Years In Business
Number of Bankruptcies
Years at Address
Type of Construction
Prior Losses
Age of Property
Property value
```
## Input Output
This section will show all the values that the decision is capable of handling as inputs along with any values it will not handle
For example:
```
Values of declared inputs that are handled by the decision
Industry: = 'Construction', = 'Medical', = 'Retail'
Values of the decision inputs that are not tested by the rules
Industry: = other
```
Once you add rules to cover those situations they will disappear from the error report.
## Values
This section identifies situations where you have set the value of a variable to one thing but test it later for something else.
For example you set Coverage Liability='Medium' in one rule but then test Coverage Liability ='med' in another.
It will also do the same if you test for a value but that value is never set in a rule (nor provided as an input)
```
Values that are set in rule actions but are never tested in any rule conditions
Coverage Liability='Medium'
```
## Rules
This section is just a simple list of the rules expressed as English IF THEN statements.
Rules shown in parentheses (R1) indicates the rule is redundant
Rules shown as R1+R2 indicate the merged rule.

For example
```
Property Risk: (R1): if Type of Construction = 'Brick' and Prior Losess < 2000 and Age of Property < 5 then Property Risk is 'Low' 
R1 can be merged with R2 because these conditions Type_of_Construction: ='Brick' and Prior_Losess: >=2000 and Age_of_Property: <5 can be combined with Type_of_Construction: ='Brick' and Prior_Losess: <2000 and Age_of_Property: <5
Property Risk: R2+R1: if Type of Construction = 'Brick' or = 'Brick' and Prior Losess >= 2000 or < 2000 and Age of Property < 5 or < 5 then Property Risk is 'Low'
Property Risk: R3: if Type of Construction = 'Brick' and Prior Losess < 2000 and Age of Property in [5..15] then Property Risk is 'Low'
Property Risk: R4: if Type of Construction = 'Brick' and Prior Losess >= 2000 and Age of Property in [5..15] then Property Risk is 'Med'
Property Risk: R5: if Type of Construction = 'Brick' and Prior Losess >= 2000 and Age of Property >= 15 and Property value >= 100000 then Property Risk is 'High'
Property Risk: R6: if Type of Construction = 'Brick' and Prior Losess < 2000 and Age of Property >= 15 and Property value < 100000 then Property Risk is 'Low'
Property Risk: R7: if Type of Construction = 'Brick' and Prior Losess < 2000 and Age of Property >= 15 and Property value >= 100000 then Property Risk is 'Med'


```
