This is the start of a brain dump to help give collaborators some guidance and direction for implementation. At the moment, it will mainly consist of consolidating information from some conversations in Caster issues and the Gitter channel into one place for easier reading.

## Problem/Solution Statement

[Caster](https://github.com/synkarius/caster) and other Natlink/Dragonfly applications run as non-elevated processes. As Caster is primarily designed for use by software developers, many of the programs we use need to run with elevated permissions ("Run As Administrator"), which means that Caster can't interact with them.

The goal of this project is to create a helper application that can run in the background as an elevated process to act as an intermediary. It would accept commands from Caster or other Dragonfly apps, through a messaging API, and translate those commands into mouse and keyboard inputs which are then sent to the target application.

## High-Level Design

(In work)
