The ZinZen-scheduler repo is the backend for [the ZinZen&reg; app](https://github.com/tijlleenders/ZinZen).  
It is written in Rust and compiled to webassembly so it can be run in the user's browser as an EcmaScript module.

The scheduler is made up of two parts:
- [task_generator](https://github.com/tijlleenders/ZinZen-scheduler/wiki/task_generator)
- [task_placer](https://github.com/tijlleenders/ZinZen-scheduler/wiki/task_placer)

It is stateless.
This means any mutation in the frontend goals results in a new `Calender`, which will replace/delete the previous Calender (if any is stored by the frontend).  The scheduler itself does not store any data.    
Undo/redo might someday be implemented at the level of editing goals... but that's far away at the moment.