# A Simple Example Importing and Validating a DMN model
Suppose you have created this DMN model. 

![image](https://github.com/Gnorion/BizWeb/assets/116698180/01c366a3-ef36-417e-ab12-0124f818dab6)
Containing decision tables such as this:

![image](https://github.com/Gnorion/BizWeb/assets/116698180/b78c5c57-96a1-49f0-9b7c-43c693c3c516)

Once created, this model can be downloaded as a .dmn file which contains an XML representation of the model.

You can then import into the BizVR environment as follows 

![image](https://github.com/Gnorion/BizWeb/assets/116698180/18aef409-a5fe-4b4b-9393-5e844c2334f8)

BizVR will analyze the actual dependencies between the tables and redraw the DRD like this

![image](https://github.com/Gnorion/BizWeb/assets/116698180/6e9e80f8-ba49-4fcd-8397-4a8093faf0c7)

If you have mistyped any of the values set in one place and tested in another the validator will alert you with messages such as:

![image](https://github.com/Gnorion/BizWeb/assets/116698180/5c936fbe-c270-4df0-b075-7edb8de4af9e)



The Redundancies tab will tell you if there are rules that can be merged (because they produce the same outcome).
THe messages will look like this


Unlike the DMN DRD, where you can draw connecting lines even if there is no real dependency, BizVR shows true dependencies.
When an output of one table is used as the input to another table then BizVR will draw a dependency arrow.
If the diagram shows unconnected tables then you may have spelled a name wrong. You can also see, more concisely, the inputs and outputs for each table.
And just like DMN you click on a table to see the detailed rules.

![image](https://github.com/Gnorion/BizWeb/assets/116698180/76c37061-90fe-462a-ad59-cdea2360de00)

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
If you have mistyped the values set in one place and tested in another, the vaidator will alert you with messages like this:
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

