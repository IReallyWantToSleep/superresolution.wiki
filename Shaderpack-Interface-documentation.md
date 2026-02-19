# About
Almost all temporal upsampling algorithms require motion vector input and a jittered color buffer, but these are difficult to implement in Minecraft. Therefore, we provide an interface for Shaderpack to provide these.

We have reserved a `schema_version` field for the interface, which is used to specify the version of the interface configuration file. Generally, we will not easily remove compatibility with older interface versions, but if it is necessary to remove it, we will notify you in advance.

# Different versions of interface standards

* [Version 1](https://github.com/187J3X1-114514/superresolution/wiki/Shaderpack-Interface-documentation-(Version-1)) (0.8.3-alpha.1 - now)
