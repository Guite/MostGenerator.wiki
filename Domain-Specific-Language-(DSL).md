## Aspects and criteria for a fitting DSL
  * Abstraction level (precise <--> compact and efficient)
  * Convention over Configuration
  * Reusable modules (e.g. a search form for two different object types) on model level
  * Choose fitting concrete notation (graphical and/or structural and/or textual and/or hybrid)
    * Possible notations: config params, property files, wizards, feature model configs, excel sheet configs, graph
    * In practice often hybrid (combinations of several different DSLs to describe a system)
    * Example: graphical modeling of structure, but only simple config params (e.g. a table with dropdown fields) for assigning permission roles.

## Hints
  * Writing some well-defined tests is always useful when it comes to maintaining the DSL variabilities.
  * There is always the option to change the domain model when it simplifies templates, transformations and other artifacts. The question is always how many technical concerns may be involved.

## Resources
  * [The Role of Domain Experts in *designing* DSLs](http://voelterblog.blogspot.com/2009/11/role-of-domain-experts-in-designing.html)
  * [From Programming to Modeling and back again](http://www.slideshare.net/schogglad/from-programming-to-modeling-and-back-again)
