

### Design principles

### Immutability

Immutability prevents hard to find errors and in most cases doesn't actually hit perfomances. Thus interfaces shouldn't have methods for setting properties and most implementation classes should be immutable.  To this end, implementations will leverage Google [[Guava immutable collections | https://code.google.com/p/guava-libraries/wiki/ImmutableCollectionsExplained]] classes. 


#### Nullable values

To mark nullable variables we used the @Nullable tag from from JSR-305.  [Latest IDEs](https://blogs.oracle.com/geertjan/entry/netbeans_ide_7_3_knows) can recognize the tag and warn about unchecked null usage. Wherever possible we also marked Refine nullable fields. We consider all the objects as non null unless marked otherwise. todo how to configure default value?

Example usage:

```
@Nullable String s;
```

TODO - probably using the [[Optional class of Guava | https://code.google.com/p/guava-libraries/wiki/UsingAndAvoidingNullExplained]] would be better, but adopting it would cause compatibility problems with existing 


### Status


0.26
