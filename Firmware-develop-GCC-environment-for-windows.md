* [GNU ARM ToolChain : v4.8 2014q1](#gnu-arm-toolchain)
* [Build Tool : Cygwin](#build-tool) 
* [JAVA JRE : version 8](#java-jre)
* [Eclipse IDE : Eclipse Oxygen CDT](#eclipse-ide) 
* [GNU ARM Eclipse Plugin : Latest releases](#gnu-arm-eclipse-plugin) 

***

## GNU ARM ToolChain
Required to compile ARM architecture.
* #### Downlaod & Install
  * [GNU ARM ToolChain](https://launchpad.net/gcc-arm-embedded/+series) \
We recommend version 4.8 2014 q1 from the above site. Download the file and install or unzip it.
* #### Add environment variables (Optional)
  * `Variable value : (Installation directory)\bin; ` \
If you are wondering how to add Paths to your Eclipse project without adding them as system variables, please see [here](https://gnu-mcu-eclipse.github.io/toolchain/path/).

[More detail](https://gnu-mcu-eclipse.github.io/toolchain/arm/install/)

***

## Build Tool
Use make when compiling and building. \
Therefore, you need to install related files. 
* #### Downlaod & Install
  * [Cygwin](https://www.cygwin.com) \
Download the file from the above URL and install it. \
Please install the “**Base package**” and “**Devel package**”.
* #### Add environment variables
  * `Variable value : (Installation directory)\bin; ` 

***

## JAVA JRE
Install JAVA JRE for Eclipse execution. \
You only need the JRE to run, but you can install the JDK because the JDK contains the JRE.
* #### Downlaod & Install
  * [JAVA JRE](http://www.oracle.com/technetwork/java/javase/downloads/index.html) \
Download the file and install it.
* #### Add environment variables
  * `Variable value : (Installation directory)\bin; ` 

***

## Eclipse IDE

* #### Downlaod & Install
  * [Eclipse IDE for C/C++ Developers](http://www.eclipse.org/downloads/packages/) \
Download the file from the above URL and install or unzip it.

***

## GNU ARM Eclipse Plugin
Eclipse requires a plugin to develop ARM. 

* #### Downlaod & Install
  * You can download the [compressed file](https://github.com/gnu-mcu-eclipse/eclipse-plugins/releases) or use the repository as shown below.
    * Click [Help] - [Install New Software] on the top menu of Eclipse.
    * In the pop-up window, click [Add ... ] Button.
    * Enter the following in the [Add Repository] popup window. \
`Name : GNU ARM Eclipse Plug-ins` \
`Location : http://gnuarmeclipse.sourceforge.net/updates`

[More detail](https://gnu-mcu-eclipse.github.io/plugins/install/)

***

