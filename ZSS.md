# About ZSS

ZSS (Zantei State Script) added in IKEMEN GO is a state description format that can be used instead of CNS. The basic structure is the same as CNS, but the grammar is significantly different.

Almost all CNS descriptions can be replaced with ZSS, and local variables and functions can be used as features that are not available in CNS. ZSS could be useful for the people who:

- Feel that the CNS format is redundant.
- Want to compress or reuse code.
- Don't like to describe complicated processes many times.
- Have programing experience.

common1.cns.zss can be used as a sample. Comparing it to the original common1.cns may help you understand how to use it properly.

If you're using Notepad++ consider installing [ZSS syntax highlighter](https://github.com/ikemen-engine/zss_npp).

Here is a brief manual for those who understand MUGEN CNS.

# Loading ZSS

Specify the ZSS file where you type the CNS filename in the character def file.  
Characters can mix CNS and ZSS code, as long as they are in separate files.

The file extension describing ZSS is fixed with .zss.

**Example:**
```ini
st1 = kfm.zss
```

It's also possible to load zss file if referenced file is missing but the same file name with additional .zss extension is present.

**Example: File name**
```ini
common1.cns.zss
```

**Example: Description in def file. (under [Files])**
```ini
stcommon = common1.cns
```

# How to write ZSS

## Statedef definition

ZSS is composed of a collection of Statedefs much like CNS.  
Statedef definition and all its options (parameters) are written within `[]` brackets.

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

To specify a value, write `:` instead of `=`.  
When writing multiple parameters, use `;` to separate them.  
Statedef parameters definition always ends with `;`

Above example can be also written as follows (whitespace doesn't matter)
```c#
[Statedef 0;
  type: S;
  physics: S;
  sprpriority: 0;]
```

Write state code under the Statedef definition.

## State controller

`State controller name {parameter name: value}`  
State controllers in ZSS are written in a similar format to CNS, but triggers are not part of sctrl definition.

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

When writing multiple parameters, use `;` to separate them.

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
PosAdd{
    x: 10;
    y: -10;
}
```

On state controllers without parameters leave the `{}` empty
```
Turn{}
```

## If statement

In the examples so far, nothing is written in the surrounding area, so that the Statedef is executed every frame.

ZSS uses `if` statements instead of CNS triggers.  
Usage is roughly the same as "if" sentences in a typical programming language.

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

`if` uses the same conditional statement as CNS triggers.  
If code is added after the conditional statement, and is enclosed in `{}`. The code within `{}` is executed only while the `if` condition is satisfied.

When you want to put more than one condition, you can write like this:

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

You can put an `if` statement inside an `if` statement to write more complex conditions.  
An `if` statement tests its condition and executes its `{`-part or its `else`-part accordingly. The else-part is optional.  
When you write nested ifs, you can also combine both `if` and `else` in the same line (so called `elseif` statement)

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

Use `IgnoreigHitPause` for ignoring hit pauses.  
Use `Persistent` for specifying the interval between execution frames.  
Code that should be affected by IgnoreHitPause and Persistent needs to be enclosed in {}.  
They can be used individually, or as part of `if` statement (typed before `if`)  
Unlike CNS IgnoreHitPause is not a separate sctrl parameter (except Explod, which allows setting this parameter arbitrarily)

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

Both IgnoreHitPause and Persistent can be specified at the same time. If you specify more than one, bring the `if` statement at the end.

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
In ZSS, use `#` to comment lines of code instead of `;`

## Local variables

A variable that can only be used within a defined state and does not affect other states.  
Up to 256 can be set.  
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

Use: `$ Variable name`  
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

Write in the format of: 
`call FunctionName();`  
Only the functions written above the calling state can be called, so pay attention to the order of calls.

Example: Calling the PlayKOSound() function written above:  
`call PlayKOSound ();`  
You can also include argument by using:
`call FunctionName(argument);`  
See below for details.

### Function arguments 
A function can receive arguments and process it. This could be used to write processes that differ in input.  
Arguments are listed within the parentheses, and are separated by commas.

**Example:** Play a sound in the volume specified in the argument.
```csharp
[Function PlayKOSound(VoiceVolume)]
PlaySnd{
    value: 11,0;
    volumeScale: $VoiceVolume;
}
```
* The received argument is treated as a local variable by the function.  
To call it we use:
`call PlayKOSound(200);` or `call PlayKOSound(50);`

Multiple arguments could be used.
**Example:** The function above but with the capacity of also setting the frequency.
```csharp
[Function PlayKOSound(VoiceVolume, Frequency)]
PlaySnd{
    value: 11,0;
    volumeScale: $VoiceVolume;
    freqMul: $Frequency;
}
```
And to call it we use:
`call PlayKOSound(200, 0.5);`

### Function return value 
Functions can reutn values to the caller. The return value can be specified by writing it after the function definition. The returned value can be assigned to a variable.

A example of a Function with return argument:
```js
[Function IshelperID() ret]

let ret = 0;

if ishelper(1) {
    let ret = 1;
} else if ishelper(2) {
    let ret = 2;
} else if ishelper(3) {
    let ret = 3;
} else if ishelper(4) {
    let ret = 4;
} else if ishelper(5) {
    let ret = 5;
}
```
In this case the return value was specified as `ret` in `[Function IshelperID () ret]`  
You can retrieve the this value for example like this:
```js
let helperIdValue = call IshelperID();
```