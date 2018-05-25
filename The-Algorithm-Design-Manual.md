# The Algorithm Design Manual
Below are highlights from the book. Purchase it => [The Algorithm Design Manual](https://www.amazon.com/Algorithm-Design-Manual-Steven-Skiena/dp/1849967202)

• **Techniques** – Good algorithm designers understand several fundamental algorithm design techniques, including **data structures, dynamic programming,**
**depth-first search, backtracking, and heuristics**. Perhaps the single most important design technique is modeling, the art of abstracting a messy real-world application into a clean problem suitable for algorithmic attack.

• **Resources** – Good algorithm designers stand on the shoulders of giants. Rather than laboring from scratch to produce a new algorithm for every task, they can figure out what is known about a particular problem. **Rather than**
**re-implementing popular algorithms from scratch, they seek existing implementations to serve as a starting point**. They are familiar with many classic algorithmic problems, which provide sufficient source material to model most any application.

**What is an algorithm**? An algorithm is a procedure to accomplish a specific task.
An algorithm is the idea behind any reasonable computer program. To be interesting, an algorithm must solve a general, well-specified problem. An algorithmic problem is specified by describing the complete set of instances **it must**
**work on and of its output after running on one of these instances**. This distinction, between a problem and an instance of a problem, is fundamental.

There are three desirable properties for a good algorithm. We seek **algorithms that are correct and efficient**, while being easy to implement. These goals may not be simultaneously achievable. In industrial settings, any program that seems to give good enough answers **without slowing the application down is often acceptable**, regardless of whether a better algorithm exists. The issue of finding the best possible answer or achieving maximum efficiency usually arises in industry **only after serious performance or legal troubles**.

The **heart of any algorithm is an idea**. If your idea is not clearly revealed when you express an algorithm, then you are using too low-level a notation to describe it.

[Insertion Sort](https://gist.github.com/reyou/66fdf298849db8b57425770edab6f64d)

An important and honorable technique in algorithm design is to narrow the set of allowable instances until there is a correct and efficient algorithm. For example, we can restrict a **graph problem from general graphs down to trees**, or a geometric problem **from two dimensions down to one**.

### Hunting for counter-examples is a skill worth developing
1. Think small  
Amateur algorists tend to draw a big messy instance and then stare at it helplessly. The pros look carefully at several small examples, because they are easier to verify and reason about.
2. Think exhaustively  
3. Hunt for the weakness  
If a proposed algorithm is of the form “always take the biggest” (better known as the greedy algorithm), think about why that might prove to be the wrong thing to do.
4. Go for a tie 
A devious (not straightforward, not standard) way to break a greedy heuristic is to provide instances where everything is the same size. Suddenly the heuristic has nothing to base its decision on, and perhaps has the freedom to return something suboptimal as the answer.
5. Seek extremes  
Many counter-examples are mixtures of huge and tiny, left and right, few and many, near and far. It is usually easier to verify or reason about extreme examples than more muddled (a confused state) ones.

Searching for counterexamples is the best way to disprove the correctness of a heuristic.

### Combinatorial Objects

#### Permutations 
Which are arrangements, or orderings, of items. For example, **{1,4,3,2} and {4,3,2,1}** are two distinct permutations of the same set of four integers. Permutations are likely the object in question whenever
your problem seeks an **“arrangement,” “tour,” “ordering,” or “sequence.”** 

#### Subsets 
Which represent selections from a set of items. For example, **{1,3,4} and {2} are two distinct subsets** of the first four integers. **Order does not matter in subsets** the way it does with permutations, so the **subsets {1,3,4} and {4,3,1} would be considered identical.** We saw subsets arise in the movie scheduling problem. Subsets are likely the object in question whenever your problem seeks a **“cluster,” “collection,” “committee,” “group,” “packaging,” or “selection.**


