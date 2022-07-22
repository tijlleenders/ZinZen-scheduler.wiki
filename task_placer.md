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

# Example  

## Inputs
- max_time_units: usize
- Vector of Rust structs of type Task
- Vector of Rust structs of type Slot


## Outputs
- Vector of Rust structs of type Task (with only statusses SCHEDULED or IMPOSSIBLE)
- Vector of Rust structs of type Slot


**Input:**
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
I would consider adding flexibility as an Option to the Task struct, as it is used heavily. The flexibility would be 3, 1 and 8 respectively.

**Expected result:**  

Summary version:  
Goal 1 => One Task with one Slot from 11-12  
Goal 2 => One Task with one Slot from 10-11   
Goal 3 => One Task with one Slot from 13-14  

Detailed version:  
```
pub struct Calendar {
    pub max_time_units: usize,
    pub time_unit_qualifier: String,
    pub tasks: Vec<Task>,  //Will have to discuss which Collection type is best suited
    pub slots: Vec<Slot>,  //Will have to discuss which Collection type is best suited
}
```

Where Vec\<Task> =
```
[  
  {
    task_id: x,
    duration_to_schedule: 0,
    duration_scheduled: 1,
    task_status: TaskStatus::Scheduled,
    goal_id: 1,
  },
  {
    task_id: y,
    duration_to_schedule: 0,
    duration_scheduled: 1,
    task_status: TaskStatus::Scheduled,
    goal_id: 2,
  },
  {
    task_id: z,
    duration_to_schedule: 0,
    duration_scheduled: 1,
    task_status: TaskStatus::Scheduled,
    goal_id: 3,
  },
]
```

and Vec\<Slot> =
```
[  
  {
    task_id: x,
    begin: 11,
    end: 2,
  },
  {
    task_id: y,
    begin: 10,
    end: 11,
  },
  {
    task_id: z,
    begin: 13,
    end: 14,
  },

```

**Explanation of the algorithm in the example:**  
The flexibility will only be calculated when running the task_placer - so after the task_generator - and after everytime a task gets placed.
So when coming out of the task_generator, the flexibilities will all be None.

We then calculate the flexibilities for each Task, giving us 3, 1, and 8.
Since any task with flexibility 1 has no other place to be scheduled, that Task (Task 2) gets scheduled from 10-11.
The other Slots for Task 1 and 3 now get 10-11 removed - since it is taken.

NB: If another Slots starts before 10, and ends after 11, this would result in splitting a Slot into two new Slots.
But in this test case this does not happen as all Tasks start at 10.

Flexibility needs to be recalculated for all remaining unscheduled tasks.
Task 1 now has a Slot of 11-13, with a flexibility of 2.
Task 3 now has a Slot of 11-18, with a flexibility of 7.

Since there are no Tasks with a flexibility of 1, the Task with the highest flexibility gets chosen to be scheduled.
The first place in the Slot(s) for Task 3 that does not overlap with the Slot(s) for Task 1 is 13-14, so Task 3 gets scheduled there.
So the Slot for Task 3 is now 13-14 only and Task 3 has TaskStatus::Scheduled.

The remaining slots (only remaining is the Slot for Task 1) now get 13-14 removed.
The Slots for Task 1 are now only 11-13 so nothing gets removed.

Flexibility needs to be recalculated for all remaining unscheduled tasks.
Task 1 now has a Slot of 11-13, with a flexibility of 2.
The task with the highest flexibility gets chosed to be scheduled.

Now all Tasks are scheduled.

Task 2 with TaskStatus::Scheduled and one Slot from 10-11  
Task 3 with TaskStatus::Scheduled and one Slot from 13-14  
Task 1 with TaskStatus::Scheduled and one Slot from 11-12  
