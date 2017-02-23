Currently, Fex is not available as a package and can only be used directly:

```
git clone https://github.com/tudinfse/fex.git
```

Fex was mainly tested inside a predefined Docker container (see Dockerfile) and it is recommended to do all experiments in it.
For that, build the corresponding image:

```
make
```

To run a container:

```sh
make run
```

Note that running a container will create and mount a `data` directory in your current dir. 

To enter an already existing container:

```sh
make run
```