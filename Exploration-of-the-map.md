Let's try to summarize thought which I have on the map exploration. Exploration of map could be driven by following activities

**Curiosity**
- Fear of unknown territory
- Passing time and forgetting about territory state
- Visible part of map remove fear
These 3 parts should be enough to explain curiosity which drive map exploration.

Let's create model which for each game tile initially value which represent level of unknowness
Each time frame to maintain model we will perform following simple rules
1. Each time increase value of unknowness by 1. Until it reach 255
2. Each visible tile reset counter to 0

Goal for curiosity is to minimize total sum of unknowness values by moving units around.


**Fear**
- Fear of visible enemies
- Wish of enemy elimitation
