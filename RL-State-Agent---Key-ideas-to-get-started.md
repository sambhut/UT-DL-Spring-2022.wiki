# Key Goal:

Train agent to make optimal decisions through trial and error, with the goal of maximizing cumulative rewards over time.  

# Supervised learning (what we know) vs RL

supervised learning maps inputs to outputs, based on a set of labeled examples. Goal of SL is to learn via supervision of dataset,  it is to minimize the loss between true label and predicted label and get good generalization though updating its internal state of weights and biasses.  Supervised learning requires a large dataset of input-output pairs to generalize well.

RL focuses on learning through interaction with the environment. Its an iteractive process of sampling - taking and action , observing a reward from environment and repeating.

In SL NN learns to identify patterns and take action based on set of training examples it has seen.
In RL NN learns to take the best action based on the current state of the environment.

<img width="672" alt="Screen Shot 2023-04-10 at 12 59 14 PM" src="https://user-images.githubusercontent.com/117534317/230951895-81cc45f9-b5ab-42f7-a607-2a664a3461d7.png">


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



