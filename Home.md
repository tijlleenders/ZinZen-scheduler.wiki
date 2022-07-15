The ZinZen-scheduler repo is the backend for [the ZinZen&reg; app](https://github.com/tijlleenders/ZinZen).  
It is written in Rust and compiled to webassembly so it can be run in the user's browser as an EcmaScript module.

The scheduler is made up of two parts:
- [Preprocessor](https://github.com/tijlleenders/ZinZen-scheduler/wiki/preprocessor)
- [Core](https://github.com/tijlleenders/ZinZen-scheduler/wiki/Core-scheduler)

It is stateless.
This means any mutation results in a new `Calender`, which will replace/delete the previous Calender (if any is stored by the frontend).  The scheduler itself does not store any data.    
Undo/redo might someday be implemented at the level of editing goals... but that's far away at the moment.