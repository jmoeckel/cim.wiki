This section will guide you through the main steps on creating a simple job within Jenkins. We will start with a very simple job: We want to invoke the internal Dymola function ``checkModel()`` and apply it to each model in our library. 

First part of this section will demonstrate how to set-up such a job. Second part will show, how to actual execute the wanted functionality. 

## Creating
As this will be our first job, the dashboard only contains the possibility to create a new job.  We will follow this suggestion. At first, we have to chose a name for our job and its type. In this case, we chose the name ``dymola_checkModel`` and the type ``Freestyle project``. Other project types offers different types of possibilites and depending on your usecase might be a better choice, but as a start, ``Freestyle project`` provides everything we need for the first simple job. Using the ``OK`` button will actually create the job. 
![](./images/job_enter_name.jpg)

## Configuration
Next, we have to configure the job. Note, that configurations could be adapted later. Here, we will only apply some basic configurations, such that the wanted job should work. 

### General
In the ``General`` tab, enter a short description of what the job should do (not mandatory)
![](./images/job_config_general.jpg)

### Source Code Management
In ``Source Code Management`` choose ``Git`` and enter the webadress of the repository, that contains the to be checked library.
![](./images/job_config_sourcecode.jpg)

### Build Triggers
Here, we configure when the job should be executed. In our example, a nightly build is applied. Note, that by clicking the corresponding question mark, Jenkins provides some help regarding the syntax for the schedule. Several other triggers are possible. 
![](./images/job_config_buildtrigger.jpg)

### Build Environment
Here we just check the ``Add timestamps to the Console Output`` option. 
![](./images/job_config_buildenv.jpg)

### Build
Using the dropdown-menu, we have the possibilities to add one (or more) build steps to our job. Here, we choose to a execute a python script as a batch command. Note, that the paths are relative to the jobs workspace, which is in general ``C:\Users\[Your Name]\.jenkins\workspace\[Your Job]``. The used file ``test_modelica_library.py`` is stored in the ``cim`` repository. Alternatively, we could have chosen a Python interpreter as a build step and include the content of the file ``test_modelica_library.py`` as executable python code. 
![](./images/job_config_build2.jpg)

> Note: The script is only compatible with Python 3.x. Furthermore, it is mandatory to use Dymola 2017 FDI as in previous versions, the internal Dymola-Python interface did not support Python 3.x

> This script does more or less two things: First, it uses the `package.mo` files to sample all different model files. Next, the internal dymola `checkModel()` is applied to each sampled model. Furthermore, this script creates for each model a different test - even though each time the same test is executed (with different input). The purpose of this strategy is to ease the process of evaluating the test results. Finally, all results are written to an .xml file and stored in a folder `test-results`.

### Post-build Actions
Here, we could choose actions, that should be executed, after the build as been finished, e.g. sending a mail notification with results. For the moment, we skip this part and finish the configuration by saving our settings.

## Executing 
After saving the configurations, Jenkins wil return to the dashboard of the job. Now, if we do not want to wait till next morning, we can start our job manually with ``Build Now``. A small ``Build History`` will show up, where from now on, all recent builds will be listed. As our test library contains faulty models, the build will finish with a red ball - which indicates, that something did not work out. Note, that `red` not only indicates, that the job not succedded in terms, that your tests failed, but also when the job itself failed, say in this case, if the file has not been found.  

![](./images/job_build.jpg)

Checking out this build (by clicking the `4`), we can take a look into the console output. Here we see, that our test has indeed found all faulty modelica models, and therefore failed correctly. 
![](./images/job_build_result.jpg)