# Titanic Survival Prediction — Supervised Learning


This notebook tackles the Kaggle Titanic challenge using supervised learning only. We explore the question: **what sorts of people were more likely to survive?** using features such as name/title, age, gender, and socio-economic class.

The data comes from the kaggle competition found at:
[Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic/overview)



## Key Findings
### Male passengers traveling alone (especially in 2nd and 3rd class) had the lowest survival rates.

The data reveals that male passengers traveling alone faced the worst outcomes:

- Gender disadvantage: Males were given lower priority during evacuation ("women and children first")
- Class disadvantage: Lower-class passengers (2nd and 3rd) had more limited access to lifeboats
- Social disadvantage: Traveling alone meant no family support or coordination during evacuation
### The data shows:

- Male second-class passengers traveling alone had the absolute lowest survival rate (among the worst)
- Male third-class passengers traveling alone also had extremely low survival rates
These rates are significantly lower than the overall survival rate of ~38%
Even within the same class and gender, passengers traveling WITH family had better survival rates than those alone
The combination of being male, lower class (2nd or 3rd), and traveling alone created the worst survival odds
### Why this matters for the model:

- The model learned this pattern very well, which is why it's accurate at predicting deaths
- However, the model struggles with the rare survivors from this group who defied the odds
- These rare survivors likely had unique circumstances (age, specific cabin location, etc.) that are harder to capture

See the Jupyter Notebook for more details.
