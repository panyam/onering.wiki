A few extensions and future proposals to the DSL are provided here.

# Include-All Derivations

The default derivations are currently clean-slate.  ie none of the fields from the source record are included.   Fields must be manually included one by one.

In order to "reverse" this behaviour, an include-all derivation syntax is proposed.   For record to simply add new fields, the following can be done:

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

