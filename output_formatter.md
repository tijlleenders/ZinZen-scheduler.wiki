/home/tijl/ZinZen-scheduler/src/output_formatter.rs

The output_formatter provides a way of presenting data from the task_scheduler to the front-end.


> NOTE: There are fields in the output_formatter that do not affect the output of the the task_scheduler
<br>

### Data expected from the front-end
The task_scheduler receives an array of objects with the following fields

| Field name | Description | Example |
| ---------- | ----------- | --------|
| goalid | - `number`, **required** : A unique number that identifies a goal. | 0 |
| title | - `string`, **required** : This is the name of said goal | gym |
| repeat | - `string`, **not-required** : Describes how often a goal is repeated. It is not necessary if the task does not repeat. | "Daily", "Weekly", "Mondays" |
| start | - `date`, format **yyyy-m-dThh:mm:ms**, **required** : This is the date the goal is set to begin. | 2022-09-01T00:00:00 |
| due | - `date`, format **yyyy-m-dThh:mm:ms**, **required** : This is the date the goal is set to end. | 2022-10-01T00:00:00 |
| duration | - `number`, in *hours* : This is the amount of time a goal takes to complete | 1 |
| afterTime | - `number` : This is a representation of 24-hour-format of the time at which a goal is supposed to start e.g 01 would mean the goal starts after 1AM. | 01 |
| beforeTime | - `number` : This is a representation of 24-hour-format of the time before which a goal is supposed to end e.g 16 would mean the goal starts after 4PM. | 16 |


<br>

### Output from the output_formatter

```
  taskid: number,
  goalId: number
  title: string,
  duration: number,
  repeat: "Daily" | "Weekly" | "Mondays" | "Tuesdays"| "Wednesdays"| "Thursdays" | "Fridays" | "Saturdays" | "Sundays" | null,
  start: Date,
  due: Date,
  startTime: number,
  endTime: number,
  createdAt: Date,
  goalColor: string;
  link: string

```