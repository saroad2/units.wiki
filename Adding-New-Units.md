
# adding_new_units

back to [home](Home.md)

There are 2 primary ways for adding new units to the library:
* Adding new units using the code generator
* Adding units manually

> We highly recommend adding new units only by using the units generator.
If you still wish to add a new unit manually, you should read the contributors guide first. Here we'll only explain how to use the generator.

# Getting started

The units generator reads a [json](http://www.json.org/) file and generate all units from it
In order to add new units to the library go to unit_generator/src/main/resources/data/units.json

## Adding new unit type

This is the abstract type of units (such as length, duration, force, frequency, etc.). You can add new unit types by adding a new json object the "unit_types" list. This object must have a "type_name" slot with a valid name (only letters and spaces).
There are 2 kinds of unit types:

### Basic type

This is a type that's not dependant on any other unit type. For example, length, duration, mass, angle, etc.
A new unit type is a basic type by default.

### Complex type

This is a type that depends on other units. A complex type is always a ratio and/or multiplication of other units.
For example:

> speed = length/duration

> area = length * length

> force = mass \* length / duration \* duration = mass \* exceleration

> energy = mass \* length \* length / duration \* duration = mass \* speed \* speed = force \* length

In order to add new complex type, add to your new unit type json object a "ratio" slot with a json object that has the following slots in it:
* numerators - a json list of strings with the names of the units which are in the numerator of the declaration fraction. If a unit is multiplied few times in the numerator, write it the same amount of times.
* denumerators - a json list of strings with the names of the units which are in the denumerator of the declaration fraction. If a unit is multiplied few times in the denumerator, write it the same amount of times.

### Examples

Basic type:

```json
{
    "type_name" : "length",
}
```

Multiply type:

```json
{
    "type_name" : "area",
    "ratio" : {
        "numerators" : ["length", "length"],
        "denumerators" : []
    }
}
```


Ratio type:

```json
{
    "type_name" : "speed",
    "ratio" : {
        "numerators" : ["length"],
        "denumerators" : ["duration"]
    }
```

Complex type:

```json
{
    "type_name" : "force",
    "ratio" : {
        "numerators" : ["mass", "length"],
        "denumerators" : ["duration", "duration"]
    }
```

## Adding new unit scale

This is the actual unit (such as meters, yards, degrees, newtons, hertz, etc.). 
Every unit scale has a type. You can add new scales to an existing type or create a new type.
You should add the new scale to the "unit_scales" list of this type as a json object. This object must have a "singular_name" and "plural_name" slots with a string value which are used for prints. If the "plural_name" value doesn't have letters and spaces only you should add a "name" slot that does.

Every new scale must also have **exactly one** of the followings.

* "is_basic" - this is a boolean slot that sais that this is the first scale of a type. There can be at most one scale with this slot per type.
* "multiplyer_number" and "relative_to" - those slots imply the relation between this new scale **to an existing scale**. for example, yards is 0.9144 meters.
* "multiplyer_number" and "relative_to" - Same is the above, but with string such as kilo, mega, centi, etc. as a multiplyer.
* ratio - same as types ratio, but for scales. for example:
> newtons = kilograms * meters / seconds * seconds

### Examples

Basic type:

```json
{
    "type_name" : "length",
    "unit_scales" : [
        {
            "singular_name" : "meter",
            "plural_name" : "meters",
            "is_basic" : "true"
        },
        {
            "singular_name" : "yard",
            "plural_name" : "yards",
            "multiplyer_number" : 0.9144,
            "relative_to" : "meters"
        },
        {
            "singular_name" : "kilometer",
            "plural_name" : "kilometers",
            "multiplyer_string" : "kilo",
            "relative_to" : "meters"
        }
    ]
}
```

Multiply type:

```json
{
    "type_name" : "volume",
    "ratio" : {
        "numerators" : ["length", "length", "length"],
        "denumerators" : []
    }
    "unit_scales" : [
        {
            "name" : "cubic meters",
            "singular_name" : "meter^3",
            "plural_name" : "meters^3",
            "ratio" : {
                "numerators" : ["meters", "meters", "meters"],
                "denumerators" : []
            }
        },
        {
            "singular_name" : "liter",
            "plural_name" : "liters",
            "multiplyer_string" : "milli",
            "relative_to" : "cubic meters"
        }
    ]
}
```

## Generating!

After you finished on adding your new units, build the project using [Gradle](https://gradle.org/), and the new units will be generated and compiled.

> **If you think that this new unit is helpful for others, contribute it to the library with a pull request! but don't forget to test it first ;)**