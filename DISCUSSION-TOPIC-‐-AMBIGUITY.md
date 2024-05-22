# DISCUSSION TOPIC - AMBIGUITY
Consider this table

![image](https://github.com/Gnorion/BizWeb/assets/116698180/eb6e18d7-f2a5-4457-9339-a043da63310f)

Even though there is overlap between rules 1 and 2 - any value in the range (0..100) - this is not a conflict because the action(s) are the same in all cases.
However if you get a result of 'A' there is no way to know which rule(s) fired. 
@Dave - how would you test this?
And it may be important for the business to know the reason for a particular result.
One option is to add an action to record which rule fired:

![image](https://github.com/Gnorion/BizWeb/assets/116698180/bd765a37-691e-4c0f-828f-6f6e6851fe89)

But now VV will flag these rules as conflicting in the interval (0..100).
And when both rules fire the attribute rule gets overwritten by the last rule to fire (the order is arbitrary). So you lose visibility of which rules fired.
How do you resolve this?
There are several ways (each has its pros and cons)
Method 1 separate the actions

![image](https://github.com/Gnorion/BizWeb/assets/116698180/932cdbb8-69df-4923-aa93-599022ea59eb)

Now you can tell if it was just R1, just R2 or both R1 and R2. VV does not consider this a conflict.
But this makes the table big if there are a lot of rules
Method 2 - keep a list of rules fired

![image](https://github.com/Gnorion/BizWeb/assets/116698180/d5493aaf-0c9f-4b97-afe1-b445550ba1df)

This will handle any number of rules using a single list called trace.
But (currently) VV will flag this as a potential conflict - because the values of the action are different.


QUESTION: Should we have VV ignore this situation as a conflict? I can add logic to VV to handle this if necessary.


Method 3 - Add a new rule for the overlapping situation 
this may be a better business approach - it avoids any conflict and clearly identifies the three business cases. And doesn't require lists of strings.
What are your thoughts?

![image](https://github.com/Gnorion/BizWeb/assets/116698180/b79c0282-814d-42f0-ad28-8287f58100cb)


Essentially what we are doing here is taking VV beyond just finding problems to the point where it can suggests best practices.