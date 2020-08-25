# Welcome to the UCWriter wiki!

# How to use

You can easily use with our [web editor](https://bit.ly/328tT97) (unfortunately it can hold just one user per time), or you can clone the repo and run in your machine (like any Xtext project) (I will release the eclipse plugin)

Now you can Write, but What? 

This project divide the use case in three parts: Header, main flow and alternative flow.

**Remember**: all the reserved words are uppercase.

The metadata between <> are your inputs to the use case.

## Header

Here you will present your use case (UC) that is tagged by a integer number (INT) 2 points (:) and follow by the name you choose, resulting this

> `UC <INT>: <Name of your usecas>`

After it you can now present (as optional) the  Precondition and Postcondition of your use case.

> `PRECONDITION: <your precondition>`

> `POSTCONDITION: <your postcondition>`

## Main Flow

Here you will describe the main flow of your use case. To start you will declare the main flow (`MAIN FLOW:`) and in sequence, each line will have a step.

For the steps we need to understand the general structure and the disposal of then. Each step is named by a number, tagged by a type, added their information and it is disposal in one indentation level.

After you declare the main flow, you add one indentation level, and another one is added for the steps inside loops (loops inside loops will increase successively)

Each step is named by an integer number in ascending order followed by a point (`.`), steps inside loops will also carry the number assigned to the _RepeatingStep_ they are inside, which we will call parent. Then you add the specialization of your step, it can be a _UserStep_, _SystemStep_, _RepeatingStep_, respectivly defined as `USER` `SYSTEM` `WHILE`

The final result of your main flow look like:

```
MAIN FLOW:
  1. USER <do something>
  2. SYSTEM <do something>
  3. WHILE <**Condiiton**>
    3.1. USER <do something>
...

```

## Alternative flow

Like the main flow you can declare the alternatives flows (`ALTERNATIVE FLOW:`) and add an indentation level, now you can create the alternative flow, it is started with a letter followed by a point and the number of the step that it extend (`CHAR.INT.`) , the you use `IF` followed by the condition of your alternative flow. Under the alternative flow, the _AlternativeSteps_ are in one more indentation level, theses steps are a number in ascend order and the sentence, they are not specialized.

The end of an alternative flow can be a return to other flow (`RETURN TO`) or an end of the use case (`UC END`).

```
ALTERNATIVE FLOW:
  <CHAR>.<STEP NUMBER>. IF <**condition**>
    1. <something happen>
    2. <other thing happen>
    3. RETURN TO <some step>

  <CHAR>.<STEP NUMBER>. IF <**condition**>
    1. <something happen>
    2. <other thing happen>
    3. UC END
```

## Other features

### Include
You can include another use case in one use case, at any step in Alternative Flow or Main Flow using this structure.

```
<STEP NUMBER>. INCLUDE <use case name>
```

### Conditions

Conditions have logical operators: AND, OR, NOT. One condition is a simple sentence with this operators inside.

### Example

![](https://github.com/JoseColombini/UCWriter/blob/Main/images/ecli.png)

