# Introduction
This is the migrated and upgraded version of the [PORUA ESB](https://github.com/anupamgogoi0907/porua-docs/wiki). The complete runtime has been migrated to Go Lang.

# Design Decisiones
The **Sonic ESB** makes use of **Go Channels** for communications among the various components (Source and processor) that take part in the **integration** application.

A context (**Sonic Context**) is created when the integration application is created. The context contains all the information (initial and updated) necessary for any component (source, processor) to process individually and independently and make decisions on the processed data.

![High Level Design](https://github.com/cloudintegrator/go-sonic-doc/blob/main/sonic-esb.jpeg)
 