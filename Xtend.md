
Xtend is a functional language which makes it possible to extend meta model types with additional behaviour. These _extensions_ can be called from [Xpand templates](https://github.com/Guite/MostGenerator/wiki/Xpand), but also from within Xtend itself. With so-called _create extensions_ Xtend can also do model transformation. Both languages use the same [type system](https://github.com/Guite/MostGenerator/wiki/Typesystem).

## Basic concepts
  * _TODO_

## Examples
  * _TODO_

## Resources
  * [Documentation](http://help.eclipse.org/galileo/topic/org.eclipse.xpand.doc/ch01s05.html)
  * [Forums](http://www.eclipse.org/forums/index.php?t=thread&frm_id=23)
  * Certain aspects
    * [Profiler for introspection](http://www.heikobehrens.net/2009/09/25/profiler-for-xpandxtendcheck/)

## Specific aspects

### Calling functions recursively
Within a recursive function the termination condition is specified with a ternary operator.

    String fooBar(MyElement n) : n.parent == null ? n.name : fooBar(n.parent)+’::’+n.name;

### Automatic collection processing
In Xtend a function can be performed on the elements of a list or a set. If the function expects a list as parameter it is called with the given list. If it expects a single element as parameter it is automatically called for all elements contained in the list.

    uml::String getFirstAttribute(uml::Package p) : p.ownedElement.typeSelect(uml::Class).getAllAttributes().first().name;

This defines a function for the UML meta model (not relevant for us, just as example). This function
  * determines the list of all contained elements in a given package
  * reduces these to elements with the UML type ''Class''
  * determines the attributes of all classes in the reduced list
  * selects the first found attribute
  * returns the name of this attribute as String

Because the function getAllAttributes() requires an element of the UML type _Classiﬁer_, but receives a list from the function typeSelect(), Xtend does automatically apply it on all list elements iteratively.

