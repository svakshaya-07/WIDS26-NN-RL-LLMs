# Week 1 – Genetic Algorithm

### What happens with `MUTATION_RATE = 0`? With `0.5`? Why?

With `MUTATION_RATE = 0`, no characters get randomly changed. The algorithm only uses crossover, so it may struggle to find new solutions and get stuck.

With `MUTATION_RATE = 0.5`, every character has a 50% chance of changing. This creates more variety, but it can also change good strings and make it harder to reach the target.

So, a balance is needed: too little mutation limits variety, while too much can slow down progress.