# CS 370: Artificial Intelligence and Reinforcement Learning

## Project Two: Pirate Intelligent Agent

### Project Overview

For this project, I developed an intelligent pirate agent that uses deep Q-learning to navigate a maze and locate hidden treasure. The objective was to train the pirate to find a path through the environment while avoiding obstacles and making effective decisions. The project demonstrated how reinforcement learning and neural networks can work together to solve a pathfinding problem.

### What Code Was Provided, and What Did I Create?

I was provided with starter code that included the maze environment, experience replay functionality, and a Jupyter Notebook containing the basic structure of the project. The `TreasureMaze.py` file handled the environment, including movement, rewards, and obstacles, while `GameExperience.py` supported the storage and retrieval of training experiences.

My responsibility was to develop and complete the deep Q-learning training algorithm in the Jupyter Notebook. I implemented action selection using an epsilon-greedy strategy, neural network training, experience replay, and updates to a target network. I also worked on selecting valid actions, tracking training performance, and testing whether the pirate could successfully reach the treasure from different starting positions.

One of the challenges I encountered was that a high training win rate did not always mean the model could solve the maze from every starting position. I addressed this by improving the action-selection logic and testing the trained agent more thoroughly. The final model passed the completion check, demonstrating that the pirate could successfully navigate the tested starting positions.

## Reflection

### What Do Computer Scientists Do, and Why Does It Matter?

Computer scientists design, develop, and improve computational systems that solve problems and make everyday processes more efficient. Their work involves understanding problems, developing algorithms, writing software, analyzing data, and evaluating how technology affects users. Computer science is important because it supports innovations in areas such as healthcare, transportation, education, cybersecurity, and artificial intelligence.

Throughout this course, I learned that computer science is not simply about writing code. It also involves understanding why an algorithm works, recognizing its limitations, and determining whether it is appropriate for a particular problem. The pirate intelligent agent project helped me understand how AI can learn from experience rather than relying on explicitly programmed solutions for every situation.

### How Do I Approach a Problem as a Computer Scientist?

I approach problems by first identifying the objective, understanding the requirements, and breaking the problem into smaller, manageable parts. Next, I evaluate possible solutions, select suitable algorithms, implement the code, and test the results. If the solution does not work as expected, I analyze the problem, make adjustments, and test again.

This approach was especially important when developing the pirate intelligent agent. I had to understand how the maze environment worked, how rewards influenced the agent's decisions, and how the neural network estimated the value of different actions. During testing, I discovered that the agent could perform well during training but still fail from certain starting positions. This taught me the importance of evaluating a solution under different conditions instead of relying on one performance measurement.

Working through these challenges strengthened my problem-solving skills and helped me become more comfortable with debugging, experimentation, and improving algorithms based on evidence.

### What Are My Ethical Responsibilities to the End User and the Organization?

As a computer scientist, I have a responsibility to develop systems that are reliable, secure, fair, and respectful of the people who use them. This includes protecting user information, reducing unnecessary risks, testing software thoroughly, and communicating the limitations of a system clearly.

Artificial intelligence introduces additional ethical responsibilities because AI systems can make decisions based on learned patterns that are not always accurate or easy to explain. Developers must consider the quality of training data, potential biases, unexpected behavior, and the consequences of incorrect decisions.

Although the pirate intelligent agent was created for a game, the project reinforced the importance of responsible AI development. A system that performs well during training may still behave unexpectedly in a different situation. For that reason, I believe computer scientists should continuously evaluate their systems, document their decisions, and avoid making claims about performance that have not been supported by testing.

## Conclusion

CS 370 helped me develop a stronger understanding of artificial intelligence, neural networks, and reinforcement learning. Through the pirate intelligent agent project, I gained practical experience implementing a deep Q-learning algorithm, evaluating its performance, and improving its ability to solve a pathfinding problem.

More importantly, I learned that developing intelligent systems requires patience, careful testing, critical thinking, and ethical responsibility. These are skills I will continue to apply in future computer science projects and professional work.
