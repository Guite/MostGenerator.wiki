
## Aspects and criteria for a fitting DSL
  * Abstraction level (precise <--> compact and efficient)
  * Convention over Configuration
  * Reusable modules (e.g. a search form for two different object types) on model level
  * Choose fitting concrete notation (graphical and/or structural and/or textual and/or hybrid)
    * Possible notations: config params, property files, wizards, feature model configs, excel sheet configs, graph
    * In practice often hybrid (combinations of several different DSLs to describe a system)
    * Example: graphical modeling of structure, but only simple config params (e.g. a table with dropdown fields) for assigning permission roles.
  * Variants can be expressed by feature models. Thereby a configuration DSL is wrapped around a given structural model, so that both models are weaved together dynamically during generation. Linking model elements can for example happen by naming conventions or by explicit associations (depending on whether those references are needed).

## Resources
  * [Challenges in DSL Design](http://www.slideshare.net/sefftinge/challenges-in-dsl-design)
  * [The Role of Domain Experts in *designing* DSLs](http://voelterblog.blogspot.com/2009/11/role-of-domain-experts-in-designing.html)
  * [From Programming to Modeling and back again](http://www.slideshare.net/schogglad/from-programming-to-modeling-and-back-again)
  * http://abstratt.com/blog/2010/02/08/uml-may-suck-but-is-there-anything-better/
  * [Mastering differentiated mdsd requirements](http://www.slideshare.net/HeikoB/mastering-differentiated-mdsd-requirements-at-deutsche-boerse-ag)
  * [Best Practices for flexible and maintainable code generators](http://www.slideshare.net/itemis/oawcartridges)
