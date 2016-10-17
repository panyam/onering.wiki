The Onering DSL is a super set of the [Courier DSL](http://coursera.github.io/courier/).   But a brief overview is shown below:

Onering schemas (like courier schemas) are used to declare primitive types (eg int, string, bool) as well as complex types (such as records, arrays, maps, unions).

# A Simple Schema
Consider the following (mostly self-explanatory) schema:

```java
@version = 2.3    // Annotations are arbitrary
record Kingdom {
    @deprecated(doc = "use something else")     // Annotations can be used as single functions
    name : string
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
   name : string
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

enum Role {
    Knight
    General
    Scout
    Archer
    Grunt
    Wizard
    Soldier
    Mage
    Healer
}

record City {
    name : string

    // A city can have "special" structures within it.
    wonders : Structures

    populationByRace : map[Race, Int]
}

typeref Structures = array[Structure]

typeref Structure = record {
    name : string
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

Records and other type declarations are fairly straightforward.  At times it is important to be able to derive from an existing record and project a combinations of fields onto a new record.   Consider the Kingdom from the previous section.  A summary of a kingdom could simply include the ruler and its name:

```
derive KingdomSummary : Kingdom {
    name
    ruler
    numberOfCities : Int
}
```

This above is an example of a derivation.   The derivation creates a new record that contains only the fields explicitly declared in the derivation.   The resultant KingdomMessage record **WOULD** look like:

```
record KingdomSummary {
    // Existing fields derived from Kingdom
    name : string
    ruler : Being

    // New field added
    numberOfCities : Int
}
```


## Including Properties

In a derivation fields are included by simplying providing their name (eg name and ruler).  They are included without being renamed or retyped.   However fields can also be renamed or retyped (or both) as follows:

```
derive KingdomSummary2 : Kingdom {
    // Including "name" but giving it a new name
    name as kingdomName

    // Including "name" but changing its type
    name : UnicodeString

    // renaming and retyping
    name as unicodeKingdomName : UnicodeString

    // or renaming, retyping, making it optional and giving it a default value
    name as optionalKingdomName : UnicodeString ? = ""
}
```

## Field Paths

Fields can be referenced that are not in the immediate "level" as in the parent, for example to only include the name and capital's name in the KingdomSummary:

```
derive KingdomSummary3 : Kingdom {
    name
    capital/name as capitalCityName
}
```

In the above, since the *capital/name* and *name* would clash, the latter would have to be renamed to avoid any naming conflicts.

### Including multiple fields

Using field paths, multiple properties can be included as:

```
derive KingdomSummaryWithNameAndRuler : Kingdom {
    // Only include name and ruler fields
    /(name, ruler)
}
```

or

```
derive KingdomSummaryWithAllFields : Kingdom {
    // Or to include ALL fields from the parent:
    /(*)
}
```

or

```
derive KingdomSummaryWithCapital : Kingdom {
     // Only capital fields included here and nothing else
    / capital / (*)
}

derive KingdomSummaryWithCapital2 : Kingdom {
    // same as the below (because capital is at the "root" level):
    capital / (*)
}
```

## Inline derivation

Consider the Kingdom again with its capital field that is a City.   The stronghold of an orc kingdom, may be intersted in knowing how many orcs reside in the capital and nothing else (who else would live with orcs?):

```
derive OrcLand : Kingdom {
    name                        // Orc kingdoms also needs names
    capital => OrcCity {        // Capitals also have names and only contain the orc population size
        name
        numberOfOrcs : Int
    }
}
```

The capital record has now being redefined inline (prototypal derivation?).   The above is **shorthand** for the more explicit derivation of a record which results in the two derivations below:

```
derive OrcCity : City {
    name
    numberOfOrcs : Int
}

derive OrcLand : Kingdom {
    name
    capital : OrcCity
}
```

***NOTE***: Field paths can be used to refer to "parent" level properties inside an inlined derivation.

## Streaming in derivations

With inline derivation fields can be retyped.   This also applies to collection types.  Consider the kingdom again:

```
record Kingdom {
    name : String
    ruler : Being
    isInWar : bool = false
    capital : City
    cities : array[City]
}
```

If the cities is to be converted into a map instead in, we could do:

```
derive ElvenKingdom : Kingdom {
    cities : map[string, City]
}
```

The problem is now there is no way to convert an array of City records into a map of cities keyed by the city name.  However this can be alleviated by providing the derivation in such a way that the association between the source (array of City) and the destination (map[string, City]) can be inferred:

```
derive ElvenKingdom : Kingdom {
    cities[C] => map[
        C/name,
        C
     ]
}
```

1. Above the cities is being projected and the identifier "C" maps to each element in cities that needs to be transformed.
2. The RHS is a map[key_type, value_type].
   1. The "key_type" not only indicates which (combination of) fields from the source are required to be used as a key, it also provides the final type of the key.
   2. Same thing with the "value_type"
3. "map" takes in 2 parameters - but this way any collection can be specified here over as many parametric types as required.   There is nothing special about map types.


# Transformers

So far several types and derivations have been declared.  The records and derivations can be passed through the onering code generator to generate the particular incarnations of these declarations in different languages (eg Java, Python etc) and backends, eg Java Pojo (with setters and getters), Immutable Java Pojo (only getters), and others that can be defined by the user of the framework.  More on this on [Onering Backends](Backends).

Consider the City record from above.

It may be that one incantation of it requires population to be stored as an array:


```
derive Town : City {
    name
    wonders
    populationByRace as populations [race, count] => array[ {
        // Get all fields within the race, flattened to the populations level.
        race / (*)
        count
        createdTime : DateTime
        anEnum : enum { A, B, C }
    } ]
}
```


and another perhaps with the races and counts of the population seperated as seperate arrays:

```
derive Village : City {
    name as cityName

    populationByRace as populationCounts [__ignore__, count] => array[ count ]
    populationByRace as populationRaces [race, __ignore__] => array[ race ]
}
```

The resultant records of both these derived cities hold some common information (name and population - the village does not have wonders).  Naturally it must be possible to take a bland city and fill a village record and vice versa (but without wonders going backwards).

The easiest way to specify is this is that we want a transformer as:

```
transformer MyDefaultTransformer Town => Village {
}
```

Since the "name" is shared in both, the name field is copied from Town and set into the cityName field in the Village (this is possible because dependencies and origins of fields are tracked in derivations).  However the conversion between populations (in Town) and populationCounts and populationRaces is not deducible.  This can however be specified in the transformer declaration as:

```
transformer MyCustomTransformer Town => Village {
    getPopulationRaces(populations) => populationRaces
    getPopulationCounts(populations) => populationCounts
}
```

NOTE:  ```name => cityName``` is not specified.

In the above declaration custom "getPopulationRaces" and "getPopulationCounts" where specified but not defined.   This definition (one for each language that requires code generation) is provided by the developer so that the resultant transformer code looks something like (if java is chosen):

```
class TownToVillageTransformer {
    public void transform(Town town, Village village) {
        village.setCityName(town.getName()); // Note this was handled for you based on parent field match
        village.setPopulationRaces(getPopulationRaces(town.getPopulations()));
        village.setPopulationCounts(getPopulationCounts(town.getPopulations()));
    }
}
```

This is the power of transformers.   The transformer DSL simply specifies what the dependencies and functions are and delegates/defers the implementation to the particular language backend.  This way as long as the "getPopulationXXX" function implementations are provided, the generated code will compile.  There are a few more nuances about the exact scope and location of the provided functions and those will discussed in the [Onering Backends](Backends).

## Assigning names to source and destination fields.

By default, the source and destination types can be referred by the default names "src" and "dest", ie:

```
transformer MyTransformerTown => Village {
    src/name => cityName
}
```

The names can be changed by assigning names for these bindings in the transformer itself:

```
transformer MyTransformer Town(town) => Village(village) {
    town/name => village/cityName
}
```

If a binding name is not provided in the transformer rule the the field path in the rule is bound according to the following rules:

1. If the binding happens in the left hand side of the rule, then first check if the fields belongs to the source record (since source records are readonly and immutable).
2. Then check for the field path from within the destination record.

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
    let current_time() => curr_time
    curr_time => createdDate
    curr_time => modifiedDate
}
```

## Standard Library

To ease the pain of having to write some very common functions in transformers, the following functions are already provided:

* **map**
* **filter**
* **reduce**
* **zip**
* **first**
* **second**
* **count**
* *and others...*



# Declaring bindings

In the transformers, we encountered foreign methods such as zip.  The implementations of these are not part of onering but instead provided by the language/backend for which onering targets.  ie if the code generated is for python then a python implementation must be provided.   These are provided via bindings in two ways.

## Function Specific Bindings

In function specific bindings a function (name and signature) is bound to the various FQNs in each of the target languages/backends, via:

```
bind <FuncName> (InputTypes) -> OutputType {
    backend1 = "backend1 specific FQN of function"
    backend2 = "backend2 specific FQN of function"
}
```

The zip function would look like:

```
bind zip ([a], [b]) -> [<a,b>] {                // <> denotes a tuple
    java = "com.onering.backends.Zip.zip"       // In java this is a static method that takes two iterators of generic types
                                                // and returns an iterator of a tuple
    python = "itertools.izip"
}
```

The [] indicate streamable/observable types (not just lists).

## Platform/Backend Specific Bindings

In platform specific bindings all function and type bindings are specified and grouped by the respective platform with:

```
platform <platform_name> {
    func function_name1 <function_signature1> => "function 1 fqn"
    func function_name2 <function_signature2> => "function 2 fqn"

    type parametrized_type_declaration = "type template"
}
```

eg:

```
platform java {
    func hash String -> long  => "org.example.StringUtils.hash"

    type array[byte]     => "byte[]"
    type array[$1]       => "List<$1>"
}