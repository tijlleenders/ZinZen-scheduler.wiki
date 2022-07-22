## Intro  
The task_generator formats the input so the task_placer can focus on scheduling.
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

## Test cases for the task_generator

### Simple test case three goals
\>>date<< is the current date of the day the test is run.  
**Input:** 
```
{
  goalId: 1,
  title : "shopping",  
  duration: 1,
  start: >>date<< 10:00 (ISO 8601),  
  deadline: >>date<< 13:00 (ISO 8601)
},   
{
  goalId: 2,  
  title: "dentist",  
  duration: 1,  
  start: >>date<< 10:00 (ISO 8601),
  deadline: >> date<< 11:00 (ISO 8601)  
},
{  
  goalId: 3,
  title : "exercise",  
  duration: 1,
  start: >>date<< 10:00 (ISO 8601),  
  deadline: >>date<< 18:00 (ISO 8601)
}  
```
The expected result after the task_generator, and before the task_placer would be this:

```
 tasks: Vec<Task> = vec![
  Task { id: 1, goal_id: 1, duration_to_schedule: 1, duration_scheduled: 0, task_status: TaskStatus::Unscheduled },
  Task { id: 2, goal_id: 2, duration_to_schedule: 1, duration_scheduled: 0, task_status: TaskStatus::Unscheduled },
  Task { id: 3, goal_id: 3, duration_to_schedule: 1, duration_scheduled: 0, task_status: TaskStatus::Unscheduled },
];
 slots: Vec<Slot> = vec![
  Slot { task_id: 1, begin: 10, end: 13 },
  Slot { task_id: 2, begin: 10, end: 11 },
  Slot { task_id: 3, begin: 10, end: 18 },
];
```
I would consider adding flexibility as an Option to the Task struct, as it is used heavily.
The flexibility would be 3, 1 and 8 respectively. But the flexibility will only be calculated by the task_placer. In the task_generator output the flexibility would be hardcoded to None to signal it still needs to be calculated.

This is a relatively simple case.
A Goal can have zero, one or many Tasks.
A Task can have zero, one or many Slots.