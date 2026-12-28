# The Minimax Value of a Calendar of Observation Prices

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/the-minimax-value-of-a-calendar-of-observation-prices.html) | [DOI](https://doi.org/10.5281/zenodo.25718069)

How should an online learner spend a limited budget when the price of observing each arm changes every round?

For a known calendar of observation prices, a trimming rule characterizes minimax expected regret up to constants under either a hard budget or direct payment for feedback. Independently reordering each arm’s prices preserves the regret rate. When future prices are hidden, advance information becomes valuable even for a fixed number of arms. Over T rounds with a positive hard budget, the optimal worst-case ratio to the known-calendar rate has order √(1 + (log T)/M) when the learner receives one of M possible advance messages. A restart procedure enforces the budget on every sample path.

Keywords: online learning, paid observations, partial feedback, observation budget, minimax regret
