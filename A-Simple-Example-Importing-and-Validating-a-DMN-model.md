# A Simple Example Importing and Validating a DMN model
Suppose you have created this DMN model using any of the available DMN 1.3 modeling tools (see Appendix for a full list of the rules in English as they might have been specified by a business user in a word document).

![image](https://github.com/user-attachments/assets/eab47943-c7fe-4499-9ef6-7f06170187e4)

The model has four decision tables, three of which feed the fourth (top level) table which produces the final output:

## Pricing Tier
![image](https://github.com/user-attachments/assets/25f98da4-a471-4ebb-a11d-6ad1b7cae4bd)
## Coverage Risk
![image](https://github.com/Gnorion/BizWeb/assets/116698180/b78c5c57-96a1-49f0-9b7c-43c693c3c516)
## Property Risk
![image](https://github.com/user-attachments/assets/025c6acc-afae-4ef9-b099-756363bb82a0)
## Customer Risk
![image](https://github.com/user-attachments/assets/bb36f1d2-d9da-40eb-b63c-5378ce7e21ab)
## Is this a good model?
The diagram and the rule tables look reasonable. But are there any hidden flaws?
For example
* Are there any rules that might produce contradictory results under the same conditions?
* Have we missed any combinations of conditions?
* Do we have unnecessary rules
* Do the tables actually connect (the diagram shows they should, but do they really?)
* Do the values set by one table actually get tested in other tables?

You can, of course, review the model manually looking for these common errors but its quicker (and more reliable) to automate that process.

# Validating the Model Automatically
To validate this model you simply invoke the validation API sending the DMN XML file as input and you will get back a text report listing possible issues.
The API call is described separately.

You will see a number of sections in the report.

#### NOTE THIS NEEDS FIXING - THE FIRST "ACTUAL RULES" SHOULD BE "INFO"

![image](https://github.com/user-attachments/assets/51cb9b8d-d4c5-4f5b-aa6f-0ec05a876014)

Under the consistency tab you may find warnings about conflicting rules. For example
```
W026 WARN: Action value conflict between R3 and R5
Currently Attribute coverage risk is set to 'medium' by rule R3 and 'mediun' by rule R5. 
This occurs when peril = 'wind' and type = 'medical'. 
Review these conditions and either 
1. eliminate the overlap or 
2. ensure the actions have the same value
determine coverage risk: R3: IF peril = 'wind' and type = 'medical' THEN coverage risk='medium'
determine coverage risk: R5: IF peril = 'wind' and type = 'medical' THEN coverage risk='mediun'
```

If there were any missing rules you might see messages like this in the Completeness tab.
```
if bankruptcies=1 and years at current address=5 and years in business<5 then result not specified in ruleset determine customer risk (missing rule)
```

The redundancies tab will tell you if there are any rules that can be merged. The messages will look like this:
```
Property Risk: (R1): if property.age < 5 and property.construction = 'brick' and property.losses = 'low' then property.risk is 'low' 
R1 can be merged with R4 because these conditions 
property.age: <5 and property.construction: ='brick' and property.losses: ='high' 
can be combined with property.age: <5 and property.construction: ='brick' and property.losses: ='low'
```
If you have mistyped the values set in one place and tested in another, the validator will alert you with messages like this:
```
Identifies any values that are set in rule actions but are never tested in any rule conditions
coverage.risk='mediun'
customer.risk='poor
```
Coverage_risk is set here to **'mediun'** in the coverage risk table

![image](https://github.com/user-attachments/assets/d5d08ccb-ffb5-4b9e-a8a0-f08e5e04696a)

But is later tested for 'medium' in the Overall Risk table:

![image](https://github.com/user-attachments/assets/6803e5c2-ad08-44f3-a06b-9f1060a22e0e)

## Statement of the Decision Contract 
This lists the various inputs and values that the decision will respond to. Other values may result in no output.
```
The decision hereby agrees to provide results when the inputs are in these ranges
peril: = 'wolf attack', = 'wind'
type: = 'content', = 'medical'
years in business: >= 5, < 5
years at current address: > 5, < 5
bankruptcies: > 1, = 1, < 1
value: = 'low', = 'high'
construction: = 'brick', = 'sticks', = 'straw'
age: < 5, > 15, in [5..15]
prior losses: = 'low', = 'high'

The decision does not guarantee results when the inputs are:
years at current address: = 5
```

#### WE CAN ALSO ADD MORE EXAMPLES OF VALIDATION OUTPUT ONCE ALL THE SECTIONS ARE VISIBLE IN THE TABS

## Testing
Let's assume that you have fixed all the logical errors in the model and that it is now consistent, complete and contains no unnecessary rules.

The questions still remains: Does it produce the results we expect?

The only way to determine that is to run sample test data through the rules and see if it gives the correct answer.

But, how many test cases are needed and what are they?

At the very least you need to test each rule with all the various values that it might handle.

If you test the entire set of tables there are 1728 combinations of values that need to be tested.

If you test each table separately then you only need to test 79 cases (27+36+12+4).

Table| Test Cases
-|-
All Tables | 1728
Pricing Tier | 27
Property Risk |36
Customer Risk |12
Coverage Risk | 4


#### WE CAN ADD MORE COMPREHENSIVE TEST CASES ONCE WE CAN GENERATE AUTOMATICALLY (NEEDS THE INPUTS)

## APPENDIX 1 SAMPLE TEST CASES (BY TABLE)
### PRICING TIER
```
"test cases": [{"testid": "T1","customer risk": "average","property risk": "medium","coverage risk": "medium", "EXPECTED_ACTION:"B"}]
```
### CUSTOMER RISK
```
"test cases": [{"testid": "T1","bankruptcies": 2,"years_at_current_address": 5,"years_in_business": 5,"EXPECTED_CUSTOMER_RISK":"poor"}]
```
### PROPERTY RISK
```
"test cases": [{"testid": "T1","construction": "brick","age": 40,"prior losses": "low","value": "high", "EXPECTED_PROPERTY_RISK" : "medium"}]
```
### COVERAGE RISK
```
"test cases": [{"testid": "T1","peril": "wolf attack","type": "content", "EXPECTED_COVERAGE_RISK" : "low"}]
```
## APPENDIX 2 TEST CASES FOR THE DECISION
Typical test case. There would be 1727 more like this.
```
"test cases": [{"testid": "T2",
		"peril": "wolf attack",
		"type": "medial",
		"bankruptcies": 3,
		"years at current address": 1,
		"years in business": 5,
		"construction": "straw",
		"age": 25,
		"prior losses": "high",
		"value": "high"
                'EXPECTED_ACTION" : "Reject "}]
```
## APPENDIX 3 LIST OF RULES IN ENGLISH
```
determine pricing tier: R1: if customer risk = 'average' and property risk = 'medium' or = 'low' and coverage risk = 'medium' or = 'low' then action is 'B'
determine pricing tier: R2: if customer risk = 'average' and property risk = 'high' and coverage risk = 'medium' or = 'low' then action is 'C'
determine pricing tier: R3: if customer risk = 'average' and property risk = 'high' and coverage risk = 'high' then action is 'Refer'
determine pricing tier: R4: if customer risk = 'average' and property risk = 'medium' or = 'low' and coverage risk = 'high' then action is 'C'
determine pricing tier: R5: if customer risk = 'excellent' then action is 'A'
determine pricing tier: R6: if customer risk = 'poor' then action is 'Reject'
determine customer risk (missing rule): R1: if bankruptcies > 1 then customer risk is 'poor'
determine customer risk (missing rule): R2: if bankruptcies = 1 and years at current address > 5 then customer risk is 'average'
determine customer risk (missing rule): R3: if bankruptcies = 1 and years in business >= 5 then customer risk is 'average'
determine customer risk (missing rule): R4: if bankruptcies = 1 and years in business < 5 and years at current address < 5 then customer risk is 'poor'
determine customer risk (missing rule): R5: if bankruptcies < 1 then customer risk is 'excellent'
determine property risk: (R1): if construction = 'brick' and age < 5 and prior losses = 'low' then property risk is 'low' R1 can be merged with R4 because these conditions construction: ='brick' and age: <5 and prior_losses: ='high' can be combined with construction: ='brick' and age: <5 and prior_losses: ='low'
determine property risk: R2: if construction = 'brick' and value = 'low' and age > 15 and prior losses = 'low' then property risk is 'low'
determine property risk: R3: if construction = 'brick' and value = 'high' and age > 15 and prior losses = 'low' then property risk is 'medium'
determine property risk: R4+R1: if construction = 'brick' or = 'brick' and age < 5 or < 5 and prior losses = 'high' or = 'low' then property risk is 'low'
determine property risk: R5: if construction = 'brick' and age in [5..15] and prior losses = 'high' then property risk is 'medium'
determine property risk: R6: if construction = 'brick' and age in [5..15] and prior losses = 'low' then property risk is 'low'
determine property risk: R7: if construction = 'brick' and value = 'low' and age > 15 and prior losses = 'high' then property risk is 'medium'
determine property risk: R8: if construction = 'brick' and value = 'high' and age > 15 and prior losses = 'high' then property risk is 'high'
determine property risk: R9: if construction = 'stick' and age < 5 then property risk is 'medium'
determine property risk: R10+R11: if construction = 'sticks' or = 'sticks' and age in [5..15] or > 15 then property risk is 'high'
determine property risk: (R11): if construction = 'sticks' and age > 15 then property risk is 'high' R11 can be merged with R10 because these conditions construction: ='sticks' and age: in[5..15] can be combined with construction: ='sticks' and age: >15
determine property risk: R12: if construction = 'straw' then property risk is 'high'
determine coverage risk: R1: if peril = 'wolf attack' and type = 'content' then coverage risk is 'low'
determine coverage risk: (R2): if peril = 'wolf attack' and type = 'medical' then coverage risk is 'medium' R2 can be merged with R3 because these conditions peril: ='wind' and type: ='medical' can be combined with peril: ='wolf attack' and type: ='medical'
determine coverage risk: R3+R2: if peril = 'wind' or = 'wolf attack' and type = 'medical' or = 'medical' then coverage risk is 'medium'
determine coverage risk: R4: if peril = 'wind' and type = 'content' then coverage risk is 'high'
determine coverage risk: R5: if peril = 'wind' and type = 'medical' then coverage risk is 'mediun'
```

## APPENDIX 4 DESCRIPTION OF VALIDATION REPORT SECTIONS
### CONSISTENCY 
* J12 primarily will identify any rules that are in conflict.
That means two rules may execute under the same conditions and produce different results. 
Note when working with excel remember that rule 1 is actually row 2 in the spreadsheet (because of the headings).
It will also highlight any variables tested in rules that never get set (either as a decision input or as the output of a rule). 
Often this arises due to simple typos in the names and so VV will look for the closest matches. 
You can use the settings table to control the sensitivity.

### COMPLETENESS
* J10 identifies possible missing rules. 
This is not necessarily a problem if your decision does not need to deal with those combinations of conditions. 
However, in general its better design for the decision to return some meaningful response to all possible inputs. 
Even if its just a message saying "invalid input".
For numeric and date conditions the Validator will find the missing ranges.
For string conditions the default behavior is to add "other" to cover any string values you didn't explicitly put in your rules.
You can change this behavior by adding a table named settings. 
* J19 summarizes any gaps found in the conditions tested - your rules may still be complete even if there are gaps - since there may be rules that don't care about the gap.
You should review the gaps and decide if specific rules are needed.

### REDUNDANCY
* J9 identifies opportunities to reduce the number of rules by showing rules that can be merged. 
Rules can only be merged when their actions are identical and their conditions can be merged.
Redundant rules are shown in parenthesis (R1). 
Potential merged rules are show as (R2+R1).
Even if they can logically be merged, the business may have legitimate reasons for having two separate rules. 
In such cases you should ensure that the actions differ in some way. 
Maybe the two rules have different annotations even though their result is the same.

### ATTRIBUTES
* J13 lists names of attributes that are never used. That is never tested in a rule nor specified as a decision output
* J26 lists names of declared inputs that are never tested. This means that input is either not needed or you have forgotten a rule.
* J27 lists names of declared output attributes that are never set in rule actions. This means they may never get a value.
* J28 lists names of attributes that are tested in rules but never have values set in other rules. Attributes that get their values as inputs are not listed here.
  
Note: These may or may not match up with what you have shown on your DRD since in DMN and Excel the DRD and decision tables are not connected in any way.

### INPUT OUTPUT
* J23 lists the attribute names and values that the decision can handle.
* J24 lists the attribute names and values that the decision cannot handle.
You should write additional rules to deal with these cases (best practice).
Or you can ensure the decision is never invoked with these values.
Once you add rules to cover those situations they will disappear from the error report.

### VALUES
This section identifies situations where you have set the value of a variable to one thing but test it later for something else. 
For example you set Coverage Liability='Medium' in one rule but then test Coverage Liability ='med' in another. 
It will also do the same if you test for a value but that value is never set in a rule (nor provided as an input).
* J21 lists values or attributes that are set by rule actions that are never tested by other rules. Declared outputs are excluded.
* J22 lists values of attributes that tested in rule conditions but never set in the action of other rules. Declared inputs are excluded.

### RULES
J16 is just a simple list of the rules expressed as English IF THEN statements. 
Rules shown in parentheses (R1) indicates the rule is redundant. An explanation is provided to show why it is redundant.
Rules shown as R1+R2 indicate an opportunity to merge the rules.

### CONSTRAINTS 
* J8 If you have created a "constraints" table and any of your rules test or set values that break any constraint, you will see messages here.
You will also see a complete list of all the defined constrains by attribute.

### STATISTICS 
* J25 will display some counts of the number of various objects in your decision.
Example
```
SUMMARY 
Number of Errors:                0       problems that may prevent building the decision
Number of Warnings:              0       problems with the logic of the rules - may still execute - but results may not be correct
Number of Info:                  0       other issues discovered by the validator
DECISION 
Number of Decisions:             1	
Number of Decision Inputs:       5      formally declared inputs
Number of Decision Outputs:      2      formally declared outputs
Number of Rulesets:              4      decision tables
Number of Functions:             0      functions defined as tables
Number of Rules:                21	
Number of Conditions:           34
Number of Actions:              21
Number of Constraints:           0      constraints defined as tables - used at validation time to check values tested in rules
Number of Possible Values:       0      additional values for variables supplied in the form of a possible values table
Number of Attributes:           10	
Number of ConditionParts:       40      since a cell may contain a list of values or ranges this is the total number
PROBLEMS 
Number of Conflicts:             0
Number of Missing Rules:         0
Number of Attributes w Gaps      1
ONTOLOGY 
Number of Entities               0     number of business entities defined using entity tables  
Number of Entity Attributes      0     total number of attributes defined in entity tables
Number of Associations           0     number of associations between entities
```

### TEST CASES (not yet available)
This will list all the test cases necessary to cover every combination of value that is tested in the rules.
Only those variables that are declared as decision inputs are used (since they are what you need to pass to the decision for execution).
Test cases will be in json format like this:
```
{
"testid": "T104",
"peril": "other",
"bankruptcies": 0,
"years_at_current_address": 6,
"years_in_business": 5,
"value": 50001
},
```
### SUMMARY (not yet available)
Summarizes the state of the decision.
```
decision *AED05 TLP Complete,Consistent,No Redundancies
date 2024/06/22 8:32
executable 	yes
complete 	yes
consistent 	yes
errors 		0
warnings 	0
info 		0
missing rules 	0
actual rules 	21
test cases 	108
unused inputs 	0
unused outputs 	0
redundant rules 0
gaps 		0
```
### VOCABULARY (not yet available)
This will list the attributes used in the decision and give some information about them.
Example:
```
"name": "bankruptcies",
"type": "integer",
"values": ">1, =1, <1",
"decision input": "yes",
"is tested": "yes",
"is set": "no"
```

APPENDIX 5 HANDLING CONFLICTS IN RULES WITH CONDITIONS THAT USE EXPRESSIONS RATHER THAN LITERALS
## A simple Example
In these two rules:
```
DT1: R1: if age < 30 then eligible is 'yes'    
DT1: R2: if age > 20 then eligible is 'no' 
```
we can immediately see there is a conflict for any age in the range (20..30).  And validator will detect this.
 
However......
Take a look at these two rules:
```
DT1: R1: if age < minimum then eligible is 'yes'    
DT1: R2: if age > maximum then eligible is 'no'   
```
at first glance you would think these two rules do not overlap, right?
 
However, note that the rules are comparing two variables (whose values won't get assigned until the rules are actually executing).
What if during execution age=25, maximum=20 and minimum=30? then we'd have a conflict.
 
But Validation takes place long before the rules actually get executed so we won't have actual values to compare.
The best we can do is probably to have validator report this:
``` 
POTENTIAL RULE CONFLICT IN: DT1 and DT1
Currently Attribute eligible is set to 'yes' by rule R1 and 'no' by rule R2. 
This occurs when age in (maximum..minimum) but only when maximum < minimum. 
``` 

Its still going to be up to the user to ensure that the value of maximum is greater than the value of minimum. 
Perhaps that's another business rule they need to write.
 
This is just one example of the difficulties associated with detecting conflicts when the rule conditions contains variables and not literals.
 
## A More Complex Example

Consider these rules (where min, max and threshold are set somewhere else):
```
R1: IF age in [min..max] THEN exemption='yes'
R2: IF age < threshold THEN exemption='no'
```
Should we be concerned about these rules?

Could they cause a problem?

Again (at first glance) they seem perfectly reasonable.

But VV will determine there is a potential conflict that could result in the rules producing the wrong result.

VV observes:
```
Attribute exemption can be set to 'yes' by rule R1 and 'no' by rule R2. 
This can occur when age<threshold and age in [min..max].

There is no conflict when threshold<min or age>=max.

Check to make sure any values you set do not cause a conflict.
```


This conflict detection should work no matter how complex the expressions.

For example in these rules:
```
R1: IF total <= sum(every amt in collection satisfies age in [0..100]) THEN discount=5
R2: IF total >= sum(every amt in collection satisfies age in [0..100]) THEN discount=10
```
VV will detect:
```
Currently Attribute discount is set to 5 by rule R1 and 10 by rule R2. 
This occurs when total =sum(every amt in collection satisfies age in [0..100]). 
```

# APPENDIX 6 A MORE COMPLEX VERSION OF THE TLP MODEL
![image](https://github.com/user-attachments/assets/bf2a8c20-ece2-4dbb-b9d2-8d4a60dcb1bc)

## APPENDIX 7 ADDING AN ONTOLOGY TO THE MODEL
![image](https://github.com/user-attachments/assets/8d539ed1-788f-459d-b723-b6c6a2126cd5)
