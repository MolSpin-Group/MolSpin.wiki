To run MolSpin, you must first prepare an input file which describes the spin system(s) you want to investigate, settings for your calculations, and the type of calculations you want to perform. To make this as easy and intuitive as possible, MolSpin uses a very elaborate format for input files, which in some ways look similar to the C programming language but much simpler.

Employing such an elaborate input format has the effect that input files may become rather large. Therefore you should know that it is possible to split the input into multiple files using the `#include` preprocessor directive.

The following subsections walk you through the main elements of the input file formats.

---

#### Overall structure: Objects and Object Groups

All input in MolSpin is organized in **objects**, and each object must belong to an **object group**. The same syntax is used for defining objects and object groups: first, a keyword and a name are specified, separated by a space, and then the contents of the object or object group are contained between `{` and `}`. 

Here is an example where a **SpinSystem** object group is created, containing a **Spin** object:

```cpp
SpinSystem MySystem
{
    Spin SomeParticle
    {
        spin = 1/2;
        type = electron;
    }
}
```

Indentation (spaces and tabs) and line breaks are ignored by MolSpin, so the same definitions could be written as:

```cpp
SpinSystem MySystem{Spin SomeParticle{spin=1/2;type=electron;}}
```

Although this way of writing the input is valid, it is not easy to see what is going on, so it is recommended that you format your input files like the first example above!

There are only three types of object groups: **SpinSystem**, **Settings**, and **Run**. The **Run** group (referred to as the **run section**) is unique since it cannot be assigned a name. 

Different object groups contain different types of objects. For example, **SpinSystem** groups contain objects like **Spin**, **Interaction**, **Transition**, **State**, and a single **Properties** object. The **Settings** group contains **Settings** objects and any number of **Action** and **Output** objects. The **Run** section contains **Task** objects describing what kinds of calculations to perform.

---

#### Comments

The MolSpin input format uses the same conventions for comments as in the C programming language: two slashes (`//`) are used for single-line comments, and `/* */` for multi-line or in-line comments. 

```cpp
This is not a comment // But this IS a comment!
Not a comment /* this is a comment */ Not a comment again!
/*
Here is a comment
that spans multiple lines!
*/
```

---

#### Case sensitivity and strings

The input format is **not case sensitive** for normal input, but there is one notable **exception**: **strings** are case sensitive.

Strings are defined between quotation marks and have the unique property that they preserve spaces. Here is an example where the magnetic field vector of the Zeeman interaction is defined using a string:

```cpp
Interaction Zeeman
{
    type = Zeeman;
    field = "0 0 1e-5";
    spins = electron1, electron2;
}
```

Be cautious when using strings as they imply case sensitivity. Especially when writing names, the names of objects or object groups can become case-sensitive by using a string:

```cpp
Interaction "Zeeman" // The name is now case sensitive - only strings can refer to it!
{ /* contents... */ }
```

---

#### Input file example

As an example, we will set up a calculation of the singlet yield of a radical pair for different external magnetic fields. 

```cpp
SpinSystem RPSystem
{
    Spin electron1
    {
        spin = 1/2;
        type = electron;
        tensor = isotropic(2);
    }
    
    Spin electron2
    {
        spin = 1/2;
        type = electron;
        tensor = isotropic(2);
    }
}
```

This defines two spin-1/2 particles and sets the Landé g-factor to 2 (i.e. the isotropic g-tensors). Next, we add two more spins:

```cpp
Spin nucleus1
{
    spin = 1/2; // This is a spin-1/2 like a proton
    type = nucleus;
    tensor = isotropic("1.0");
}

Spin nucleus2
{
    spin = 1; // This is a spin-1 nucleus like nitrogen
    type = nucleus;
    tensor = anisotropic("0.5 0.5 0");
}
```

Next, we define hyperfine interactions:

```cpp
Interaction Hyperfine1
{
    type = Hyperfine;
    group1 = electron1;
    group2 = nucleus1;
    prefactor = 1e-3;
}

Interaction Hyperfine2
{
    type = Hyperfine;
    group1 = electron2;
    group2 = nucleus2;
    prefactor = 1e-3;
}
```

Now, we add an external magnetic field as a Zeeman interaction:

```cpp
Interaction Zeeman
{
    type = Zeeman;
    field = "0 0 5e-5";
    spins = electron1, electron2;
}
```

Next, define the initial state of the radical pair:

```cpp
State Singlet
{
    spins(electron1, electron2) = |1/2,-1/2> - |-1/2,1/2>;
}

State T0
{
    spins(electron1, electron2) = |1/2,-1/2> + |-1/2,1/2>;
}

State Tp
{
    spin(electron1) = |1/2>;
    spin(electron2) = |1/2>;
}

State Tm
{
    spin(electron1) = |-1/2>;
    spin(electron2) = |-1/2>;
}

State Identity
{
}
```

The `Identity` state is used to specify spin-independent processes:

```cpp
Transition spinindependent_decay
{
    rate = 1e-3;  // The rate constant
    source = Identity; // Specify the state here
}
```

Finally, set the initial state:

```cpp
Properties properties
{
    initialstate = Singlet;
}
```

---

#### Settings and Run section

Now we create the Run section to perform a quantum yield calculation:

```cpp
Run
{
    Task CalculateQuantumYield
    {
        type = RP-SymmetricUncoupled;
        logfile = "logfile.txt";
        datafile = "result.dat";
    }
}
```

Next, specify the settings:

```cpp
Settings
{
    Settings general
    {
        steps = 500;
    }

    Action scan
    {
        value = 0.001;
        direction = "0 0 1";
        type = addvector;
        vector = RPSystem.Zeeman.field;
    }

    Output fieldstrength
    {
        type = length;
        vector = RPSystem.Zeeman.field;
    }
}
```

You are now ready to run MolSpin using your input file:

```bash
molspin my_input.msd
```

The `.msd` file extension is recommended for MolSpin input files.
