The Onering DSL is a super set of the [Courier DSL](http://coursera.github.io/courier/).   But a brief overview is shown below:

Onering schemas (like courier schemas) are used to declare primitive types (eg int, string, bool) as well as complex types (such as records, arrays, maps, unions).

# A Simple Schema
Consider the following (mostly self-explanatory) schema:

```
record Kingdom {
    name : String
    ruler : Being
    isInWar : bool = false
    capital : City
    cities : array[City]
}

record Being {
   race : Race
   role : Role
   name : String
   gender : Gender
}

enum Gender {
    Male,
    Female,
    Unspecified,
    Other
}

enum Race {
    Human
    Elf
    Orc
    Dwarf
    Goblin
    Wizard
    Eagle
    Dragon
    Hobbit
}

enum Role [
    Knight
    General
    Scout
    Archer
    Grunt
    Wizard
    Soldier
    Mage
    Healer
]

record City {
    name : String

    // A city can have "special" structures within it.
    wonders : Structures

    populationByRace : map[Race, Int]
}

typeref Structures = array[Structure]

typeref Structure = record {
    name : String
    builtBy : Being
    builtOn : DateTime
    details : union[
        Wall,
        Palace,
        Mill,
        Barrack
    ]
}
```

# Derivations

## Default Derivation

Records and other type declarations are fairly straightforward.  At times it is important to be able to derive from an existing record and create a new record.  For example, a name field in a source record may have to be expanded into seperate first and last name fields in the target record.   This is possible with derivations as shown below:

```
derive BetterBeing : Being {
    firstName : String
    lastName : String
}
```

By default this includes "all" properties of the Being object.  The BetterBeing record now simply looks like:

```
record BetterBeing {
   race : Race
   role : Role
   name : String
   gender : Gender

   // New fields added below
   firstName : String
   lastName : String
}
```

## Clean Slate Derivation

On the other hand, it may be that we only want to include "some" properties of the original record.  ie create a simplified derivation of a record.  That can be done with a "clean slate" derivation as:

```
// Note the "-" prefix for the parent record
derive SimplerBeing : -Being {
    firstName : String
    lastName : String
}
```

the SimplerBeing record is now simply:

```
record SimplerBeing {
    firstName : String
    lastName : String
}
```

## Including Properties

In a clean slate projection, since all fields are "left out", fields from the source can be added one by one, or redefined, or retyped or have their default values set/changed or optionality set/changed, eg:

```
// Note the "-" prefix for the parent record
derive SimplerBeing : -Being {
    // Adding new field
    firstName : String
    lastName : String

    // Note no specification of type
    name
}
```

or:

```
derive SimplerBeing : -Being {
    // Including "name" but giving it a new name
    name as beingName

    // Including "name" but changing its type
    name : UnicodeString

    // renaming and retyping
    name as beingName : UnicodeString

    // or renaming, retyping, making it optional and giving it a default value
    name as beingName : UnicodeString ? = ""
}
```

## Field Paths

Fields can be referenced that are not in the immediate "level" as in the parent, for example if a simpler kingdom is to be created with only its name and its capital city's name:

```
derive SimplerKingdom : -Kingdom {
    name
    capital/name as capitalCityName
}
```

In the above, since the *capital/name* and *name* would clash, the latter would have to be renamed to avoid any naming conflicts.

### Including multiple fields

Using field paths, multiple properties can be included as:

```
derive SimplerBeing : -Being {
    // Only include name and race fields
    /(name, race)

    // Or to include ALL fields from the parent:
    / *
}
```

or

```
derive SimplerKingdom : -Kingdom {
     // Only capital fields included here and nothing else
    / capital / *

    // same as the below (because capital is at the "root" level):
    capital / *
}
```

## Projections

# Transformations

## Rules

## Transformer Groups

# Renderers

## Default Renderers