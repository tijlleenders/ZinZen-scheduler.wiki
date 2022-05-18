## Intro  
The preprocessor formats the input so the core-processor can focus on scheduling.
It takes the goal-tree defined in the UI and turns it into a flat list of tasks with 0-* corresponding time-constrained slots.  

There are two steps:
- [Repetition](https://github.com/tijlleenders/ZinZen-scheduler/wiki/repetition-example): Splitting a goal into multiple tasks if it includes a repetition
- [Filler](https://github.com/tijlleenders/ZinZen-scheduler/wiki/filler-example): Add filler tasks when a goal's sub-goals don't 'fill up' the goal duration
  
## Assumptions  
We need to make a few assumptions to simplify implementation. These will be gradually removed.  
- All durations are in hours. No need for a unit specifier.  
- The only repetition is "daily"  

## Inputs
- start date of calendar to calculate
- finish date of calendar to calculate
- timezone for the calendar to calculate
- all goals in goal repository
  Each goal is a Javascript/Typescript object with the following fields
  - id: string / goalId
  - title: string / title
  - duration: int / duration
  - repetition: string / repetition (optional)
  - start: datetime ISO 8601 / start (optional; will default to start of today)
  - deadline: datetime ISO 8601 / deadline (optional; will default to end of calendar)
  - preferred_time: time / preferredTime (optional)
- all relationships in relationship repository
  Each relationship is a Javascript/Typescript object with the following fields:
  - parent: string / goalId
  - child: string / goalId
  - type: string / relationshipType

## Outputs
- Vector of Rust structs of type Task.
- Vector of Rust structs of type Slot

Each Task has the following properties:  
- task_id: usize
- duration_to_schedule: usize
- duration_scheduled: usize
- task_status: TaskStatus (enum UNSCHEDULED, SCHEDULED, IMPOSSIBLE, WAITING)
- goal_id: String

Each Slot has the following properties:  
- task_id: usize
- begin: usize
- end: usize