# MoonLight
MoonLight is a light-weight Java-tool for monitoring temporal, spatial and spatio-temporal properties of distributed complex systems, as *Cyber-Physical Systems* and *Collective Adaptive Systems*.

It supports the specification of properties written with the *Reach and Escape Logic* ([STREL](https://dl.acm.org/citation.cfm?id=3127050)). STREL is a linear time temporal logic, in particular, it extends the *Signal Temporal Logic*
 ([STL](https://link.springer.com/chapter/10.1007/978-3-642-15297-9_9)) with a number of spatial operators that permit to described complex spatial behaviors as beeing surround, reaching  target locations and escaping from specific regions. 
([more details]())
<!-- The monitoring procedure is done with respect a single spatio-temporal trajecotry. Given a spatial configuration, a trajectory and a property the tool returns a spatio-temporal signal that describes the satisfaction of the property in each location and at each time.
The tool supports two types of semantics (satisfaction), the Boolean and the quantitative semantics.
Choosing the Boolean semantics the tool returns a Boolean satisfaction signal, that tells at each time in each location if the trajectory satisfies or not the property, choosing instead the Quantitative semantics the tool returns a real-value signal that corresponds to the value of satisfaction of the property.
-->
## Wrappers
We have defined two wrappers around the Java MoonLight implementation, one for [MATLAB](https://github.com/MoonLightSuite/MoonLight/wiki/Matlab) and one for [Python](https://github.com/MoonLightSuite/MoonLight/wiki/Python) which is currently under development. Please consider the dedicated sections for more details.
## Getting Started 
First, you need to download JAVA (version 8) and set the environmental variable

`JAVA_HOME= path to JAVA home directory`

Then you need to get or generate the executable for Python or MATLAB. 

First, you need to clone our repository

`$ git clone https://github.com/MoonLightSuite/MoonLight.git`

or download it ([link](https://github.com/MoonLightSuite/MoonLight/archive/master.zip)).
 
Then you need to compile it by executing the following Gradle tasks in the console

`$ ./gradlew clean` \
`$ ./gradlew distribute`\
`$ ./gradlew release`

This tasks will generate a folder named __distribution__ which contains three folders: 
- _java:_ it contains the moonlight.jar 
- _matlab:_ it contains all the necessary files to execute MoonLight form MATLAB and some examples
- _python:_ it contains all the necessary files to execute MoonLight form Python and some examples

consider that every time you execute these tasks the distribution folder is replaced with a new one. 

Please, for more information visit the dedicated sections
- [MATLAB](https://github.com/MoonLightSuite/MoonLight/wiki/Matlab) 
- [Python](https://github.com/MoonLightSuite/MoonLight/wiki/Python) (under development)


