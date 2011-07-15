
# Type system of Xpand and Xtend
Both [Xpand](https://github.com/Guite/MostGenerator/wiki/Xpand) and [Xtend](https://github.com/Guite/MostGenerator/wiki/Xtend) use the same type system internally.

# Basic concepts
  * _TODO_

## Examples
### General hints for navigation in tree of model elements
Expression:

    rootObj.eAllContents.typeSelect(T)
        // rootObj      = the root containing everything
        // eAllContents = a collection with all objects
        // typeSelect   = sub collection with only all instances of type T

In Xpand template:

    «IMPORT model»

    «DEFINE root FOR myPackage::Model-»
        «FOREACH eAllContents.typeSelect(myPackage::SimpleValue)) AS value-»
            «value.myOperation()»
        «ENDFOREACH-»
    «ENDDEFINE»


### Another example
  * _TODO_

## Resources
  * [Type System](http://help.eclipse.org/galileo/topic/org.eclipse.xpand.doc/help/ch01s02.html)
  * [Expressions](http://help.eclipse.org/galileo/topic/org.eclipse.xpand.doc/help/ch01s03.html)

