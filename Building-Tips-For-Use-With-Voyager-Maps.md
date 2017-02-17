Some building tips:

Use Qt 5.7
Install nodejs and cmake.
Go ahead and install Ubuntu's libqtbase (with apt-get) to make sure you you have all the cmake files necessary for building.

In mapbox-gl-native/mason_packages/headers/geojsonvt/6.1.3/include copy the subdirectory mapbox to /usr/include

In the cmake directory edit core.cmake and add the following flags to target_compile_options:  
-Wno-misleading-indentation
-Wno-terminate



