Same text you can find on wiki:
```
Implementation of biological processes
Step One: Generate the initial population of individuals randomly. (First generation)

Step Two: Evaluate the fitness of each individual in that population (time limit, sufficient fitness achieved, etc.)

Step Three: Repeat the following regenerational steps until termination:

1. Select the best-fit individuals for reproduction. (Parents)
2. Breed new individuals through crossover and mutation operations to give birth to offspring.
3. Evaluate the individual fitness of new individuals.
4. Replace least-fit population with new individuals.
```
This implementation have one significant difference: only topN survives in each generation. For example, if there are 100 parents and 500 children are created, at the end of evaluation, 100 out of 500 children will be selected for the next round.

The EvolutionAlgorithm interface:(com.circuitwall.ml.algorithm.evolution.EvolutionAlgorithm) will need information to answer several question to run steps above:

* How to get first batch of parents?
* How to make offsprings? 
* If there is a mutation, how to mutate?
* How to evaluate an individual?
* At the end of each generation how you want to process the best child?

When running this algorithm, it needs to know
* How many parents and children for each generation?
* How many generations you want to run?
* What is the mutation rate?
Those are parameters when execute the algorithm.



##Code

A simplest algorithm you can probably take a look at this:[com.circuitwall.ml.algorithm.test.evolution.TestAlgorithm](https://github.com/CircuitWall/machine-learning/blob/master/algorithm/src/main/java/com/circuitwall/ml/algorithm/test/evolution/TestAlgorithm.java)
Instead of start from ground zero, it generate static parents as an array of "100"s.
And fitness function in scoreIndividual method will guide the algorithm to reach an array of "0"s.
Execute that locally:
```java

        TestAlgorithm simulator = new TestAlgorithm();
        new LocalExecutor().execute(simulator,1000, 5000, 100, 5D);
```
Result:
```
Best child round:0 score:-1300.0 config:[100, 100, 100, 100, 100, 100, 100, 0, 100, 100, 100, 100, 100, 100]
Best child round:1 score:-1172.0 config:[100, 100, 100, 19, 100, 44, 100, 100, 100, 100, 100, 9, 100, 100]
Best child round:2 score:-1133.0 config:[24, 100, 100, 100, 9, 0, 100, 100, 100, 100, 100, 100, 100, 100]
Best child round:3 score:-969.0 config:[100, 50, 100, 16, 26, 0, 100, 100, 100, 53, 100, 100, 100, 24]
Best child round:4 score:-838.0 config:[24, 100, 5, 3, 100, 100, 100, 1, 5, 100, 100, 28, 100, 72]
Best child round:5 score:-806.0 config:[24, 100, 5, 3, 9, 0, 100, 100, 100, 100, 100, 40, 100, 25]
Best child round:6 score:-636.0 config:[7, 50, 100, 16, 26, 0, 48, 100, 36, 16, 100, 10, 100, 27]
Best child round:7 score:-547.0 config:[24, 100, 5, 3, 5, 100, 6, 45, 100, 0, 100, 28, 13, 18]
Best child round:8 score:-438.0 config:[24, 100, 5, 3, 5, 21, 1, 38, 5, 100, 3, 100, 6, 27]
Best child round:9 score:-333.0 config:[24, 100, 5, 3, 5, 21, 1, 38, 5, 100, 3, 10, 6, 12]
Best child round:10 score:-232.0 config:[11, 5, 5, 3, 19, 0, 42, 8, 34, 24, 49, 5, 6, 21]
Best child round:11 score:-168.0 config:[24, 12, 5, 3, 26, 0, 9, 0, 18, 24, 29, 9, 9, 0]
Best child round:12 score:-123.0 config:[11, 5, 5, 3, 5, 0, 17, 17, 18, 0, 25, 3, 6, 8]
Best child round:13 score:-102.0 config:[8, 1, 3, 3, 9, 0, 6, 12, 1, 17, 25, 3, 6, 8]
Best child round:14 score:-60.0 config:[8, 1, 5, 3, 9, 0, 6, 0, 3, 2, 3, 9, 9, 2]
Best child round:15 score:-60.0 config:[8, 1, 5, 3, 9, 0, 6, 0, 3, 2, 3, 9, 9, 2]
Best child round:16 score:-51.0 config:[8, 1, 5, 3, 9, 0, 6, 0, 1, 0, 3, 9, 6, 0]
Best child round:17 score:-38.0 config:[11, 5, 5, 3, 3, 0, 1, 0, 1, 0, 3, 0, 6, 0]
Best child round:18 score:-29.0 config:[8, 1, 3, 3, 3, 0, 1, 0, 1, 0, 3, 0, 6, 0]
Best child round:19 score:-29.0 config:[8, 1, 3, 3, 3, 0, 1, 0, 1, 0, 3, 0, 6, 0]
Best child round:20 score:-27.0 config:[6, 1, 3, 3, 3, 0, 1, 0, 1, 0, 3, 0, 6, 0]
Best child round:21 score:-25.0 config:[6, 1, 5, 3, 3, 0, 1, 0, 1, 0, 3, 0, 2, 0]
Best child round:22 score:-22.0 config:[1, 1, 3, 3, 3, 0, 1, 0, 1, 0, 3, 0, 6, 0]
Best child round:23 score:-20.0 config:[1, 1, 5, 3, 3, 0, 1, 0, 1, 0, 3, 0, 2, 0]
Best child round:24 score:-16.0 config:[0, 1, 3, 3, 3, 0, 1, 0, 1, 0, 3, 0, 1, 0]
Best child round:25 score:-15.0 config:[0, 1, 3, 3, 1, 0, 1, 0, 1, 0, 3, 0, 2, 0]
Best child round:26 score:-15.0 config:[1, 1, 3, 1, 3, 0, 1, 0, 1, 0, 2, 0, 2, 0]
Best child round:27 score:-14.0 config:[0, 1, 3, 1, 3, 0, 1, 0, 1, 0, 2, 0, 2, 0]
Best child round:28 score:-13.0 config:[0, 1, 3, 3, 1, 0, 1, 0, 1, 0, 2, 0, 1, 0]
Best child round:29 score:-11.0 config:[1, 1, 3, 1, 1, 0, 1, 0, 1, 0, 2, 0, 0, 0]
Best child round:30 score:-11.0 config:[0, 1, 3, 1, 1, 0, 1, 0, 1, 0, 2, 0, 1, 0]
Best child round:31 score:-9.0 config:[0, 1, 3, 1, 0, 0, 1, 0, 1, 0, 2, 0, 0, 0]
Best child round:32 score:-8.0 config:[0, 1, 0, 1, 1, 0, 0, 0, 1, 0, 2, 0, 2, 0]
Best child round:33 score:-6.0 config:[0, 1, 0, 1, 1, 0, 0, 0, 1, 0, 2, 0, 0, 0]
Best child round:34 score:-6.0 config:[0, 1, 0, 1, 1, 0, 0, 0, 1, 0, 2, 0, 0, 0]
Best child round:35 score:-4.0 config:[0, 1, 0, 1, 1, 0, 0, 0, 1, 0, 0, 0, 0, 0]
Best child round:36 score:-4.0 config:[0, 1, 0, 1, 1, 0, 0, 0, 1, 0, 0, 0, 0, 0]
Best child round:37 score:-2.0 config:[0, 1, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0]
Best child round:38 score:-2.0 config:[0, 1, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0]
Best child round:39 score:-2.0 config:[0, 1, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
Best child round:40 score:-1.0 config:[0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
Best child round:41 score:-1.0 config:[0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
Best child round:42 score:-1.0 config:[0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
Best child round:43 score:-1.0 config:[0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
Best child round:44 score:-1.0 config:[0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
Best child found in round:45
```
Execute that on local Flink:
```java

        TestAlgorithm simulator = new TestAlgorithm();
        FlinkExecutor flinkExecutor = new FlinkExecutor(ExecutionEnvironment.getExecutionEnvironment());
        ExecutionEnvironment env = ExecutionEnvironment.getExecutionEnvironment();
        env.setParallelism(10);
        Comparable[] finalResult = flinkExecutor.execute(simulator, 100, 5000, 100, 5D);
```

A little optimization:
* Elites have higher chance to procreate.
* Higher mutation rate when population becomes too stable to jump out of "lowest local point"

So result:
```
Best child round:1 score:-1300.0 config:[0, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100]
Best child round:2 score:-1110.0 config:[0, 100, 100, 100, 6, 100, 100, 100, 100, 100, 100, 4, 100, 100]
Best child round:3 score:-923.0 config:[0, 100, 100, 100, 6, 100, 12, 100, 0, 100, 5, 100, 100, 100]
Best child round:4 score:-713.0 config:[0, 100, 100, 3, 6, 44, 100, 1, 31, 100, 27, 100, 100, 1]
Best child round:5 score:-534.0 config:[0, 100, 100, 8, 7, 100, 18, 1, 0, 100, 5, 4, 61, 30]
Best child round:6 score:-283.0 config:[0, 12, 100, 3, 6, 44, 26, 1, 0, 17, 5, 53, 6, 10]
Best child round:7 score:-114.0 config:[0, 5, 0, 3, 6, 44, 2, 1, 0, 9, 5, 4, 5, 30]
Best child round:8 score:-61.0 config:[2, 5, 0, 3, 6, 14, 2, 1, 0, 13, 5, 4, 6, 0]
Best child round:9 score:-45.0 config:[0, 5, 0, 8, 7, 5, 3, 1, 0, 1, 5, 4, 6, 0]
Best child round:10 score:-29.0 config:[0, 5, 0, 3, 0, 1, 2, 1, 0, 0, 5, 4, 6, 2]
Best child round:11 score:-21.0 config:[0, 5, 0, 3, 0, 0, 2, 1, 0, 1, 5, 4, 0, 0]
Best child round:12 score:-12.0 config:[0, 1, 0, 3, 0, 0, 2, 1, 0, 1, 0, 4, 0, 0]
Best child round:13 score:-9.0 config:[0, 0, 0, 0, 0, 1, 2, 1, 0, 0, 1, 4, 0, 0]
Best child round:14 score:-4.0 config:[0, 0, 0, 0, 0, 0, 2, 1, 0, 0, 1, 0, 0, 0]
Best child round:15 score:-2.0 config:[0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 1, 0, 0, 0]
Best child round:16 score:-1.0 config:[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0]
Best child round:17 score:-1.0 config:[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0]
Best child found in round:18
```
