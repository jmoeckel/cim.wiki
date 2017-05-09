In this section, we shortly discuss one possibility to visualize results. As mentioned here, it is possible to look into the console output - but of course, this is not what we want to do permanently. 

# Plugin Test Results Analyzer
This is only one plugin among many other to visualize the results of a job. Take a look at official plugin site, before you follow the next steps - just in case, that you do not think, that this plugin is the right one for your purposes. 

## Installing
Go to the `Manage Jenkins` view an open the `Manage Plugins` menu. Choose the tab `Available` and search for `test-results-analyzer`. Install the plugin (no restart necessary).

## Enabling
In order to use this plugin, we have to use the `Publish junit results` feature of Jenkins. To do so, go to the `Configure` view of this job. Scroll down to the `Post-build Actions` section and choose `Publish JUnit test result report` from the dropdown menu. For `Test report XMLs` we use `test-reports/*.xml`. This path is given by the python script `test_modelica_library.py`, which is executed with every build. 

![](./images/visualize_postbuild.jpg)

## Usage
Go to the jobs dashboard. A new view-option has been added by the `Test Results Analyzer` plugin. In this view, we have the possibility to configure this plugin by clicking `Options`. Here, you can choose different diagrams for your test results. This surely looks nice, but the main feature of this plugin is a table, which visualizes passes and fails per model - which gives you a much better overview of the quality of your library than the main information that the overall build has failed. This plugin also displays results of previous builds, such that it is possible to get information about the development progress. 

![](./images/visualize_results.jpg)

> Note, that the `N/A` for builds 4,5 and 6 are due to the fact, that these builds have been executed, before the `Publish Junit test result report' feature has been enabled.

> Note, that this plugin only visualize data, that exist in the jobs workspace (as .xml files) - provided by the python script. Therefore, it is possible to skip this plugin and just use any other tool that is capable of interpreting .xml structures. 