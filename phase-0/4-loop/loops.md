
## general stuff of a loop
1. **Initialization statement(s)**: Initialize the loop counter variable.
2. **Test Expression**: Decides if the loop body gets to be executed. Enters the loop only when the test expression is true.
3. **Update Expression**: Updates the loop control variable. If there is no update statement, this may turn out to be an infinite loop.
4. **Loop Body**: This part contains the code that would be executed again and again.

## entry and exit controlled loop
- **Entry-controlled loop**: The test condition gets tested before entering the loop body. Ex: for loop and while loop.
- **Exit-controlled loop**: The test condition gets evaluated after exiting the loop body. This means the loop body gets executed at least once, even if the test expression is false. Ex: do-while loop.


## when it's better to use for loop
- for loop, is really useful when the number of iterations is already known from before.