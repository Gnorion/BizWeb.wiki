# A Simple Example Importing and Validating a DMN model
Suppose you have created this DMN model using any of the available DMN 1.3 modeling tools (see Appendix for a full list of the rules in English as they might have been specified by a business user in a word document)

![image](https://github.com/user-attachments/assets/eab47943-c7fe-4499-9ef6-7f06170187e4)

Containing decision tables such as this:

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
The API call is described separately

You will see a number of sections in the report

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

If there were any missing rules you might see messages like this in the Completeness tab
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

#### WE CAN ALSO ADD MORE EXAMPLES OF VALIDATION OUTPUT ONCE ALL THE SECTIONS ARE VISIBLE IN THE TABS

## Testing
If you test the entre set of tables there are 1728 combinations of values that need to be tested.
If you test each table separately then you only need to test 79 cases (27+36+12+4)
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