# Why You Should Use BizVR to Analyze DMN Models
Consider this DMN model

![image](https://github.com/Gnorion/BizVR/assets/116698180/c5f01c3b-1e60-4966-b988-93ea99299874)

It looks just fine and even provides two ways to get the average that is used in the main table (Determine Classification)

![image](https://github.com/Gnorion/BizVR/assets/116698180/1daf0a5a-cde9-4325-9647-a2b1c2e1d9ef)

One way to get the average uses DMN expression boxes like this

![image](https://github.com/Gnorion/BizVR/assets/116698180/e50c1f9e-abd5-4c0e-be42-f206a2b9494e)

The other way is to use a standard decision table like this

![image](https://github.com/Gnorion/BizVR/assets/116698180/4d3e4bc2-4eaa-4a73-9dc9-05b38c57814e)

This allows you to use a rule to ensure the list is not empty - you could also add another rule to cover the case where its missing. 

![image](https://github.com/Gnorion/BizVR/assets/116698180/4438115f-09f5-4c26-9ef0-9a1febd472a1)

In fact VV will suggest this 

![image](https://github.com/Gnorion/BizVR/assets/116698180/ff2f2c10-ba6d-46a1-b0d5-b21ce9c88c63)

Both of these make use of the same expression mean(filtered_scores) and filtered_scores is supplied by the lower boxes on the diagram

The main DRD shows how variables from a lower table or expression box feed the next level up.

However, just because you draw an arrow from one box to another does not mean that's what will actually happen.

If you look closely at the table for Calculate Average Score you can see that the table is testing an input named "filtered_score" yet the expression is operating on a variable named "filtered_scores". As a result this will never execute properly.

Fortunately if you analyzes the model with the Validator it will tell you (among other things) that:

![image](https://github.com/Gnorion/BizVR/assets/116698180/89b87d48-f218-4bba-8303-de2e97fd3078)

Validator will also identify the possible misspelling that caused the problem

![image](https://github.com/Gnorion/BizVR/assets/116698180/a4c0b32d-062a-4304-8032-f6657f409de1)

When modeled (or imported into) BizVR the DRD will immediately show if something is not connected

With the misspelled variable we will see

![image](https://github.com/Gnorion/BizVR/assets/116698180/269863ed-465d-4ac6-ad4f-c6002232700a)

But once its spelled correctly you will see that everything connects. 

![image](https://github.com/Gnorion/BizVR/assets/116698180/850128ec-38dc-4632-8b5d-5e09ced992c8)

This does not happen in a DMN DRD. The arrows do not necessarily reflect what is actually happening.

