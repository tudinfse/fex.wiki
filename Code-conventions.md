## Makefiles

### Flags

All the standard variables (e.g., `CFLAGS`, `CXXFLAGS`, etc.) and the following:

* `CCFLAGS`: flags used in both CC and CXX (can be expanded back into `CFLAGS` and `CCFLAGS` with `$(eval $(call expand-ccflags))`)
*  

### Directories

* `PROJ_ROOT`: project root directory
* `BUILD_ROOT`: root directory for all builds
* `BUILD_PATH`: build directory for the current application
* `BIN_PATH`: directory for various installations (e.g., compilers, case studies, etc.)

### Configuration

* `BUILD_TYPE`: current build type, e.g., `gcc_native`

