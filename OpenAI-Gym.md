For each step 
Observation → Represents the next state of the environment. \
Reward → The reward obtained after taking the action. \
Done → Indicates whether or not the episode has terminated. \
Info → Diagnostic information for debugging purposes.


### functions of the Env class that help the agent interact with the environment. Two such important functions are:

reset: This function resets the environment to its initial state, and returns the observation of the environment corresponding to the initial state. \
step : This function takes an action as an input and applies it to the environment, which leads to the environment transitioning to a new state. 
### The reset function returns four things: 
observation: The observation of the state of the environment. \
reward: The reward that you can get from the environment after executing the action that was given as the input to the step function. \
done: Whether the episode has been terminated. If true, you may need to end the simulation or reset the environment to restart the episode. \
info: This provides additional information depending on the environment, such as number of lives left, or general information that may be conducive in debugging.