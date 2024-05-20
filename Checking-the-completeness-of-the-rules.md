# Checking the completeness of the rules

![image](https://github.com/Gnorion/BizVR/assets/75703354/cc40dd1d-7c75-4e93-8d2e-522983851754)

This decision table does not cover the following combinations of conditions:
```
if length in[0..10] and height>=10 then result not specified 
if length in(10..20] and height<=10 then result not specified 
if length<0 and height<=10 then result not specified 
if length<0 and height>=10 then result not specified 
if length>20 and height<=10 then result not specified 
if length>20 and height>=10 then result not specified 
```
Here's one possible way this can be resolved:

![image](https://github.com/Gnorion/BizVR/assets/75703354/2a9d19df-11d9-469b-ba7b-9cc1f5339636)

Which corresponds to these rules in English:
```
if length in [0..10] then group is 'A'
if length in (10..20] and height >= 10 then group is 'B'
if length in (10..20] and height < 10 then group is 'C'
if length < 0 or  > 20 then group is 'error'
```


