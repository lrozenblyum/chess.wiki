Command line parameters are passed as Java -D\<name\>=\<value\>

| Parameter name | Meaning | Versions |
| -------------- | ------- | -------------------|
| white          | Player that will play for white | 0.1, 0.2 |
| black          | Player that will play for black | 0.1, 0.2 |


| Parameter name (s)| Value  | Meaning | Versions |
| ---------------   | ------ | ------- | -------------------|
| white/black       | Legal  | Denormalized brain of legal player will play for the side | 0.1, 0.2 |
| white/black       | Simple | Simple player will play for the side | 0.1 |
| white/black       | Simple | Simple brain of Legal player will play for the side | 0.2 |
| white/black       | Winboard  | Winboard player will play for the side | 0.1, 0.2 |

Limitations:
1. You cannot select Winboard for 2 sides.
2. UCI player exists in 0.1, 0.2 but is not selectable through CLI

| Parameter|  Default | Versions | 
| -------- | -------- | -------- |
| white | Winboard | 0.1 |
| black | Simple | 0.1 |
| black | Legal | 0.2 |
