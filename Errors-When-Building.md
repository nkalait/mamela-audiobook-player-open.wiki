In case you come accross errors when trying to build

### ... build constraints exclude all Go files in ...
* Check to make sure that cgo is enabled
  * To check use the command `go env CGO_ENABLED` which should output 1
  * It can be enable through the `go env -w CGO_ENABLED=1` command


### cannot find -lXxf86vm: No such file or directory
* Install libxxf86vm-dev: `sudo apt install libxxf86vm-dev`