# Introduction
This is the migrated and upgraded version of the [PORUA ESB](https://github.com/anupamgogoi0907/porua-docs/wiki). The complete runtime has been migrated to Go Lang.

# Design Decisiones
The **Sonic ESB** utilizes **Go Channels** to facilitate communication between different components, such as sources and processors, involved in the integration application.

Upon the creation of the integration application, a context known as the **Sonic Context** is established. This context encompasses all the pertinent information, both initial and updated, required for each **component** (source, processor) to autonomously process data and make decisions based on the processed information.

The operational concept can be likened to a standard football match. In this analogy, the Sonic Context serves as the ball, and the components of the Sonic ESB act as the players. Similar to how players pass the ball to one another with individual control over its handling, each Sonic Context is passed among all participating components in the application.

![High Level Design](https://github.com/cloudintegrator/go-sonic-doc/blob/main/sonic-esb.jpeg)
 
