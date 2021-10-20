Because Gephi is built on top of the Netbeans Platform, all development needs to take place in Netbeans IDE, which fully integrates all tools for Netbeans Platform developers.

## Introduction

### Netbeans Platform

The NetBeans Platform is a generic framework for Swing applications. It provides the "plumbing" that, before, every developer had to write themselves—saving state, connecting actions to menu items, toolbar items and keyboard shortcuts; window management, and so on.
* [Description](https://netbeans.apache.org/kb/docs/platform/)
* [Netbeans API Index](https://bits.netbeans.org/dev/javadoc/)
* [FAQ](https://netbeans.apache.org/wiki/DevFaqIndex.asciidoc)

### Gephi Architecture

Gephi software architecture is modular and therefore each feature is split into modules. Modules depend on each other, and Gephi modules can either depend on other Gephi modules or Netbeans Platform modules. Plugins developers simply create new modules that contains their code, add dependencies to Gephi modules, and distribute their plugins by creating an NBM package. See Gephi APIs documentation to learn more about the API plugins that can be used by modules.

* [Gephi APIs documentation](http://gephi.org/docs/api)

![image](https://cloud.githubusercontent.com/assets/177962/5606309/e7360250-9429-11e4-9085-d948267a3f7d.png)

## Building Gephi

### Requirements

* Java JDK 11 or later
* Apache Maven version 3.2.2 or later

### Checkout and Build the sources

Navigate to the desired directory you wish to place the project via terminal, then clone the repository:

```
>> git clone https://github.com/gephi/gephi
>> cd gephi 
```

Gephi uses Maven for building. Each module has its `POM.xml` file and there is a `gephi-parent` POM file that lists all the modules required to build. 

Run this command to build all modules. Note that this process could take some time.

```
>> mvn clean install
```

### Run it

Once built, Gephi can be run from the `modules/application` folder using a special Maven goal:

**Mac/Linux:**  

```
>> cd modules/application
>> mvn nbm:cluster-app nbm:run-platform
``` 

**Windows:**  

```
>> cd modules\application
>> mvn nbm:cluster-app nbm:run-platform
``` 


## Building Gephi in NetBeans

[Apache Netbeans](https://netbeans.apache.org/) is the default IDE to develop Gephi as it natively integrates with the Netbeans Platform. Loading the project is straightforward.

From here, click **File > Open Project** in the Netbeans menu and navigate to the Gephi file folder. Click it, then click **Open Project**. Ensure the checkbox "Open Required Projects" is not selected. Once this is done, you will be able to work with/edit Gephi files in Netbeans.  
 
![Opening Gephi](https://cloud.githubusercontent.com/assets/9119746/13826907/3ab65812-eb90-11e5-911d-34d18b7ab7a4.png)

To run Gephi with changes, select **Run > Clean and Build** from the Netbeans menu. Next, in the **Projects** tab of the file navigator, select **Gephi > Modules > gephi-app nbm-application** and select **Run > Project** from the Netbeans menu. 

![Build/Run Gephi](https://cloud.githubusercontent.com/assets/9119746/13826906/3ab50a3e-eb90-11e5-8c95-b49399ea15da.png)

## Troubleshooting

### Build error: Cannot compile against a module

> C:\Program Files (x86)\NetBeans 6.8\harness\build.xml:165: Cannot compile against a module: C:\Program Files (x86)\NetBeans 6.8\platform11\lib\org-openide-util.jar because of dependency: org.openide.util > 7.31.2.1
BUILD FAILED (total time: 23 seconds)

Netbeans has not been correctly updated because updates were not run with **Administrator Privileges**. Reinstall Netbeans and perform updates again to fix this issue.

### No dependent module org.netbeans.libs.junit4

The JUnit plugin need to be installed in Netbeans. Go to Tools > Plugins and install **JUnit plugin**.

Since Netbeans 7.0, the JUnit module is not installed by default, but available as a Plugin. Netbeans will propose to install the JUnit either during installation or when opening the Gephi project.
