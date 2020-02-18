# About ZSS

ZSS (Zantei State Script) added in IKEMEN GO is a state description format that can be used instead of CNS. The basic structure is the same as CNS, but the grammar is significantly different.

Almost all CNS descriptions can be replaced with ZSS, and local variables and functions can be used as features that are not available in CNS. ZSS could be usefull for the people who:

- Feel that the CNS format is redundant.
- Want to compress or reuse code.
- Don't like to describe complicated processes many times.
- Have programing experience.

It comes with common1.cns.zss as a sample.  
Comparing it to the original common1.cns may help you understand.

Here is a brief manual for those who understand MUGEN CNS.

# Loading ZSS

Specify the ZSS file where you specify the CNS file of the character def.  
CNS and ZSS files can be read at the same time, so you can use them freely.  
The file extension describing ZSS is fixed with .zss.

**Example: File name**
```ini
kfm.cns.zss
```
**Example: Description in def file.** (under `[Files]`)
```ini
st = kfm.cns
```
As a note, write the file name without the extension (.zss) here.

The reason why we need to do this is because if it tries to load the CNS file first, and if it fails, it reads the ZSS file.

This is because the extension of the CNS file is not fixed and is free.

The character code should be UTF-8.

# How to write ZSS

## Statedef definition

ZSS is composed of a collection of Statedefs much like CNS.

Statedef definitions are written in `[]`, and all Statedef options are also written in this section.

**Example: CNS**
```ini
[Statedef 0]
type = S
physics = S
sprpriority = 0
```

**Example: ZSS**
```ini
[Statedef 0; type: S; physics: S; sprpriority: 0;]
```

To specify a value, write `:` instead of `=`, and; Since it can be enclosed with `[]`, it can also be written as follows.
```c#
[Statedef 0;
  type: S;
  physics: S;
  sprpriority: 0;]
```

Write code under the Statedef definition.

## State controller

`State controller name {parameter name: value}`

It is written in a similar format to CNS, you can not writte triggers here.

**Example: CNS**
```ini
[State Sample]
type = PosAdd
trigger1 = 1
x = 10
```

**Example: ZSS**
```c#
PosAdd{x: 10}
```

When writing multiple parameters, use ``;`` to separate them.

**Example: CNS**
```ini
[State Sample]
type = PosAdd
trigger1 = 1
x = 10
y = -10
```

**Example: ZSS**
```c#
PosAdd{x: 10; y: -10}
```
```c#
PosAdd {
    x: 10;
    y: -10;
}
```

On state controllers without parameters not write anything in the ``{}``
```
Turn{}
```

## If statement

In the examples so far, nothing is written in the surrounding area, so that the Statedef is executed every frame.

ZSS uses an if statement instead of CNS trigger. Usage is roughly the same as "if" sentences in a typical programming language.

`"if" conditional statement {code to be executed}`

**Example: CNS**
```ini
[State Sample]
type = PosAdd
trigger1 = time = 0
x = 10
```

**Example: ZSS**
```go
if time = 0 {
    PosAdd{x: 10}
}
```

Use the same conditional statement that is used in trigger after if. If code is enclosed in ``{}`` is added after the conditional statement, the code in {} is executed only while the condition is satisfied.

When you want to put more than one condition, you can write like this.

**Example: CNS**
```ini
[State Sample]
type = PosAdd
triggerall = time = 0
trigger1 = stateType = S
trigger2 = stateType = C
trigger3 = stateType = L
x = 10
```

**Example: ZSS**
```go
if time = 0 {
    if stateType = S || stateType = C || stateType = L {
	PosAdd{x: 10}
    }
}
```

You can put an if statement inside an if statement to write more complex conditions.

Of course, else and elseif can be used if if is not satisfied

**Example: CNS**
```ini
[State Sample]
type = PosAdd
triggerall = time = 0
trigger1 = stateType = S
y = -50

[State Sample]
type = VelAdd
triggerall = time = 0
trigger1 = stateType = A
y = 0.1

[State Sample]
type = PosSet
triggerall = time = 0
trigger1 = stateType != S
trigger1 = stateType != A
y = -20
```

**Example: ZSS**
```go
if time = 0 {
    if stateType = S {
        PosAdd{y: -50}
    } else if stateType = A {
	VelAdd{y: 0.1}
    } else {
	PosSet{y: -20}
    }
}
```
## IgnoreHitPause and Persistent

Ignoreignitpause for ignoring hit pauses.

Use Persistent for specifying the interval between execution frames are enclosed in {}, as in the if statement, not in the Statedef.

**Example: CNS**
```ini
[State Sample]
type = PosAdd
trigger1 = 1
x = 10
ignorehitpause = 1
```
**Example: ZSS**
```go
IgnoreHitPause {
    PosAdd{x: 10}
}
```
**Example: CNS**
```ini
[State Sample]
type = PosAdd
trigger1 = 1
x = 10
persistent = 5
```
**Example: ZSS**
```go
Persistent(5) {
    PosAdd{x: 10}
}
```
* However, ignorehitpause can be specified arbitrarily for Explod.

Each can be specified at the same time. If you specify more than one, bring the if statement at the end.

Example: CNS
```ini
[State Sample]
type = PosAdd
trigger1 = Time = 0
x = 10
ignorehitpause = 1
persistent = 5
```
Example: ZSS
```go
IgnoreHitPause Persistent(5) if time = 0 {
    PosAdd{x: 10}
}
```

## About Var

In ZSS, simple Var operations such as Varset are obsolete.

Instead, manipulate Var with an `:=`

It looks like an assignment expression that can be written with CNS trigger.

Example: CNS
```ini
[State Sample]
type = VarSet
trigger1 = 1
Var(59) = 1
```
Example: ZSS
```go
Var(59) := 1;
```
Example: CNS
```ini
[State Sample]
type = VarAdd
trigger1 = 1
Var(59) = 1
```
Example: ZSS
```go
Var(59) := Var(59) + 1;
```
Add `;` at the end of the assignment expression.


If you want to assign a Var to another character, specify a redirect to that character.
Example: CNS
```ini
[State Sample]
type = ParentVarSet
trigger1 = 1
Var(59) = 1
```
Example: ZSS
```go
Parent, Var(59) := 1;
```

## Comments
In ZSS,comment as `#` instead of `;`

## Local variables

A variable that can only be used within a defined state and does not affect other states. Up to 256 can be set.

Used primarily for passing disposable variables in the state or for passing functions numerically.

### Local variable declaration

Write in the form of:

`let < variable name > = value;`

Put a `;` at the end.

**Example**

```js
let randomValue100 = Random%100;
```

If you want to change this value later, write it in exactly the same way.

Remember that all the descriptions for putting values into local variables are in this format.

### Referencing local variables

Use:  `$ Variable name`

To refer to the variable declared in the above example.

```go
$randomValue100
```

## Functions

A function is a group of processes.

A function that allows you to call and execute the work that you have previously written in a separate location from Statedef, called from within the state.

Instead of writing a process to be used many times, it is possible to abstract the process in the form of a function and only write the call statement.

In CNS, the more complicated the functions to be implemented, the more complicated the code becomes. However, in ZSS, this can be solved to some extent by using functions.

### Function definition

Use: ``Function FunctionName()``

Similar to Statedef definition.

**Example:** Function that plays voice during KO.

```c#
[Function PlayKOSound()]
PlaySnd{value: 11,0}
```

You can also write arguments and return values, if you need them.

`[Function FunctionName(argumentName) return valueName] `

### Calling a function