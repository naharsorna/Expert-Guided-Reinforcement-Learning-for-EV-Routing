 ExpertEV-RL: Expert-Guided Reinforcement Learning for Safe EV Routing

### Overview

ExpertEV-RL demonstrates how expert demonstrations can accelerate reinforcement learning for electric vehicle (EV) routing. Instead of training a Deep Q-Network (DQN) entirely from random exploration, the project first creates an expert policy that generates safe routing decisions. These demonstrations are used for behaviour cloning, producing a pretrained DQN that is later fine-tuned through reinforcement learning.

The project compares this expert-guided approach with a DQN trained from scratch to evaluate learning speed, routing performance, and sample efficiency.

### Key Features

* Synthetic EV road network generation
* Battery-constrained EV routing environment
* Rule-based battery-aware expert policy
* Expert trajectory dataset generation
* Behaviour cloning for policy pretraining
* Deep Q-Network (DQN) implementation
* Experience replay and epsilon-greedy exploration
* Fine-tuning with reinforcement learning
* Performance comparison between pretrained and scratch DQN
* Training and evaluation visualizations

### Workflow

1. Generate a connected road network.
2. Build a custom EV routing environment.
3. Create a battery-aware expert policy.
4. Generate expert driving trajectories.
5. Train a behaviour cloning model from expert data.
6. Initialize a DQN using the pretrained weights.
7. Fine-tune the model with reinforcement learning.
8. Train another DQN from scratch.
9. Compare both models using rewards, success rate, and sample efficiency.

### Technologies Used

* Python
* PyTorch
* Gymnasium
* NumPy
* Pandas
* NetworkX
* Matplotlib

### Project Goal

The objective is to demonstrate that expert-guided reinforcement learning can learn safe and efficient EV routing policies significantly faster than conventional reinforcement learning while requiring fewer interactions with the environment.
