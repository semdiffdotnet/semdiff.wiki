#Contents
1. [False Positive](#false-positive-example)

2. [False Negative](#false-negative-example)

##False Positive Example
A false positive can be created when Function A calls Function B. One developer moves Function B closer to Function A for better readability. At the same time another developer fixes a bug in Function B. There is no problem running program but a merge conflict still occurs.

##False Negative Example
A false negative can be created when one developer adds code that relies on Function A's behavior. Another developer changes the functionality of Function A. No conflict is detected, but now a subtle runtime bug is introduced.