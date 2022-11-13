- First row is source
  - First source is the one used to calculate destination value, except if or/xor is in use (see below), then it adapt
  - A popup reminds you if the first source is not filled in, because we need it to calculate the destination value
  - You have null, half and full if you need a neutral source
- Solo is central led and battery status
  - central led is working as long as the mapping is active and doesn't react to conditions
- Eight ones are destination (together, or in a timeline)
- Group of checkboxes is for mouse choice (to use with special action ACTIVE_MOUSE)
- Group of numbers, Grid, is either for special actions,
  - or to use mouse in a zone instead of the full screen, divided or not in a grid
  - or to use mouse in the full screen, divided
- Two digits in the lower right corner are the mouse coordinates (see Efficiency)
- At the right of button OK, it's relaod, window pop again
  - After validating an edition of a single mapping, to make some different quick tests, with same datas
  - After adding a new mapping, to directly add a new one, with fresh datas

______________________________________________________________________________________ Input method

Under first source you'll find 3 checkboxes which determine the method
| Checkboxes    | Method          | Description
|:------------- |:--------------- |:--------------------------------------------------
| None          | Simple          | Start when pressed, stop when release
| First         | Short(1)        | You have to press and release quickly
| Second        | Double          | You'll have to double press in a limited time
| Third         | Long            | You have to stay pressed from a certain time
| 1 & 2         | Double short(1) | Second press acting like short
| 2 & 3         | Double long     | Second press acting like long
| 1 & 3         | Medium long     | Like long but after double long
| All           | Very long       | 

     (1) you'll have to use timestamp, otherwise you can simply use on release or go to timestamp too

In terms of time:
| Method        | Press times
|:------------- |:--------------------------------------------------------------------
| Simple        | Immediate
| Short         | found in settings
| Double        | ~first press and second press < long
| Long          | found in settings
| Double        | ~first press and second press < long + second press duration < short
| Double short* | ~first press and second press < long + second press duration > long
| Medium long   | ~press > twice the time as long
| Very long     | found in settings