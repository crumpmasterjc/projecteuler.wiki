# Problem:

```
If we list all the natural numbers below 10 that are multiples of 3 or 5, we get 3, 5, 6 and 9. The sum of these multiples is 23.

Find the sum of all the multiples of 3 or 5 below 1000.
```

# The straightforward solution:

There's a saying in software engineering: "Premature optimization is the root of all evil." When approaching a problem, it's best practice to start with the most straightforward, intuitive solution available. You can always optimize later!

Given a number N, we want to find the sum of all the (positive) multiples of 3 or 5 below N. The intuitive solution to this problem:


```
sum = 0
for every natural number n less than N:
    if n is a multiple of 3 or 5:
        add n to sum
return sum
```
Python implementation:

```
def sumMultiplesOf3or5Under(N):
    sum = 0
    for n in range(0, N):
        if n % 3 == 0 or n % 5 == 0:
            sum += n
    return sum
```

If you're wondering why I wrote this for a more general N rather than just for N = 1000, it's because I'd like to test this function on a "smaller" version of the same problem where I already know the correct answer.

In this case, we're given that the solution for N = 10 is 23, so we should expect sumMultiplesOf3or5Under(10) to return 23.

Running PE001.py and entering 10 produces the following output:

```
Enter the value of N: 10
The sum of all multiples of 3 or 5 below 10 is: 23
Took 0.0 seconds to run.
```
Similarly, entering 1000 produces the correct final result, which I omit from this write-up to avoid spoiling it.

# The pen-and-paper solution:

For N = 1000, the straightforward solution took less than 0.01 seconds to run on my machine. It's a perfectly reasonable solution and no optimization was necessary or even desirable. But what if I wanted to solve the same problem for a much larger N? N=100000000, for example, took a whopping 9.25 seconds. Given the linear time-complexity of the straightforward approach, we would all surely perish before this ever produced a result for N = 10^100.

Fortunately, this problem actually has a closed-form solution and can be done entirely by hand. To illustrate the idea behind this approach, consider the simpler problem of summing all multiples of k below N, where k and N are arbitrary natural numbers:

<p align="center"><img src="https://rawgit.com/crumpmasterjc/projecteuler.wiki/master/svgs/c589030ede2bdd50018bdea49dc28552.svg?invert_in_darkmode" align=middle width=120.08888099999999pt height=49.9887465pt/></p>

### Inclusion-exclusion principle