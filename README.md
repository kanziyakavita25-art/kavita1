## Project on Fifa20 with the use of Clustering 
## Clustering  

Clustering is an unsupervised approach which finds a structure/pattern in a collection of unlabeled data.
A cluster is a collection of objects which are “similar” amongst themselves and are “dissimilar” to the objects belonging to a different cluster. is an unsupervised approach which finds a structure/pattern in a collection of unlabeled data.
A cluster is a collection of objects which are “similar” amongst themselves and are “dissimilar” to the objects belonging to a different cluster.

## 2. Domain Analysis: Sports Analytics (FIFA 20 Football Data)

### Overview
The domain of this project is **Sports Analytics**, specifically focusing on football (soccer). The dataset is derived from **FIFA 20**, a football simulation video game developed by EA Sports. The player data represents both real-world footballer attributes and their simulated in-game performance, used primarily in the game’s **Career Mode**.

---

### Understanding the FIFA 20 Dataset
- The data contains information about **players’ physical and mental attributes**, **positional ratings**, and **performance metrics**.
- These attributes are rated between **1 and 99**, reflecting how good a player is at each skill (e.g., Dribbling, Passing, Shooting).
- The dataset is useful for making comparisons across players, positions, countries, and even historical performance across FIFA versions.

---

### Key Football Concepts

#### Player Positions
| Position Code | Role |
|---------------|------|
| ST            | Striker – Main goal scorer |
| RW / LW       | Right/Left Winger – Flanks, dribbling, crossing |
| CF / CAM      | Center Forward / Attacking Midfielder – Creating chances |
| CM / CDM      | Midfielders – Ball control and distribution |
| CB / RB / LB  | Defenders – Preventing goals |
| GK            | Goalkeeper – Saves and defensive control |

#### Important Player Attributes
| Attribute       | Meaning |
|----------------|---------|
| Finishing       | Accuracy in scoring goals |
| Sprint Speed    | Maximum running speed |
| Acceleration    | How quickly a player reaches max speed |
| Dribbling       | Ball control while moving |
| Strength        | Physical power and body control |
| Vision          | Ability to find teammates for passing |
| Ball Control    | Smooth ball handling |
| Shot Power      | Force behind a shot |
| Agility         | Quickness and responsiveness |
| Potential       | Maximum expected skill in future |
| Overall         | Current general ability |

---

### Business & Analytical Relevance

| Question | Importance |
|----------|------------|
| Which countries produce the most players? | Helps in talent scouting and national investment decisions. |
| At what age do players stop improving? | Useful for career and contract planning. |
| Who gets paid more: Striker, RW, or LW? | Informs salary and budgeting strategies. |
| How do player skills cluster together? | Assists in team formation and strategy planning. |

---

### Real-World Use Cases of This Domain
- **Scouting & Recruitment**: Identifying promising players based on skill clusters.
- **Performance Analysis**: Determining peak age and top-performing countries.
- **Market Value Prediction**: Understanding wage distribution across positions.
- **Game Design Tuning**: Adjusting skill importance across FIFA game versions.

---

### "Potential" vs "Overall" - Why it Matters
- **Overall** = Current level of performance.
- **Potential** = Maximum future level a player can reach.
- In scouting and team building, **high potential players** are valuable investments even if their current overall is low.

---

### Why This Domain Suits Machine Learning
- Rich, structured, and numeric data.
- Clear goals and patterns (e.g., skill similarity, country dominance).
- Easily visualized relationships (age vs rating, skills vs wages).
- Supports clustering, classification, regression, and time-series trends.

---

This analysis sets the foundation for building data-driven insights into football performance and player valuation using machine learning techniques.
