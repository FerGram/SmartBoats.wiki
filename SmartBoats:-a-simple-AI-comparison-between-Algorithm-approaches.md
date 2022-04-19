# SmartBoats: a simple AI comparison between Algorithm approaches

<img src="https://github.com/FerGram/SmartBoats/blob/main/PythonPlottingEnvironment/Project%20Results/Banner.PNG" width="600">

## Description
AI is a crucial aspect of games nowadays. Non-playable characters or NPCs make use of AI to adapt to different environments and provide a richer experience for the user. This prototype explores the performance of a simple crossover genetic algorithm and a stochastic beam search algorithm in a simple “pirates against boats” simulation. Besides, we will test each algorithm with two fitness curves to reward different kind of behaviors.

During the simulation, boats will earn points by collecting boxes scattered in the sea. Pirates will not only earn points with boxes, but also by “eating” boats. The goal of the prototype is not to check which of the two sides wins, but to measure their performance over generations and decide which algorithm and fitness curve fits better into this simulation. Every generation, the X best individuals will be selected and used to produce offspring. How offspring is generated will depend on the algorithm used.

Evaluation proposal: Find out whether is it better to have parents(genetic)/asexual(stochastic beam search) reproduction for the Pirates & Boats scenario and for each of them, test if rewarding points is better than a specific formula. In case of the two-parents reproduction, genetic crossover will take place along with some extra mutations.

