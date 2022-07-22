## Intro  
The task_placer focusses on scheduling. 
  
It takes a flat list of tasks with 0-* corresponding time-constrained slots.  
For each tasks it decides which of the possible positions within the corresponding slots is best.  
The task_placer optimizes for the minimum amount of IMPOSSIBLE tasks.

### Assumptions:
- Tasks are placed (scheduled) as one contiguous block; an 8h task can't be split into 2h today and 6h tomorrow.
- Tasks don't have dependencies on each other - so the WAITING status is not *yet* used.


### Concepts:  
Flexibility: the number of ways the total duration of a task can be placed *as one piece* onto the slots available/defined by the constraints for that task (taken care of by the task_generator).  
For a goal "walk 1h today" the task_generator will create a timeline of 24h, so the task initially has a flexibility of 24 positions.  
A goal "walk 6h today" has a flexibility of 24-6+1 = 19, so 19 positions.


Steps:  
- Start: Calculate freedom for each UNSCHEDULED task
- Find first UNSCHEDULED task with freedom of 0
  - Mark task as IMPOSSIBLE
  - Remove slots corresponding to this task
- Find first UNSCHEDULED tasks with freedom of 1
  - Mark task as SCHEDULED
  - Remove the parts of slots from other tasks that overlap with scheduled slot
- Find the UNSCHEDULED task with highest freedom of all tasks (if multiple tasks with same highest number then no preference)
  - For each freedom position, calculate how many other tasks have slots that (partly) overlap
  - Schedule task on freedom position with lowest overlap number
  - Remove that freedom position from all other tasks' slots
  - Mark task as SCHEDULED
- Repeat from start if UNSCHEDULED tasks left


## Inputs
- max_time_units: usize
- Vector of Rust structs of type Task
- Vector of Rust structs of type Slot


## Outputs
- Vector of Rust structs of type Task (with only statusses SCHEDULED or IMPOSSIBLE)
- Vector of Rust structs of type Slot