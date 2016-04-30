### Preparation

Before attempting to repair a particular PHP bug within the repository, you must execute its `prepare.sh` script. This script will unpack the PHP source files to that directory, before executing `configure`, so that candidate patches are ready to be compiled on the target machine.

### Compilation

For now, patches are compiled using the `compile.pl` script, which accepts a single parameter, specifying the path to the executable in the candidate's directory.

### Test Harness

```
./test.sh candidate/php p1
```