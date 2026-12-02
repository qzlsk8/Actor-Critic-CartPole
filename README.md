# Actor-Critic Reinforcement Learning – CartPole-v1

## Project Overview
Implementation of the Actor-Critic reinforcement learning algorithm using two independent neural networks in PyTorch.

## Network Architecture
- Actor: 4 inputs, 128 hidden neurons, 2 outputs.
- Critic: 4 inputs, 128 hidden neurons, 1 output.
- Hidden activation function: ReLU.
- Actor output activation: Softmax.
- Optimizer: Adam.
- Learning rate: 0.003.
- Discount factor: 0.99.
- Random seed: 543.

## Training Results
- Environment: CartPole-v1
- Solved at episode: 360
- Final episode reward: 500
- Final running reward: 475.43

## Libraries
- PyTorch
- Gymnasium
- NumPy
- Matplotlib

## Conclusion
The Actor and Critic networks successfully learned a policy for balancing the pole, reaching the stopping criterion after 360 training episodes in the reported experiment.
