# A Simple Example Importing and Validating a DMN model
Suppose you have created this DMN model using any of the available DMN 1.3 modeling tools (see Appendix for a full list of the rules in English as they might have been specified by a business user in a word document)

![image](https://github.com/user-attachments/assets/eab47943-c7fe-4499-9ef6-7f06170187e4)

Containing decision tables such as this:

![image](https://github.com/Gnorion/BizWeb/assets/116698180/b78c5c57-96a1-49f0-9b7c-43c693c3c516)


# Validating the Model
Once in BizVR you can run the validator to identify possible issues with the rules.
You can also use the standalone version of validator and send it your model as DMN or Excel but you won't get all of the functionality of BizVR.

You will see a number of tabs at the bottom as follows

![image](https://github.com/Gnorion/BizWeb/assets/116698180/371d8c77-c369-4de2-8b69-b550b8704e3d)

Under the consistency tab you may find warnings about conflicting rules. For example
![image](https://github.com/Gnorion/BizWeb/assets/116698180/2ec0c338-0824-4981-b571-f93b8776d8c3)
![image](https://github.com/Gnorion/BizWeb/assets/116698180/a0e9ff7b-64dc-4e12-8238-a184d4a16b77)

If there were any missing rules you might see messages like this in the Completeness tab
![image](https://github.com/Gnorion/BizWeb/assets/116698180/3d93f63a-8e74-4b94-bcc6-99a61f69dbd3)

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
Coverage_risk is set here to **'mediun'**

![image](https://github.com/Gnorion/BizWeb/assets/116698180/4635b996-30c1-403b-bd5e-1aba6e6ad000)

But is later tested for 'medium' in the Overall Risk table:
And consumer risk is missing the closing quote on the value **'poor**.
![image](https://github.com/Gnorion/BizWeb/assets/116698180/3820804b-9624-4afc-a2dc-42fd2e165fdc)

APPENDIX 1 LIST OF RULES IN ENGLISH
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

APPENDIX 2 LIST OF TEST CASES (BY TABLE)
FINANCIAL STABILITY
```
			"test cases": [
				{
					"testid": "T1",
					"bankruptcies": 2,
					"years_at_current_address": 5,
					"years_in_business": 5
				},
				{
					"testid": "T2",
					"bankruptcies": 2,
					"years_at_current_address": 5,
					"years_in_business": 6
				},
				{
					"testid": "T3",
					"bankruptcies": 2,
					"years_at_current_address": 6,
					"years_in_business": 5
				},
				{
					"testid": "T4",
					"bankruptcies": 2,
					"years_at_current_address": 6,
					"years_in_business": 6
				},
				{
					"testid": "T5",
					"bankruptcies": 1,
					"years_at_current_address": 5,
					"years_in_business": 5
				},
				{
					"testid": "T6",
					"bankruptcies": 1,
					"years_at_current_address": 5,
					"years_in_business": 6
				},
				{
					"testid": "T7",
					"bankruptcies": 1,
					"years_at_current_address": 6,
					"years_in_business": 5
				},
				{
					"testid": "T8",
					"bankruptcies": 1,
					"years_at_current_address": 6,
					"years_in_business": 6
				},
				{
					"testid": "T9",
					"bankruptcies": 0,
					"years_at_current_address": 5,
					"years_in_business": 5
				},
				{
					"testid": "T10",
					"bankruptcies": 0,
					"years_at_current_address": 5,
					"years_in_business": 6
				},
				{
					"testid": "T11",
					"bankruptcies": 0,
					"years_at_current_address": 6,
					"years_in_business": 5
				},
				{
					"testid": "T12",
					"bankruptcies": 0,
					"years_at_current_address": 6,
					"years_in_business": 6
				}
			]
```

APPENDIX 3 FULL SET OF TEST CASES FOR THE DECISION