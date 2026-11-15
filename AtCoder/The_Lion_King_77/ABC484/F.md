# Key idea:
during contest it gave TLE after TLE, and the main reason was the *map* DS! <br/>

## Why the map DS was the problem?
OK, it gave AC with SQRT decomoposition, but it was still slow due to map: the MAIN PROBLEM IS THAT IT USES FUNCTIONS LIKE MALLOC, and 
FUNCTIONS LIKE MALLOC ARE SLOW DUE TO THE *CONSTANT*!
