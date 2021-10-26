Issues: [#34](../issues/34)
# Setting up a OpenAI Gym Environment

OpenAI Gym is the solution to the need for a unified environment system in which reinforcement learning policies can be trained.

OpenAI Gym does, however, not have the base capacity to adjust said policies on it's own; the context for training these policies
varies too much on a case by case basis to have a consistent method for doing this. As such we will need to look further into
how to exactly apply reinforcement learning in this environment.

It does, however, have standard rules about what variables are returned from the environment during training (coming from
`step()`). These are (cited from
the [OpenAI Gym Page](https://gym.openai.com/docs/#environments));



- observation (object): an environment-specific object representing your observation of the environment. For example, pixel data from a camera, joint
angles and joint velocities of a robot, or the board state in a board game.
- reward (float): amount of reward achieved by the previous action. The scale varies between environments, but the goal is always to increase your total reward.
- done (boolean): whether it’s time to reset the environment again. Most (but not all) tasks are divided up into well-defined episodes, and done being True indicates the episode has terminated. (For example, perhaps the pole tipped too far, or you lost your last life.)
- info (dict): diagnostic information useful for debugging. It can sometimes be useful for learning (for example, it might contain the raw probabilities behind the environment’s last state change). However, official evaluations of your agent are not allowed to use this for learning.

TODO: Voorbeeld code (doe ik later vandaag)
