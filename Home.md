The ZinZen&reg;-scheduler repo is the backend for [the ZinZen&reg; app](https://github.com/tijlleenders/ZinZen).  
It is written in Rust and compiled to webassembly so it can be run in the user's browser as an EcmaScript module.

The ZinZen&reg;-scheduler is a 'Calendar as a Function'. This means any mutation in the frontend goals results in a new `Calender`, which will replace/delete the previous Calender (if any is stored by the frontend). The scheduler does not remember any data between invocations.

Complete documentation can be found by cloning the repo and running `cargo doc --open`.  
If anything is missing, please file and issue, that's a bug.
