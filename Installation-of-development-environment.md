This page describes how developers of this project can setup their Eclipse IDE accordingly.

## Eclipse distribution
  1. Go to the [Eclipse downloads](http://www.eclipse.org/downloads/) page
  2. Download the latest _Eclipse Standard 4.6_ (Neon) package for your platform (**Classic SDK**)
  3. Unpack the archive into your favourite directory
  4. Start the eclipse executable inside this folder
  5. Choose a workspace directory and check _remember this_ to avoid the same question next time

## Add required features from Eclipse update sites
### Neon Update site
  1. _Help > Install New Software..._
  2. Select site: _Neon - http://download.eclipse.org/releases/neon_
  3. Select the following features:
    * EGit (git support)
    * MWE2 (Modeling Workflow Engine 2)
    * EMF (Eclipse Modeling Framework)
    * Xtend 2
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
  9. Select desired projects: import only _org.zikula.modulestudio.generator_

### Meta model project
  * Git URI: _ssh://git@github.com/Guite/MostTextual.git_
  * Import the _de.guite.modulestudio.mostdsl_ bundle

## Generate meta classes from meta model
  1. Navigate to _de.guite.modulestudio.mostdsl/src_ in your Eclipse project explorer
  2. Right-click the _GenerateMetaModel.mwe2_ file and select _Run as -> MWE2 Workflow_
  3. Right-click the _GenerateMostDsl.mwe2_ file and select _Run as -> MWE2 Workflow_

## Test run a generator workflow
  1. In org.zikula.modulestudio.generator/src/org/zikula/modulestudio/generator/workflow/ there are several workflows for different use cases.
  2. The workflow _msManualTesting.mwe2_ is intended for manual executions. Edit this file and let it point to your model file.
  3. Start the generator by right-clicking this workflow file and choosing _Run As ... > MWE2 Workflow_.

