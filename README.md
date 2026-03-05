# -Propositional-Model-Checking
# Aim: 
To implement Propositional Logic Model Checking using the truth table method to verify 
logical entailment. 
 
# Problem Statement: 
Given knowledge base (KB): 
 “If it is raining, then the ground is wet” 
 “It is raining” 
Query (α): “Is the ground wet?” 
This checks whether KB ⊨ α (KB entails α). 
 
# Algorithm: Truth Table Model Checking 
1. Extract all symbols used in the knowledge base and the query. 

2. Generate all possible truth assignments for those symbols. 

3. For each assignment: 

 If KB is true under that assignment: 

 Check whether the query α is also true. 

4. If α is true in all models where KB is true, then KB ⊨ α. 
 
# Program: 
``` c
import itertools 
def rain_implies_wet(model): 
    return not model[‘Raining’] or model[‘Wet’] 
def kb_true(model): 
    return model[‘Raining’] and rain_implies_wet(model) 
def entails(): 
    symbols = [‘Raining’, ‘Wet’] 
    all_models = list(itertools.product([True, False], repeat=len(symbols))) 
    for values in all_models: 
        model = dict(zip(symbols, values)) 
        if kb_true(model): 
            if not model[‘Wet’]: 
                return False  # KB true, but alpha false 
    return True 
if entails(): 
    print(“Knowledge Base entails: The ground is wet.”) 
else: 
    print(“Knowledge Base does not entail the query.”) 
 ```
# Output: 
```
Knowledge Base entails: The ground is wet. 
```
# Result: 
The propositional model checking algorithm using the truth table method was successfully 
implemented. 
