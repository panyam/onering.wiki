The Onering DSL is a super set of the [Courier DSL](http://coursera.github.io/courier/).   But a brief overview is shown below:

Onering schemas (like courier schemas) are used to declare primitive types (eg int, string, bool) as well as complex types (such as records, arrays, maps, unions).

# A Simple Schema
Consider the following (mostly self-explanatory) schema:

```
@version = 2.3    // Annotations are arbitrary
record Kingdom {
    @deprecated(doc = "use something else")     // Annotations can be used as single functions
    name : String
    ruler : Being

    @another_annotation(a = 1, b = 2)     // Annotations can be used as composite dictionaries  
    isInWar : bool = false

    capital : City
    cities : array[City]
}

// Following is docstring for the "Being" record
/**
 * The Being record about an individual in the universe.
 */
record Being {
   name : String
   race : Race
   role : Role
   gender : Gender
}

enum Gender {
    Male,
    Female,
    Unspecified,
    Other
}

record Race {
    yearAppeared = DateTime
    raceType : enum {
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

## Default (clean slate) Derivation

Records and other type declarations are fairly straightforward.  At times it is important to be able to derive from an existing record and create a new record.  For example, a name field in a source record may have to be expanded into seperate first and last name fields in the target record.   This is possible with derivations as shown below:

```
derive SimpleBeing : Being {
    firstName : String
    lastName : String
}
```

By default this is a "clean slate" derivation.  Ie it includes NONE of the properties the Being.  The SimpleBeing record now simply looks like:

```
record SimpleBeing {
   // New fields added below
   firstName : String
   lastName : String
}
```


## Including Properties

In a clean slate derivation, since all fields are "left out", fields from the source can be added one by one, or redefined, or retyped or have their default values set/changed or optionality set/changed, eg:

```
derive SimplerBeing : Being {
    // Adding new field
    firstName : String
    lastName : String

    // Note no specification of type is required, just the inclusion is enough
    name
}
```

or:

```
derive SimplerBeing : Being {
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
derive SimplerKingdom : Kingdom {
    name
    capital/name as capitalCityName
}
```

In the above, since the *capital/name* and *name* would clash, the latter would have to be renamed to avoid any naming conflicts.

### Including multiple fields

Using field paths, multiple properties can be included as:

```
derive SimplerBeing : Being {
    // Only include name and race fields
    /(name, race)

    // Or to include ALL fields from the parent:
    / *
}
```

or

```
derive SimplerKingdom : Kingdom {
     // Only capital fields included here and nothing else
    / capital / *

    // same as the below (because capital is at the "root" level):
    capital / *
}
```

## Inline derivation

With a derivation, when a field is assigned a new type, normally it is an existing type.  However sometimes, it may be necessary to modify a field whose type is a record without having to create a new record.

For example, in the EvilKingdom below, only orcs reside and its count is to be kept and nothing more.  It could be achieved by creating a specific City record, called DarkCity and using that type as below:

```
derive EvilKingdom : Kingdom {
    name : String
    ruler : Being
    capital : DarkCity
}

record DarkCity {
    name : String
    numberOfOrcs : Int
}
```

However this requires explicitly having to create types.  Instead the field could be a type that is declared inline:

```
derive EvilKingdom : Kingdom {
    name : String
    ruler : Being
    capital : DarkCity {
        name : String
        numberOfOrcs : Int
    }
}
```

This has the same behaviour as forcing a derivation to take place.   The name of the record is optional and can be left out and a name will be automatically generated for the new record type.  eg the following is also allowed:


```
derive EvilKingdom : Kingdom {
    name : String
    ruler : Being
    capital : {    // NOTE: No name of the record being derived.
        name : String
        numberOfOrcs : Int
    }
}
```

There is a slight difference between inlining a derivation and inlining a record declaration.   When a derivation is used instead of a record, field relationships and dependencies are recorded and maintained (this will be useful when transformers are discussed).

*NOTE*: Field paths can be used to refer to "parent" level properties inside an inlined derivation but NOT in an inlined record.

## Type Streaming

Inline derivations also be used on parametric types.  Consider the cities property of the Kingdom.   It is an array and arrays are a container over a single type (there is nothing special about arrays as other generic types can be easily created and used).

If a well formed Kingdom would like to keep city records as a map keyed by the city name inline derivations can allow that:

```
derive ElvenKingdom : Kingdom {
    cities[C] : map[
        C/name,
        C
     ]
}
```

A few things to note:
* cities[C] suggests that cities is being re-typed in the Kingdom derivation.   The [C] indicates that a field (*cities*) is not only being re-typed but also being transformed to a different generic.
* the map[...] is a type constructor.  Normally maps are defined as: ```map[KeyTypeDeclaration, ValueTypeDeclaration]```.  In similar vain, the map is passed 2 projections.  
* The first projection (C/name) is the field corresponding to the Key type of the map.
* The second projection (C) is the record corresponding to the Value type of the map and is bound to the "C" which is the type parameter of the *cities* property.
* Note that C itself could have been derived inline to only select certain fields, eg:
```
derive ElvenKingdom : Kingdom {
    cities[C] : map[
        C/name,
        : C {    // This implicitly begins the equivalent of ": C {"
            name               // same as C/name
            populationByRace
        }
     ]
}
```
* Above, the inline derived value type of the name is given an auto-generated name.  To provide a manual name for the type parameter (if it is an inline derivation), the following can be done:
```
derive ElvenKingdom : Kingdom {
    cities[C] : map[
        C/name
        record WonderlessCity {        // This is a new named record, so it cannot have projections
            name : String
            populationByRace : map[Race, Int]
        }
        derive WonderlessCity2 : C {  // The value type is given a manual record
                                      // name WonderlessCity
            name               // same as C/name
            populationByRace
        }
        record {    // This is a new unnamed record with an auto generated name,
                    // so it cannot have projections
                    // The "previous" projection cannot be a single value that is
                    // an existing type or a bound type name
                    // as that could technically result in parsing conflict
            name : String
            populationByRace : map[Race, Int]
        }
        derive : C {        // The value type is given an auto-gen name
            name               // same as C/name
            populationByRace
        }
    ]
    cities : map[
        String
        WonderlessCity : City {        // The value type is given a manual record name WonderlessCity
            name               // same as C/name
            populationByRace
        }
    ]
}
```

# Transformers

So far several types and derivations have been declared.  The records and derivations can be passed through the onering code generator to generate the particular incarnations of these declarations in different languages (eg Java, Python etc) and backends, eg Java Pojo (with setters and getters), Immutable Java Pojo (only getters), and others that can be defined by the user of the framework.  More on this on [Onering Backends](Backends).

Consider the City record from above.

It may be that one incantation of it requires population to be stored as an array:


```
derive Town : City {
    name
    wonders
    populationByRace[race, count] as populations : array[ record {
        // Get all fields within the race, flattened to the populations level.
        race / *
        count
    }]
}
```


and another perhaps with the races and counts of the population seperated as seperate arrays:

```
derive Village : City {
    name as cityName

    populationByRace[ignore,count] as populationCounts : array[ count ]
    populationByRace[race,ignore] as populationRaces : array[ race ]
}
```

The resultant records of both these derived cities hold some common information (name and population - the village does not have wonders).  Naturally it must be possible to take a bland city and fill a village record and vice versa (but without wonders going backwards).

The easiest way to specify is this is that we want a transformer as:

```
transformer Town => Village {
}
```

Since the "name" is shared in both, the name field is copied from Town and set into the cityName field in the Village (this is possible because dependencies and origins of fields are tracked in derivations).  However the conversion between populations (in Town) and populationCounts and populationRaces is not deducible.  This can however be specified in the transformer declaration as:

```
transformer Town => Village {
    getPopulationRaces(populations) => populationRaces
    getPopulationCounts(populations) => populationCounts
}
```

NOTE:  ```name => cityName``` is not specified.

In the above declaration custom "getPopulationRaces" and "getPopulationCounts" where specified but not defined.   This definition (one for each language that requires code generation) is provided by the developer so that the resultant transformer code looks something like (if java is chosen):

```
class TownToVillageTransformer {
    public void transform(Town town, Village village) {
        village.setPopulationRaces(getPopulationRaces(town.getPopulations()));
        village.setPopulationCounts(getPopulationCounts(town.getPopulations()));
    }
}
```

This is the power of transformers.   The transformer DSL simply specifies what the dependencies and functions are and delegates/defers the implementation to the particular language backend.  This way as long as the "getPopulationXXX" function implementations are provided, the generated code will compile.  There are a few more nuances about the exact scope and location of the provided functions and those will discussed in the [Onering Backends](Backends).

## Using destination fields in source

TBD

The above transformer specifies two rules - each with an initial function over parameters (from the source record) and the value of this function set to a particular field in the destination type.  

Sometimes it may be required to use the value of a field in the destination record to compute another field in the destination record.  

## Temporary variables

Instead of directly referring to a destination field, temporary values could be created to be used repeatedly.  Consider a Capital city:


```
derive Capital : City {
    name as cityName

    createdDate as DateTime
    modifiedDate as DateTime

    populationByRace[R,I] as populationCounts : array[ I ]
    populationByRace[R,I] as populationRaces : array[ R ]
}
```

It may be that the created date and modified dates must be set to the same values.  This can be done with a temporary value that holds the current time as:

```
transformer Town => Village {
    let $curr_time = current_time()
    $curr_time => createdDate
    $curr_time => modifiedDate
}
```

## Streaming in transformers

A few proposals to get more mileage with streaming to reduce dependencies on functions:


Option 1:
=========

```
transformer Town => Village {
    populations[pop]                 // Stream populations - similar to "for each P in populations"
        =>  pop.count                // take P.count
        =>  populationCounts         // collect each of the previously streamed entries into populationRaces

    populations[pop]                                // "for each pop in populations
        =>  Race{                                   // create an instance of type Race with certain 
                pop/raceType => race,               // params taken from variable pop. Since we know the type of "Race"
                pop/yearAppeared => yearAppeared    // this does not require any language side provisions!
            }
        =>  populationRaces             // collect into populationRaces (type array[Race])
}
```

Option 2:
=========

```
transformer Town => Village {
    populations[pop] => { pop.count => count } => populationCounts[count]
    populations[pop] => { 
        Race {
            pop/raceType => race
            pop/yearAppeared => yearAppeared
        } => race
    } => populationRaces[race]
}
```

Option 3:
=========

```
transformer Town => Village {
    populations[pop] => populationCounts[count] with { pop.count => count } 

    populations[pop] => populationCounts[race] with {
        Race {
            pop/raceType => race
            pop/yearAppeared => yearAppeared
        } => race
    }
}
    
```

to go backwards:


Option 1:
=========
```
transformer Village  => Town {
    <populationCounts, populationRaces>     // Two fields are required to be passed to 
                                            // next observable - "zip", so pass as a tuple "<>"
        => zip[race,count]                  // zip generates a tuple of race, count
        => populationByRace                 // Collect the results in the target record that is a map
}
```

Option 2:
=========
```
transformer Village  => Town {
    // The zip is missing here - so how we stream the two streams is now dependant on introducing a new syntactual thing,
    // eg => for normal zip, -=> for inner join, +=> for outer join or something like that...
    <populationCounts[count], populationRaces[race]> => { some other processing on race and count } => populationByRace[race, count]

    // or let a function do it:
    // NOTE the count,race as variables of the value provided by the zip stream
    zip(populationCounts, populationRaces)[count, race] => populationByRace[race, count]
}
```

Option 3:
=========
```
transformer Village  => Town {
    // The zip is missing here - so how we stream the two streams is now dependant on introducing a new syntactual thing,
    // eg => for normal zip, -=> for inner join, +=> for outer join or something like that...
    <populationCounts[count], populationRaces[race]> => populationByRace[race, count] with {
        some other processing on race and count
    }
}
```


# Declaring bindings

In the transformers, we encountered foreign methods such as zip.  The implementations of these are not part of onering but instead provided by the language/backend for which onering targets.  ie if the code generated is for python then a python implementation must be provided.   All that is required in onering is the types of these methods.

These general syntax for declaring these foreign functions/bindings are:

```
bind <FuncName> (InputTypes) -> OutputType {
    backend1 = "backend1 specific FQN of function"
    backend2 = "backend2 specific FQN of function"
}
```

The zip function would look like:

```
bind zip ([a], [b]) -> [<a,b>] {
    java = "com.onering.backends.Zip.zip"       // In java this is a static method that takes two iterators of generic types
                                                // and returns an iterator of a tuple
    python = "itertools.izip"
}
```

The "Stream" types are critical to ensure that things can be combined and composed with the ```=>``` operator in the transformers.
