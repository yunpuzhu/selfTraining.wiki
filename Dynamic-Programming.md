### The Dynamic Programming Framework
To solve a DP problem, we need to combine 3 things:
1. 1. A function or data structure that will compute/contain the answer to the problem for every given state
1. First, we need to decide on state variables. As a reminder, state variables should be fully capable of describing a scenario.
1. 1. A recurrence relation to transition between states
1. 1. Base cases, so that our recurrence relation doesn't go on infinitely

### Top-Down vs Bottom-up
Typically, top-down is implemented with a **recursive function and hash map**, whereas bottom-up is implemented with nested for loops and an array. When designing this function or array, we also need to decide on state variables to pass as arguments. This problem is very simple, so all we need to describe a state is to know what step we are currently on \text{i}i. We'll see later that other problems have more complex states. In fact, without the memoization, this isn't actually dynamic programming - it's just basic recursion. Only after we optimize our solution by adding memoization to avoid repeated computations can it be called DP. 
