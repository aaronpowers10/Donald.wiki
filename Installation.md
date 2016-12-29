# Installation Instructions

These instructions cover how to install Donald.  These instructions assume that you're using Eclipse Neon for Java Developers as your IDE.  We won't cover the installation of Eclipse, but you can find lots of resources on the web for this task if you get stuck.

## Installing the Dependencies

If you've taken a look at the Donald [dependencies](https://aaronpowers10.github.io/Donald/), you'll notice that it depends on Booker and the DOE2 simulation engine, so we'll need to install all of these to work with Donald.  Instructions for installing Booker can be found [here](https://github.com/aaronpowers10/Booker/wiki/Installation).  Instructions for installing the DOE2 engine can be found on the DOE2 [website](http://doe2.com).  After installing Booker and the DOE2 engine, continue with the steps below.

## Getting the Source Code from GitHub

1. Navigate to the Donald GitHub [page](https://github.com/aaronpowers10/Donald).  
2. On the right side of the screen, select the **Clone or download** button and select **Download ZIP**.  
3. Once downloaded, extract the **Donald-master** folder and note where you save the folder.  

## Importing into Eclipse

1. After opening Eclipse, select **File -> Import**.  
2. In the **Import** dialog, expand the **General** folder, select **Existing Projects into Workspace**, and select **Next**.  
3. In the new dialog, select the *Browse* button,navigate to the **Donald-master** folder, and select it.  
4. In the **Projects:** list, make sure that the Donald project is selected and select **Finish**.  

The Donald package is now ready to be used in Eclipse and has full access to the Booker API.

## Other Methods

We only covered one installation method which creates a static copy of the projects on your machine.  Those more familiar with Git may prefer to install as a Git project to keep up with the latest updates.