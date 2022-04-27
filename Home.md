The ZinZen-scheduler repo is the backend for [the ZinZen app](https://github.com/tijlleenders/ZinZen).  
It is written in Rust and compiled to webassembly so it can be run in the user's browser as an EcmaScript module.

The scheduler is made up of two parts:
- [Preprocessor](https://github.com/tijlleenders/ZinZen-scheduler/wiki/preprocessor)
- [Core scheduler](https://github.com/tijlleenders/ZinZen-scheduler/wiki/Core-scheduler)

It is stateless.
This means any mutatuion results in a new `Calender`, the older calender is pushed unto a stack. This allows for Undo/Redo functionality, snapshots and program state serialization.