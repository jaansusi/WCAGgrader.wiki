**ant** - builds project, requires that you copy the plugins from build/plugins to plugins folder  
**sh build-plugin.sh** - builds project and then copies the plugins from build/plugins to plugins folder  
**ant clean** - cleans the build folder only, doesn't clean plugins folder  
**bin/nutchwax import *manifest location*** - runs the nutchWax from root folder. This is required right now because the way access_lint parser is linked to the program since java takes current directory as the root folder and uses dynamic links from there. Specifically, this is required so that access_lint is found. If access_lint is located on the path, then by changing the link in Parser.java, you can launch it from anywhere. 

Note that the randomly generated files are created to current directory so when the program is stopped unexpectedly, the files will not get removed. There might also be issues if there are no writing rights to the working directory.