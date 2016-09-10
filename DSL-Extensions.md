A few extensions and future proposals to the DSL are provided here.

## Include-All Derivations

The default derivations are currently clean-slate.  ie none of the fields from the source record are included.   Fields must be manually included one by one.

In order to "reverse" this behaviour, an include-all derivation syntax is proposed.   For record to simply add new fields, the following can be done:

```
// Note the "+" prefix for the parent record
derive NobleBeing : +Being {
    firstName : String
    lastName : String
}
```

the NobleBeing record is now simply:

```
record NobleBeing {
    name : String
    race : Race
    role : Role
    gender : Gender

    firstName : String
    lastName : String
}
```

## Negating projections

Another alternative is to reverse the default derivation.  Instead of a default derivation being clean slate, it could include all fields, and the fields to be excluded could be prefixed by a "-":

```
derive KingdomSummary : Kingdom {       // This would include ALL fields in this proposal
    - cities                            // Remove the cities but retain everything else
}
```

Under this schema an exclude-all derivation would look like:

```
derive KingdomSummary : -Kingdom {       // NOTE the "-" before the source - Kingdom
}
```

## Streaming in transformers

Functions in a transformer are great as they allow one to express all transformations as functions that need to be provided by the backend.
This would mean even things like map, filter would need to be provided as functions (and this could be done fairly easily as a "standard library").

A possible extension is to allow native type for lambdas and list comprehensions without going into extensive operators like a full blown language.

Consider again the Town and the Village with different representations of the populations:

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

```
derive Village : City {
    name as cityName

    populationByRace[ignore,count] as populationCounts : array[ count ]
    populationByRace[race,ignore] as populationRaces : array[ race ]
}
```

A few proposals to transform town to village could be:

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

## Default transformers

When default transformers are specified, any time a derivation occurs between a field of Type A to a field of Type B, the transformer that was declared for this type combination is invoked.   A default transformer can be specified as:


```
transform TypeA => TypeB using {
    backend1 = "backend1 specific FQN of function"
    backend2 = "backend2 specific FQN of function"
}
```

eg:

```
transform list[City] => map[string, City] using {
    "java" = "com.onering.transformers.CityToCityMapEntry"
    "python" = "onering.transformers.CityToCityMapEntry"
}
```

**NOTE** that transform methods are bound to the scope in which they are defined (or imported).  This way there are no truly global default transforms - just the ones you define in the current file or imported into the current file.