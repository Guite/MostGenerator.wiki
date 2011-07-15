This page describes how developers of this project can setup their Eclipse IDE accordingly.

## Eclipse distribution
  1. Go to the [http://eclipse.org/downloads/ Eclipse downloads] page
  2. Download the latest _Eclipse Indigo 3.7_ package for your platform (**Classic SDK**)
  3. Unpack the archive into your favourite directory
  4. Start the eclipse executable inside this folder
  5. Choose a workspace directory and check _remember this_ to avoid the same question next time

## Add required features from Eclipse update sites
### Helios Update site
  1. _Help > Install New Software..._
  2. Select site: _Indigo - http://download.eclipse.org/releases/indigo_
  3. Select the following features:
    * EGit (git support)
    * MWE (Modeling Workflow Engine)
    * EMF (Eclipse Modeling Framework)
    * Xpand
    * Xtend
    * XML Editors and Tools (required only for the beautifier)
  4. Finish
  5. Wait until all components have been downloaded together with their dependencies
  6. Accept the licences to start the actual installation
  7. A dialog pops up suggesting to restart, answer with _Yes_

## Checkout project files
### Generator project
  1. Open git perspective _Help > Open Perspective ... > Git Repository Exploring ..._
  2. If you have write access
    * Click on the fourth button in the view: _Clone a Git Repository and add the clone to this view_
      * URI: _ssh://git@github.com/Guite/MostGenerator.git_
      * Protocol: _ssh_
      * User: _git_, no password
  2. If you do not have write access
    * Create a fork
    * Clone your fork
  3. Enter user and password in the popup being displayed
  4. Ensure that _master_ is selected and click on _Continue_
  5. Choose a local directory for storing the repository and click on _Finish_
  6. Wait until the repository has been cloned
  7. Right click on the cloned repository and select _Import Projects..._
  8. Select _Import Existing Projects_ and expand the _Working Directory_ entry
  9. Select the _bundles_ subfolder and proceed to the next step
  10. Select desired projects
    * If you do not need the beautifier (recommended)
      - import only _org.zikula.modulestudio.generator_
    * If you do need the beautifier
      - import all projects within _bundles_

### Meta model project
  * Git URI: _ssh://git@github.com/Guite/MostMetamodel.git_
  * Import the _de.guite.modulestudio.metamodel_ bundle from the _metamodel_ subfolder

### If you do not need the beautifier (recommended)
  * Remove /org.zikula.modulestudio.generator/src/org/zikula/modulestudio/generator/application/ModuleStudioBeautifier.java
  * Remove /org.zikula.modulestudio.generator/src/org/zikula/modulestudio/generator/output/PhpBeautifier.java

### If you need the beautifier
  * Import all projects from the _tools/beautifier_ subfolder

## Generate meta classes from meta model
  1. Navigate to _de.guite.modulestudio.metamodel/model_ in your Eclipse project explorer
  2. Open the _modulestudio.genmodel_ file
  3. Expand the first tree node, right-click the second one and choose _Generate All_

## Test run a generator workflow
  1. In org.zikula.modulestudio.generator/src/workflow/msWorkflow.mwe there is a property called _doValidation_ set to _false_. You should set it to _true_ to ensure that your model gets validated properly. The _false_ setting is only important for releases, as the validation is done inside the editors when working with MOST.
  2. Configure your model in org.zikula.modulestudio.generator/src/workflow/msManualTesting.mwe
  3. Start the generator by right-clicking this workflow file and choosing _Run As ... > MWE Workflow_.

