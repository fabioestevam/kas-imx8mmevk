KAS configuration for the i.MX8MM EVK
=====================================

This repository provides KAS configuration for the i.MX8MM EVK platform.

# Building OE image
-------------------

The [KAS](https://github.com/siemens/kas) tool downloads select OE layers, emits
matching bblayers.conf and local.conf, sets up required OE build variables and
even executes the build. The tool also provides menu-based build configuration.

A good starting point for setting up the build using KAS is the KAS documentation,
namely [Introduction](https://kas.readthedocs.io/en/latest/intro.html),
[User Guide](https://kas.readthedocs.io/en/latest/userguide.html),
[Command line usage](https://kas.readthedocs.io/en/latest/command-line.html) and
[Environment variables](https://kas.readthedocs.io/en/latest/command-line.html#environment-variables).

First, install KAS to current user local bin directory:

```
$ pip3 install kas
```

Second, clone this metalayer git repository into a location accessible to the build system.

```
$ git clone https://github.com/fabioestevam/kas-imx8mmevk.git -b scarthgap
```

Build the image:

```
$ cd kas-imx8mmevk/
$ kas build imx8mmevk-image.yml
```

The generated image is located at  `build/tmp/deploy/images/imx8mmevk/imx8mmevk-image-demo-imx8mmevk.wic.gz`.
