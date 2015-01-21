[Status](Home#status)

[Design principles](Home#design-principles) 

[Immutability](Home#immutability) 

[Nullable values](Home#nullable-values)


### Status

#### 0.50 (in progress) 

will be major rework to properly support entity update. Code will stay in its own branch-0.50.
For things to do, see [Milestone 0.50](https://github.com/opendatatrentino/openentity-api/milestones/0.50)

#### 0.26 (current)

- Entity model: to be reworked, shrinked and needs implementation of interfaces
- SemanticText and NLP stuff: has implementations and it's quite stable. Maybe for SemanticText we should remove Sentence and just keep a list of words
- provenance: to be removed and put in <a href="https://github.com/opendatatrentino/traceprov" target="_blank">TraceProv </a> repository

### Design principles

OpenEntity should be a generic interface to support a variety of knowledge bases:

- The API should be simple, without Java generics and deep class hierarchies
- Immutable classes should be used wherever possible
- Classes should be expected to have missing values, either because not offered by the knowledge base (it might not support concepts) or too expensive to fetch (for example, batch read of entities might not be available). 
- Implementations will not be concerned with serialization, so API users will be able to use any serialization framework they prefer. TODO we might provide how-to examples/interfaces with Jackson in a separate module, though
- Provenance will be handled in the separate <a href="https://github.com/opendatatrentino/traceprov" target="_blank">TraceProv </a> repository. Since currently most projects will depend on TraceProv, utility functions should go there, in <a href="https://github.com/opendatatrentino/traceprov/blob/master/src/main/java/eu/trentorise/opendata/commons/OdtUtils.java" target="_blank"> OdtUtils </a> class

### Immutability

Immutability prevents hard to find errors and in most cases doesn't actually hit perfomances. Thus interfaces shouldn't have methods for setting properties and most implementation classes should be immutable.  To this end, implementations will leverage classes and principles of  <a href="https://code.google.com/p/guava-libraries/wiki/ImmutableCollectionsExplained" target="_blank">Google Guava immutable collections</a> 

#### Cloning

Immutable objects require shallow cloning of the object anytime a modification is needed. To easily clone objects with many fields, since Java clone() is deprecated,  we can use <a href="https://github.com/EsotericSoftware/kryo#copyingcloning" target="_blank">Kryo</a> :

```
    Kryo kryo = new Kryo();
    SomeClass someObject = ...
    SomeClass copy2 = kryo.copyShallow(someObject);
```
Another alternative is using _immutables.org_ to generate builders, as [already done in TraceProv](https://github.com/opendatatrentino/traceprov/wiki/Contributing)  

#### with methods

Class implementations instead of 'set' methods should thus have 'with' methods that always return a new copy, i.e.:

```
semText.with("Ciao")
```
will produce a new SemanticText object with text "Ciao" and all other parameters equals to the original semText object.

#### copyOf factory methods

To copy the object of an existing interface static 'copyOf' methods are provided, i.e.:

```
SemanticText.copyOf(ISemanticText semText)
```

will return a new object copied from semText OR the very same semText if it is an instance of SemanticText (and is thus immutable)

#### Builder classes

TODO We need builder classes to create a new object by inexpensively modifying several parameters of an immutable object. So to have calls like

```
myObj.builder().withFoo("hello").withBar("world").build();
```

that create only ONE new object instead of two (one for each _with_ call).

### Nullable values

To mark nullable variables we used the @Nullable tag from from JSR-305.  <a href="https://blogs.oracle.com/geertjan/entry/netbeans_ide_7_3_knows" target="_blank">Latest IDEs</a> can recognize the tag and warn about unchecked null usage. Wherever possible we also marked Refine nullable fields. We consider all the objects as non null unless marked otherwise. todo how to configure default value?

Example usage:

```
@Nullable String s;
```

TODO - probably using the <a href="https://code.google.com/p/guava-libraries/wiki/UsingAndAvoidingNullExplained" target="_blank">Optional class of Guava</a>   would be better, but adopting it would cause compatibility problems with existing code


