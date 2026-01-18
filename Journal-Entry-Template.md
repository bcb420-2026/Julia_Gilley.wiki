# Sample Journal
## Activity

**Objective:** objective. . .  
**Time estimated:** XXX h  
**Time taken:** XXX h  
**Date started:** 2017-MM-DD  
**Date completed:** 2017-MM-DD  

## Progress

#### Activity 1
Notes ...

#### Activity 2
Notes ...  
**R code to illustrate actvity 2:**\
Description of the example R code

<details>
<summary><strong>My R code below …</strong></summary>

```r
# Example R code taken from Wiki setup by Boris Steipe
N <- 15  # number of nodes
nMin <- 1 # minimum number of edges
nMax <- 5 # maximum number of edges
OUT <- "myRandomSIF.txt"

# Create N random strings from three uppercase characters
# First make more than we need, because some might not be unique ...
nodes <- character(2*N)

set.seed(161803)
for (i in 1:(2*N)) {
  nodes[i] <- paste0(sample(LETTERS, 1),
                     sample(LETTERS, 1),
                     sample(LETTERS, 1))
}
set.seed(NULL)

nodes <- unique(nodes) # throw away duplicates ...
nodes <- nodes[1:N]    # ... and keep only N

# Create SIF output
mySIF <- character()

set.seed(112358)
for (myA in nodes) {  # for each node
  for (i in 1:sample(nMin:nMax, 1)) { # for a random number of interactors ...
    myB <- sample(nodes, 1)           # ... randomly choose interactor ...
                                      # ... create record and append to mySIF
    mySIF <- c(mySIF, sprintf("%s\tpp\t%s", myA, myB))
  }
}
set.seed(NULL)

# write mySIF to file
writeLines(mySIF, OUT)
```
</details>

## Conclusion and Outlook

Describe ...




