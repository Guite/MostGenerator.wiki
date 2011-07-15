We know template languages like Smarty. Well, Xpand is not that different - except it's far more powerful.

## Basic concepts
  * Polymorphism
  * Aspect orientation
    * Inject additional code in aspect templates
    * Override code with aspect templates
  * Extensions with [Xtend](https://github.com/Guite/MostGenerator/wiki/Xtend). Both languages use the same [type system](https://github.com/Guite/MostGenerator/wiki/Typesystem).

## Examples
Xpand uses guillemonts to enclose its tags. All other content is direct output. Here is a sample listing to explain the most important constructs.

    ≪REM≫Import a namespace for shorter notations≪ENDREM≫
    ≪IMPORT meta::model≫

    ≪DEFINE classFile FOR Entity≫
        ≪FILE name + '.java'≫
            public class ≪name≫ {
                ≪EXPAND classVars≫
                public ≪name≫() {
                }
            }
        ≪ENDFILE≫
    ≪ENDDEFINE≫
    ≪DEFINE classVars FOR Entity≫
        ≪FOREACH Attribute AS attr≫
            private ≪attr.Type.name≫ ≪attr.name≫;
        ≪ENDFOREACH≫
    ≪ENDDEFINE≫

The define tag starts a template block which can be referenced through a unique name by the workflow as well as in other template blocks, whereby parameter lists may optionally be specified. At the end of the directive stands the meta model type for that the template block is intended. Within the template block there is an implicite _this_ parameter defined for the assigned meta class instance. Thus the input of _≪name≫_ is sufficient in the example above. Xpand supports a parameterised polymorphism on template level, making it possible to define multiple template blocks on the same name for different meta classes. The template engine then decides about selecting the fitting template block depending on the treated object type.

The FILE block defines the output file. Everything within this block is being written into the specified file.

With the EXPAND tag a template block can be called to include its output. The following variants exist:

  * _≪EXPAND myDef FOR myObject≫_: Calls the template _myDef_ for _myObject_. The _myObject_ object must be an instance of the meta class for which the template was written for.
  * _≪EXPAND myDef≫_: Calls the template _myDef_ for the current object. This is the same as _≪EXPAND myDef FOR this≫_.
  * _≪EXPAND myDef FOREACH myElems≫_: Calls the template _myDef_ for each element of a collection.

A FOREACH block processes all according content for all objects of a given collection, similar to the EXPAND-FOREACH command. Within a FOREACH block every other tag is allowed, for example additional loops.

## Resources
  * Tutorial: [Getting started with code generation with Xpand](http://www.peterfriese.de/getting-started-with-code-generation-with-xpand/)
  * [Documentation](http://help.eclipse.org/galileo/topic/org.eclipse.xpand.doc/help/ch01s06.html)
  * [Wiki](http://wiki.eclipse.org/Xpand)
  * [Forums](http://www.eclipse.org/forums/index.php?t=thread&frm_id=24&)
  * Certain aspects
    * [Lazy evaluation in Xpand](http://kthoms.wordpress.com/2010/02/15/lazy-evaluation-in-xpand/)
    * [Profiler for introspection](http://www.heikobehrens.net/2009/09/25/profiler-for-xpandxtendcheck/)
    * [Global vars in Xpand](http://openarchitectureware.org/forum/viewtopic.php?showtopic=9027) (maybe useful when having multiple generators)

## Specific aspects
### Multiple target directories
To write files into the file system FILE and ENDFILE tags are used. The filename is relative to the given _outlet_ and may contain directory specifications. During a workflow definition it is possible to assign multiple target directories which are called _outlets_.

## Aspect orientation
With the AROUND tag Xpand allows aspect orientation on template level by allowing specification of template blocks around pointcuts. These pointcuts define for which joinpoints the code should be applied. The workflow uses an advice component to load the aspect templates and making the generator know them. Here are some examples for how aspect templates could look like:

    ≪AROUND templates::Root::classFile FOR Entity≫
        // this is a before advice
        «targetDef.proceed()»
    ≪ENDAROUND≫

    ≪AROUND templates::Root::classVars FOR Entity≫
        «targetDef.proceed()»
        // this is an after advice for «targetDef.name»
    ≪ENDAROUND≫

A pointcut consists of a full qualified name, the optional parameter list as well as the target type. The _targetDef_ variable defined within AROUND blocks can be used for continueing the original template block and for retrieving additional information.
