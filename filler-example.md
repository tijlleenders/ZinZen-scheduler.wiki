### Assumptions:
Time granularity is set to hour in app and calendar so duration of 1 is 1h.  

### Input:
- 2022-03-05
- 2022-03-09
- UTC
- {"id":"1abc", "title":"work", "duration":8}, {"id":"2abc", "title":"meeting", "duration":2}
- {"parent":"root", "child":"1abc", "relationship":"has"}, {"parent":"1abc","child":"2abc","relationship":"has"}

### Output:
Tasks:  
- task_id: 1, duration_to_schedule:6, duration_schedule:0, task_status:UNSCHEDULED, goal_id:1abc
- task_id: 2, duration_to_schedule:2, duration_schedule:0, task_status:UNSCHEDULED, goal_id:2abc

Slots:  
- task_id:1, begin:0, end:120
- task_id:2, begin:0, end:120