This project has been developed in Unity and uses [Yvens Rebouças Serpas' repository](https://github.com/YvensFaos/SmartBoats) as a starting point. In this project, there was already implemented a Stochastic Beam Search algorithm (SBS from now on) and a fitness curve to select the best individuals by checking points earned. The main theoretical background used for this prototype is Chapter 4.1.4 from Russell, S., & Norvig, P. (2020). Artificial Intelligence: A Modern Approach (Pearson Series in Artifical Intelligence) (4th ed.). Pearson.


## Parent selection: Fitness curves and SBS vs Evolutionary algorithm
In this prototype, each generation has exactly 5.5 seconds to execute its agents’ behavior. Once the time runs out, the best X boat agents and Y pirate agents will be selected to produce offspring. To perform this selection operation, we need a comparing function that will determine whether an agent is better than the other. This is called the fitness function and measuring its importance is part of the scope of this test. In C# code, this translates to operator overloading.

The first fitness curve that will be used is the amount of points earned. The goal for the agents is to get as many points as possible, no matter the methods used to achieve this. This is the least random approach for parent selection but it’s logical to reward the agent with bigger amount of points.

The second approach will be using a specific formula. Every formula is pretty much valid, however, not all of them may lead to desired effects. The formula used in this case starts from the first fitness curve, with the objective to improve its performance; nonetheless, this will be put to the test. Not only points will be used but also the amount of objectives captured.

    • GetPoints() + GetPoints() * objectivesCaptured;

Rewarding points it’s crucial for parent selection, that’s why they are still in the equation. On the other hand, in case two agents have the same points, the agent with more objectives captured will be selected as parent. An agent who gets 50 points with 10 objectives is considered to be better than the one who achieved it in 5 objectives. We don’t want agents to aim for the big boxes and avoid the rest of the elements. Big boxes might run out and agents will still avoid small boxes searching for the big ones, which difficults room for improvement.

These two fitness curves will be put to the test together with two algorithms. These algorithms could be seen as sexual/asexual reproduction.
The SBS algorithm was already implemented in the initial repository. After each generation, the X best agents of each side will generate offspring by copying their individual genes into the children’s and randomly mutating some of them by a mutation chance variable. This genes include from line of sight and movement speed, to the weights given to the various objects in the scene.

In the genetic algorithm, unlike SBS, genetic crossover takes place. There are many genetic crossover techniques among which we find uniform crossover or N-point crossover. The later is the one that generally performs the best (Soon, Guan, On, Alfred and Anthony, 2013). In this implementation, among the best X agents, we will take two agents and generate offspring crossing their genes by a crossover chance variable. Each gene of the children will have a crossover chance to inherit the second parent’s genes. If that criteria is not met, it will inherit first parent’s genes.
After genetic crossover takes place, a small extra mutation chance is applied to the offspring genes.


## Big O analysis
Let N be number of agents participating in the next generation. First, before executing any algorithm, we sort all parents in O(N log (N)). Then we destroy all agents and regenerate them again in O(N). Both the Stochastic Beam Search algorithm and this implementation of the simple crossover genetic algorithm have computational complexity of O(N) since we iterate through every agent of the new generation. Note that the number of parents is not relevant for this analysis. In the SBS algorithm we only access one random parent per children and in the genetic algorithm we access two, but the time complexity remains O(N). This leads to an overall computational complexity of O(N log (N)).

In case we wanted to use more than two parents for genetic crossover this could be done in O(N*P), letting P be the number of parents used to generate a new children, which would also lead to a final computational complexity of O(N^2) if P == N. 


## Implementation
In the current scenario, the only extra element besides the two agents, are boxes which are spread all over the environment. This state of the prototype may be too simple and probably won’t differentiate much the results between algorithm approaches and therefore, won’t give much insight when analyzing the results.

For that, two extra elements have been added to the environment: explosive barrels and big boxes. Explosive barrels will destroy any agent who enters their colliders. This is especially interesting when boxes are partially inside the explosive barrel’s collider. Agents must learn to give more importance to avoid the barrel at all costs, than to get the box inside. Otherwise they might explode and won’t produce offspring.
Big boxes are just like normal boxes, but bigger and provide more points. This will help agents maximize their points and offer a wider variety of scenarios for the agents to decide.

As an extra, some boundaries have been added in the form of invisible colliders to prevent boats and pirates from drifting away.


## Testing
We will run a 1200 generations simulation for each algorithm and for each fitness curve. Thus, we will be analyzing 4 different situations. For data consistency, all agents weights and genes have been maintained between algorithm approaches. These are the starting simulation values:

    • Boat parent size: 3
    • Pirate parent size: 4
    • Mutation factor: 2
    • Mutation chance: 35%
    • [In genetic algorithm] Crossover chance: 25%
    • [In genetic algorithm] Extra mutation chance: 35%


## Results
Whilst running the simulation, the results were being saved in a CSV file for later chart-creation use. Also, a very simple python environment was created for this project in order to dynamically plot the results in a quick chart to check performance. Libraries like Pandas and MatPlotLib were very useful to quickly achieve this.

Note that before having the final results, all weights and variables were tweaked and tested to check if these lead to different results. Unless very big changes were made, which would break data consistency, learning curves did lean towards the same results.

![Boats average graph over 1200 generations](https://github.com/FerGram/SmartBoats/blob/main/PythonPlottingEnvironment/Project%20Results/BoatsComparison.PNG)



As we can see, genetic algorithm results for boats meant a big improvement. Their performance significantly changed between algorithm approaches. During the simulation, boats using the genetic algorithm adapted better to the environment which resulted in lowering the amount of ray casts and vision length in exchange of a high increase in their speed to collect as many boxes as possible. 

It can be seen how using the fitness curve formula didn’t perform as well as expected. After 600 generations, their effectiveness decreased, resulting in boats collecting many small boxes but not taking the big boxes. This is due to the same principle as the opposing formula: before we wanted to avoid boats taking only the big boxes, now they are only taking the small ones.

In the case of SBS algorithm, the fitness curve didn’t create a significant impact. If comparing the two results, the point rewarding fitness function is slightly better against the specific formula considering it produced a steadier learning curve. Their performance in the simulation wasn’t the best, resulting in collecting a few boxes and then collectively crashing against nearby pirates. 

That said, the genetic algorithm with a point rewarding fitness curve stood out all the above, producing a steady and up hill learning curve with more room for improvement. This combination seems to be the most suitable for boats. 

![Pirates average graph over 1200 generations](https://github.com/FerGram/SmartBoats/blob/main/PythonPlottingEnvironment/Project%20Results/PiratesComparison.PNG)

As for pirates, the graph is more balanced. Highlight that in this case, genetic algorithm with fitness formula performed the worst. After a good learning curve, the performance drastically decreased during the last 150 generations.

The SBS algorithms shared performance values with the genetic crossover algorithm and even performed better during the first 300 – 500 generations, but they really did not improve much and their learning curve remained unstable during the whole simulation.

Again, we can see how the genetic crossover algorithm with point rewarding fitness curve performed better over time, although in this case, it wasn’t shown from the beginning. With a steady and upwards learning curve we can determine that this case also suits better for pirates.

<img src="https://github.com/FerGram/SmartBoats/blob/main/PythonPlottingEnvironment/Project%20Results/BoatsAveragePoints.PNG" width="512">
<img src="https://github.com/FerGram/SmartBoats/blob/main/PythonPlottingEnvironment/Project%20Results/PiratesAveragePoints.PNG" width="512">

## Conclusion
This project has shown the difference in performance between a simple genetic crossover algorithm and a stochastic beam search for the “Pirates vs Boats” scenario. Each of them being tested with two different fitness curves.

That being said, there are several possible directions for future research, including the following:

- Additional experimentation for further research in this area. There are many options left to be explored, such as testing other fitness curves functions, applying more efficient genetic algorithms (like N-point or uniform), or expanding the elements in the environment to increase the complexity of the simulation.
- Applying these genetic algorithms to different games to test if the performance achieved in this prototype does change would also be interesting and would provide insight in which cases are best to use genetic algorithms.
- This experiment has been tested within a bot vs bot environment but it would be interesting to put this simulation in hands of a real user. It would also be important to determine if bots provide an enjoyable and satisfying experience for users. 

## Resources
Bullen, T., & Katchabaw, M. (2008). Using genetic algorithms to evolve character behaviours in modern video games. Proceedings of the GAMEON-NA. 

Russell, S., & Norvig, P. (2020). Artificial Intelligence: A Modern Approach (Pearson Series in Artifical Intelligence) (4th ed.). Pearson.

Soon, G. K., Guan, T. T., On, C. K., Alfred, R., & Anthony, P. (2013, November). A comparison on the performance of crossover techniques in video game. In 2013 IEEE international conference on control system, computing and engineering (pp. 493-498). IEEE. 

