# MoonLight  [![Build Status](https://github.com/MoonLightSuite/MoonLight/actions/workflows/build.yml/badge.svg)](https://github.com/MoonLightSuite/MoonLight/actions/workflows/build.yml) [![codecov](https://codecov.io/gh/MoonLightSuite/MoonLight/branch/master/graph/badge.svg)](https://codecov.io/gh/MoonLightSuite/MoonLight)

MoonLight is a lightweight Java tool for monitoring temporal, spatial, and spatio-temporal properties of distributed complex systems, such as *Cyber-Physical Systems* and *Collective Adaptive Systems*.

It supports the specification of properties written with the *Reach and Escape Logic* ([STREL](https://dl.acm.org/citation.cfm?id=3127050)). STREL is a linear-time temporal logic, in particular, it extends the *Signal Temporal Logic*
 ([STL](https://link.springer.com/chapter/10.1007/978-3-642-15297-9_9)) with a number of spatial operators that permit to described complex spatial behaviors as being surround, reaching target locations, and escaping from specific regions.
 
MoonLight is implemented in Java, where it can be added as a [dependency](https://github.com/MoonLightSuite/MoonLight/wiki/Java-dependency), but it features also a  [MATLAB](https://github.com/MoonLightSuite/MoonLight/wiki/Matlab) interface (:warning: legacy) that allows the monitoring of spatio-temporal signals generated within the MATLAB framework. A **new** [Python](https://github.com/MoonLightSuite/MoonLight/wiki/Python) Interface is also available.

## Getting Started (python-only)
If you plan to only use Moonlight via python, refer to [Python > Pip Package](https://github.com/MoonLightSuite/MoonLight/wiki/Python#pip-package).

## Getting Started 
First, you need to clone our repository

`$ git clone https://github.com/MoonLightSuite/MoonLight.git`

or download it ([link](https://github.com/MoonLightSuite/MoonLight/archive/master.zip)).
 
To generate the executable for Python or MATLAB, you need to compile it by executing the following Gradle tasks in the console

`$ ./gradlew clean` \
`$ ./gradlew release`

This tasks will generate a folder, named __distribution__, which contains three folders: 
- _java:_ it contains the moonlight.jar 
- _matlab:_ it contains all the necessary files to execute MoonLight from MATLAB and some examples
- _python:_ it contains all the necessary files to execute MoonLight from Python and some examples

🛑 ![Please, consider that every time you execute these tasks, the distribution folder will be replaced with a new one. 
](https://img.shields.io/badge/Caution-Every%20time%20you%20execute%20these%20tasks%2C%20the%20distribution%20folder%20is%20replaced!-orange)

For more information visit the dedicated sections:
- [MATLAB](https://github.com/MoonLightSuite/MoonLight/wiki/Matlab) (:warning: legacy)
- [Python](https://github.com/MoonLightSuite/MoonLight/wiki/Python) (:white_check_mark: recommended)


