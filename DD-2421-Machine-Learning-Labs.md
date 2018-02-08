# Lab 1
## Assignment 0
> Motivate which problem is the most difficult for a decision tree algorithm to learn.

The MONK-2 problem will be the most difficult, because we have to rely on all of the attributes.

## Assignment 1
```
import dtree
import monkdata

entropy = [dtree.entropy(monkdata.monk1),
         dtree.entropy(monkdata.monk2),
        dtree.entropy(monkdata.monk3)]

for i in range(0,3):
    print(entropy[i])
```
Dataset | Entropy  
Monk1	| 1.0  
Monk2	| 0.957117428264771  
Monk3	| 0.9998061328047111  

## Assignment 2
Entropy for a uniform distribution (die) is larger than it is for non-uniform distribution (fake die).

## Assignment 3
![](https://i.imgur.com/niZZTxY.png)
## Assignment 4
>For splitting we choose the attribute that maximizes the information gain, Eq.3. Looking at Eq.3 how does the entropy of the subsets, Sk, look like when the information gain is maximized?

Sk subset will be the minimum entropy for the best gain

![](https://i.imgur.com/09Eoppm.png)

>How can we motivate using the information gain as a heuristic for picking an attribute for splitting?

We want to minimize the entropy of the full tree, if we choose the best information gain as our root, we will decrease the entropy as much as we can (sometimes, this will lead to a misplaced choice, for example a5 is arguably more important for MONK-3, but a2 is classified as best information gain.) - this attribute gives us the most information available about the test.

>Think about reduction in entropy after the split and what the entropy implies.

It's more predictable after we remove it, because that's what lower entropy means. (Fake die, lower entropy)

## Assignment 5
> Explain the results you get for the training and test datasets.

![](https://i.imgur.com/NJLR0FX.png)

MONK-1 and MONK-3 have higher information gain, and thus they are easier to build correctly for a training set, when we try the actual data on these trees the results should be much better, which is also shown in the data above.

## Assignment 6
> Explain pruning from bias-variance trade-off perspective.

We want to catch bad branches because they can seriously affect our decision trees effectivity. 

![](https://i.imgur.com/e1goF0o.png)

Bottom right branch, should be FFT, could be avoided by pruning.

## Assignment 7
```import dtree
import monkdata as m
import random
import drawtree_qt5

def partition(data, fraction):
    ldata = list(data)
    random.shuffle(ldata)
    breakPoint = int(len(ldata) * fraction)
    return ldata[:breakPoint], ldata[breakPoint:]

def main():
    partitionset = [0.3, 0.4, 0.5, 0.6, 0.7, 0.8]
    best_scores = []
    best_trees = []
    for p in partitionset:
        best = 0
        best_tree = 0
        for x in range(10):
            monk1train, monk1val = partition(m.monk1, p)
            initial_tree = dtree.buildTree(monk1train, m.attributes)
            initial_score = dtree.check(initial_tree, monk1val)

            while True:
                tree_to_handle = dtree.allPruned(initial_tree)
                max_score = 0
                max_tree = initial_tree
                for a in tree_to_handle:
                    a_score = dtree.check(a, monk1val)
                    if a_score > max_score:
                        max_score = a_score
                        max_tree = a


                initial_tree = max_tree
                initial_score = dtree.check(initial_tree, monk1val)
                if max_score < initial_score:
                    break
                else:
                    best = a_score
                    best_tree = a

        best_scores.append(best)
        best_trees.append(best_tree)

    print(best_scores)

main()
```
---
# Lab 2
# Lab 3