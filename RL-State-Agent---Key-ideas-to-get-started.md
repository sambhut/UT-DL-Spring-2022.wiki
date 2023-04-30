# Key Goal:

Train agent to make optimal decisions through trial and error, with the goal of maximizing cumulative rewards over time.  

# Supervised learning (what we know) vs RL

supervised learning maps inputs to outputs, based on a set of labeled examples. Goal of SL is to learn via supervision of dataset,  it is to minimize the loss between true label and predicted label and get good generalization though updating its internal state of weights and biasses.  Supervised learning requires a large dataset of input-output pairs to generalize well.

RL focuses on learning through interaction with the environment. Its an iteractive process of sampling - taking and action , observing a reward from environment and repeating.

In SL NN learns to identify patterns and take action based on set of training examples it has seen.
In RL NN learns to take the best action based on the current state of the environment.

<img width="672" alt="Screen Shot 2023-04-10 at 12 59 14 PM" src="https://user-images.githubusercontent.com/117534317/230951895-81cc45f9-b5ab-42f7-a607-2a664a3461d7.png">
![Screen Shot 2023-04-30 at 1 05 07 PM](https://user-images.githubusercontent.com/117534317/235366542-2ad7344c-46a1-4aaf-9735-588790f20966.png)


# Key Concepts:
**Markov property** -  The probability of transitioning to the next state only depends on the current state and action, and not on the history of previous states or actions.  This is super useful in RL , since we donot have to look back at the history of State - action pairs.


**Markov Decision Process (MDP)**-> framework for modeling decision-making in environments with uncertainty. (Essential this is all RL is, while NN in deep RL learns the different features of the policy which help in taking action. )

MDPs consist of five key components:   (Similar to diagram shown above)
 
states -> (S), 
observations -> (O)
actions ->(A), 
state transitions -> (P) 
rewards -> (R), 
policy -> pi

In this framework, agents interact with the environment by choosing actions based on their current state, which then leads to a new state and a corresponding reward and so on. T

**POMDPS** - > Partially Observable Markov Decision Processes  extend MDPs by considering scenarios where the agent has incomplete or noisy observations of the environment. In context to SL, observations are like samples of image which we used in Howework 5,  it only gives partial information of state not the full state info.

# Intuition - Why RL using NN ?

one can use dynamic programming to compute MDPs and find the optimal policy or value function. However Dynamic programming involves looking at all the trajectories and identifying the policy which would give best reward. In an real world use case - this may be immpossible in case the trajectories are continous and is vast.

Neural network helps in approximating the state -> action trajectories. So we can train the NN to generalize well on certain finite amount of State and  action pair and we expect that to start approximating and picking the best trajectory instead of looking at the full distribution.

For instance in supertux game - the neural network does not have to look at all trajectories from start to finish to understand the policy.   It does need to see some trajectories - so after training certain trajectories, the policy starts to identify to pick the best action (left, right , forward, drift etc) for a given state. 



# Howto's

Below are sequence of Howtos which will help us speeden up the learning.

# How does training work in RL -Part a (Sampling)

The things we learnt in SL such as backpropagation - we cannot direclty use in RL.  Mainly because the objective function in not differntiable.
The components of the objective function we are trying to optimize is

1) Policy function ( Tuned to approximaate best action)
2) Value function ( Tuned to approximate reward)
3) Environment

Clearly we cannot use backprop to optimize all the three at one go.

So there are several tricks to use take gradient and this section covers taking gradient on sampling

1) Use expectation of all actions from the network. Lets say the output head of NN assigns probabilities to different actions, using Policy and value function , we can take expecation of probability of action and its rewards and optimize to choose the best action

2) Since there could be several actions , it would be hard to take gradient over all actions - so the lecture goes over Reparametaritzation trick - using mean and standard deviation , one could simplify the expecation.


# How does training work in RL -Part b (Environment)

To calculate gradient of the environment - we need to backprop through all the State Action pairs . This is hard.
There are techniques such as Model based learning , but it seems like those are complex - TODO :) understand model based learning.

We will focus on Model free learning.
In model free learning - we can eliminate taking the gradient by doing a small repurpose of objective function by so called - Log derivative trick. Great explanation in lecture video !!! 

Key points:

**Expected reward** = Sum of all Action-Rewards in trajectory using (Product of probabilities of chosen action ) * reward for given action.
Derivative is computed in your RL network to find the trajectory which computes the best reward

**Log derivative trick** -> The log derivatives simplifies taking derivaties using the modified version of expectation. 

Intuition - Without log derivative, taking gradient of expectation is hard since there could be continous bound of trajectories.
So what log derivatives proves is - if we sample from environment (using monte carlo/random process) taking derivaties of the samples is actually similar to derivative of the expectation of environment.

So basically , we donot need to look at the entire list of trajectories , but just sample and compute gradient, sample and compute gradient of observed sample and as it approaches n - it would be equivalent to true expectation.

**Policy Gradient** - Using log derivative trick to use gradient ascent algorithm to go over in the direction of maximum rewards . 

# High Level Architecture
<img width="476" alt="Screen Shot 2023-04-10 at 8 17 59 PM" src="https://user-images.githubusercontent.com/117534317/231027950-39b5e0c7-d826-4980-abcb-6a28443e73ed.png">













