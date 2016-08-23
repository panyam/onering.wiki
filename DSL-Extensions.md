A few extensions and future proposals to the DSL are provided here.

# Include-All Derivations

The default derivations are currently clean-slate.  ie none of the fields from the source record are included.   Fields must be manually included one by one.

In order to "reverse" this behaviour, an include-all derivation syntax is proposed.   Again for a 

## Include-All Derivation

On the other hand, it may be that we only want to include "some" properties of the original record.  ie create a simplified derivation of a record.  That can be done with a "clean slate" derivation as:

```
// Note the "+" prefix for the parent record
derive BetterBeing : +Being {
    firstName : String
    lastName : String
}
```

the BetterBeing record is now simply:

```
record BetterBeing {
    name : String
    race : Race
    role : Role
    gender : Gender

    firstName : String
    lastName : String
}
```