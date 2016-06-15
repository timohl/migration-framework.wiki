# Building
The build command for the migration-framework is the usual `mkdir build && cd build && cmake .. && make`.
In order to use a custom version of libvirt, the cmake variables LibVirt_INCLUDE_DIR and LibVirt_LIBRARY may be used to determine libvirt location.
Here is an example of calling cmake from within the build directory with a custom libvirt path.
`cmake -DLibVirt_INCLUDE_DIR=/opt/libvirt-1.3.5/include -DLibVirt_LIBRARY=/opt/libvirt-1.3.5/lib/libvirt.so ..`

# Requirements
The migration-framework gets its dependencies automatically.
However, a version of gcc that supports C++11 regex is required (>=gcc 4.9).
