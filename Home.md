# MoonLight  [![Build Status](https://api.travis-ci.org/MoonLightSuite/MoonLight.svg?branch=master)](https://travis-ci.org/github/MoonLightSuite/MoonLight) [![codecov](https://codecov.io/gh/MoonLightSuite/MoonLight/branch/master/graph/badge.svg)](https://codecov.io/gh/MoonLightSuite/MoonLight)
MoonLight is a light-weight Java-tool for monitoring temporal, spatial and spatio-temporal properties of distributed complex systems, as *Cyber-Physical Systems* and *Collective Adaptive Systems*.

It supports the specification of properties written with the *Reach and Escape Logic* ([STREL](https://dl.acm.org/citation.cfm?id=3127050)). STREL is a linear-time temporal logic, in particular, it extends the *Signal Temporal Logic*
 ([STL](https://link.springer.com/chapter/10.1007/978-3-642-15297-9_9)) with a number of spatial operators that permit to described complex spatial behaviors as being surround, reaching target locations, and escaping from specific regions.
 
MoonLightis implemented in Java, but it features also a  [MATLAB](https://github.com/MoonLightSuite/MoonLight/wiki/Matlab) interface that allows the monitoring of spatio-temporal signals generated within the MATLAB framework. A [Python](https://github.com/MoonLightSuite/MoonLight/wiki/Python) Interface is under development.

## Getting Started 
First, you need to download JAVA (version 8) and set the environmental variable

`JAVA_HOME= path to JAVA home directory`

Then you need to get or generate the executable for Python or MATLAB. 

First, you need to clone our repository

`$ git clone https://github.com/MoonLightSuite/MoonLight.git`

or download it ([link](https://github.com/MoonLightSuite/MoonLight/archive/master.zip)).
 
Then you need to compile it by executing the following Gradle tasks in the console

`$ ./gradlew clean` \
`$ ./gradlew distribution`\
`$ ./gradlew release`

This tasks will generate a folder, named __distribution__, which contains three folders: 
- _java:_ it contains the moonlight.jar 
- _matlab:_ it contains all the necessary files to execute MoonLight from MATLAB and some examples
- _python:_ it contains all the necessary files to execute MoonLight from Python and some examples

Please, consider that every time you will execute these tasks, the distribution folder will be replaced with a new one. 

For more information visit the dedicated sections:
- [MATLAB](https://github.com/MoonLightSuite/MoonLight/wiki/Matlab) 
- [Python](https://github.com/MoonLightSuite/MoonLight/wiki/Python) (under development)


