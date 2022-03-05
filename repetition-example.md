## Example of splitting a goal for repetition:  
Time granularity is set to hour in app and calendar so duration of 1 is 1h.  
### Input to pre-processor: 
- start date for calendar to calculate: 2022-03-05
- end date for calendar to calculate: 2022-03-09
- timezone for calendar to calculate: UTC
- goals: {"id":"1abc", "title":"walk", "duration":"1", "repetition":"daily"}
- relationships: {"parent":"root", "child":"1abc", "relationship":"has"}

### Output:
Tasks:  
- task_id: 1, duration_to_schedule:1, duration_schedule:0, task_status:UNSCHEDULED, goal_id:1abc
- task_id: 2, duration_to_schedule:1, duration_schedule:0, task_status:UNSCHEDULED, goal_id:1abc
- task_id: 3, duration_to_schedule:1, duration_schedule:0, task_status:UNSCHEDULED, goal_id:1abc
- task_id: 4, duration_to_schedule:1, duration_schedule:0, task_status:UNSCHEDULED, goal_id:1abc
- task_id: 5, duration_to_schedule:1, duration_schedule:0, task_status:UNSCHEDULED, goal_id:1abc
Slots:  
- task_id:1, begin:0, end:24
- task_id:2, begin:24, end:48
- task_id:3, begin:48, end:72
- task_id:4, begin:72, end:96
- task_id:5, begin:96, end:120