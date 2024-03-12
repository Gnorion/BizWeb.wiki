# Checking the rules for values set and tested

Suppose we have these two decision tables.

![image](https://github.com/Gnorion/BizVR/assets/75703354/272b9309-075c-4004-b73c-fe8c591ae7dd)

The first table determines a person's category based on age

![image](https://github.com/Gnorion/BizVR/assets/75703354/bbbd4d25-4393-4b7d-ba03-de903e45f750)
 
The second table uses that category to determine something else.

![image](https://github.com/Gnorion/BizVR/assets/75703354/b735f8ac-6cd2-455d-b6f8-a50c62da6b35)

Do you see some potential problems with these tables?

The validation engine will observe that:
```
Attribute category is set to 'unborn' by a rule but the value is never tested by any other rule
Attribute category is set to 'adolescent' by a rule but the value is never tested by any other rule
Attribute category is tested for ='teen' but no value in this range is ever set by a rule
```
There are other problems too with these rules:
```
if age in months in[12..13) then result not specified 
if age in months >17 then result not specified 
```