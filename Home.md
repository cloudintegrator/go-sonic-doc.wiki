# Introduction
This is the migrated and upgraded version of the [PORUA ESB](https://github.com/anupamgogoi0907/porua-docs/wiki). The complete runtime has been migrated to Go Lang.

# Design Decisiones
The **Sonic ESB** makes use of **Go Channels** for communications among the various components (Source and processor) that take part in the **integration** application.

A context, (**Sonic Context**) is created when the integration application is created. The context contains all the information (initial and updated) necessary for any component (source, processor) to process individually and independently and make decisions on the processed data.

![High Level Design](https://github.com/cloudintegrator/go-sonic-doc/blob/main/sonic-esb.jpeg)
 
The working principle can be referred to as a typical football match. The ball in football is the Sonic Context and the players are the components of the Sonic ESB. The players pass the ball to each other and each player has complete control of the ball (what to do with it). In the same way, each the Sonic Context is passed to all involved components in the application