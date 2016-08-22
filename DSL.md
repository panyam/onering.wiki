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