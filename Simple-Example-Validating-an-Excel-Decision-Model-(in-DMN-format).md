# Simple Example Validating and Excel Decision Model (in DMN format)
![image](https://github.com/Gnorion/BizWeb/assets/116698180/871366f1-1218-4417-9e41-e20033a9fb7d)
![image](https://github.com/Gnorion/BizWeb/assets/116698180/986a4383-d3dc-48f2-8328-844acd86dce9)
![image](https://github.com/Gnorion/BizWeb/assets/116698180/78861bc8-bf4f-4eff-9a52-83d2f3fc3b32)
![image](https://github.com/Gnorion/BizWeb/assets/116698180/8a828697-1b47-4e2f-9f4b-22e2b1c0a090)
![image](https://github.com/Gnorion/BizWeb/assets/116698180/b8755990-902b-4abe-b690-7d3049ae87e3)

# Validation Results
## Summary
## Consistency
This section primarily will identify any rules that are in conflict
For example
```
VALUE CONFLICT - between R3 and R7
Attribute Property Risk is set to 'Low' by rule R3 and 'Med' by rule R7 
when Property value  >=100000 and Type of Construction = 'Brick' and Prior Losess < 2000 and Age of Property =15

VALUE CONFLICT - between R4 and R5
Attribute Property Risk is set to 'Med' by rule R4 and 'High' by rule R5 
when Property value  >=100000 and Type of Construction = 'Brick' and Prior Losess >= 2000 and Age of Property =15

VALUE CONFLICT - between R5 and R6
Attribute Financial Stability is set to 'Poor' by rule R5 and 'Average' by rule R6 
when Years In Business[1..5] and Number of Bankruptcies = 1 and Years at Address =5




```
## Completeness
## Redundancy
## Attributes
## Input Output
## Rules
