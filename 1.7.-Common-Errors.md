## Missing Database ##
C#

![](http://i.imgur.com/YU2Ye8z.png)

Python

![](http://i.imgur.com/KKkHLpB.png)
 
**Solution:**

You’re SQL might not be turned on or existing. You can check this through services.msc 

![](http://i.imgur.com/RWZ04gk.png)


----------


## Python Tools Not Installed ##

![](http://i.imgur.com/obrMqQl.png)
 
**Solution:**

You can install Python Tools which can be downloaded [HERE](https://microsoft.github.io/PTVS/). Once installed, just relaunch Microsoft Visual Studio.


----------


## The Mappings for the Solution could not be found ##

![](http://i.imgur.com/Fmr0QSl.png)
 
**Solution:**

If you’re getting his type of error on your output after first opening it, just disregard it for now.


----------


## Project File cannot be loaded ##
 
![](http://i.imgur.com/yf4IzQb.png)

**Solution:**

You will need to extract the solution first from the zip file to be able to open the project without problems.


----------


## Error while installing Python.Net through Command Prompt ##
 
![](http://i.imgur.com/JzCgwzj.png)

**Solution:**

This is an error easily remedied by updating your Python PIP. To do so, type the command below on the Scripts directory

    pip install –upgrade pip

Note that there are two dashes (not -, but --)

It should update, then after which you can proceed to installing Python.Net with the command

    pip install pythonnet