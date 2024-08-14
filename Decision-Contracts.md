NEW CONCEPT - THE DECISION CONTRACT
Here's an idea we might make use of.
When someone invokes a decision they need to provide some inputs. DMN refers to that as the CONTEXT.
 
But how would a user know what is a valid or invalid context? Do they need to look through the model to figure that out? Or is there some easy way to find out? Currently it appears there is not.
 
One way is for the decision to publish its "contract" with the world.
 
Basically saying "If you give me these inputs with values in these ranges then I guarantee to provide a valid and correct response"
Something like this (for TLP)
 


The "decision contract" would need to work both ways.
  the caller need to be able to verify that it is calling the correct decision
  the decision needs to be able to verify that the caller is authorized to invoke the decision
 