# Installation

* download the latest version of Jenkins from [https://jenkins.io/](https://jenkins.io/). Use the 'LTS Release' option and download it as a ``.war`` file
* open a command prompt and navigate to the location, where the file has been stored. Usually this would be ``C:\Users\[user]\Downloads``
* start the installation with: ``java -jar jenkins.war`` 
![command line](./images/instal_start_installation.jpg)
* if successful, the finished installation process would look like this 
![command line](./images/instal_finished_installation.jpg)
* open a browser of your choice and go to "localhost:8080". This will open the initial Jenkins view.[images/instal_jenkins_initial_view.jpg]
* Jenkins requests an initial password. This has been generated during the initial process. Either go through the command prompt and look for the corresponding line or copy it from the file, which is mentioned. 
* after the password has been verified, Jenkins wants to know, which set of plugins you want to install. You can choose between a predefined setting or make choices by your own. Chosen packages will be installed right away, so be sure to have a working internet connection. 
![](./images/instal_choosing_packages.jpg)
* finally, you are requested to create an administrator.
![](./images/instal_create_admin.jpg)
* after that - your are done and Jenkins will tell you so. Now, you can hit the button ``Start using Jenkins`` and will be forwarded to the main view of Jenkins. 
![](./images/instal_jenkins_mainview.jpg)

# Mandatory Settings

Jenkins offers many many different settings. You should invest some time, to take a look around in order to get an idea of the possibilities. Given the purpose of this tutorial, we will only concentrate on settings, which are mandatory for us. Besides that, feel free to adapt Jenkins to your own purposes. 

## Jenkins as a Windows Service

At the moment, Jenkins must be restarted each time the host is restarted. In order to skip this kind of annoying step, you could register Jenkins as a Windows Service. If you want to do so, you just have to go to `Windows as a Service` in the `Manage Jenkins` view. Perform the installation. You will need administrator access rights. After finishing, you will be requested to restart Jenkins.
![](./images/instal_jenkins_windows_as_a_service.jpg)

> Note: If your command prompt is still open, you should now see that the original Jenkins process has been terminated.[images/instal_closed_process]

If you dont want to do so, Jenkins can be started manually. In order to so, go to Jenkins installation directory, open a command window and execute following line:
```` 
jenkins.exe start
````

To stop jenkins, just use:
````
jenkins.exe stop
````
## Git in Jenkins
In order to use Jenkins for our git repositories, we have to set-up git within Jenkins. To do so, go to ``Manage Jenkins -> Global Tool Configuration``.
![](./images/instal_global_tool.jpg)

Here, you have the possibility to include several tools into Jenkins. Git is only one of them. If you had chosen the predefined set of packages during the installation, the Jenkins-Git plugin has already set a path to the git executable - just by assuming, that it will be simply ``git.exe``. So maybe you want to adapt this. 
![](./images/instal_global_tool2.jpg)

## Plugins 
We have already told Jenkins to use some plugins during the installation process. But there are many more, and a lot of them are quite useful. 

Go to ``Manage Jenkins -> Manage Plugins`` and choose ``Available``. 
![](./images/instal_manage_plugins.jpg) 
![](./images/instal_manage_plugins2.jpg)

This will display all available (free) plugins for Jenkins. Again - depending on your purposes, you should spend some time here, especially given that the internal search machine is not very user-friendly. For a start, we will use only one plugin - a python interpreter:

### ShiningPanda Pugin
There are several Python-Plugins for Jenkins. This one will let you use virtualenv. Use the filter in the upper right corner to single out the ShiningPanda Plugin. Enable the checkbox and install this plugin with the option of restarting Jenkins. ![](./images/instal_shining_panda.jpg)

After installing, switch to ``Manage Jenkins -> Global Tool Configuration``. 
![](./images/instal_global_tool3.jpg)

Here you can set up different python environments. For this tutorial, we have applied a Python 2.7 and a Python 3.5 environment and named them accordingly. 
![](./images/instal_python_env.jpg)

Ok, so far we have installed Jenkins and did some basic configurations. This will do for this chapter. Next big step is to set-up our first actual job.





