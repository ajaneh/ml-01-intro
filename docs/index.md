# Project Documentation


# Project 2

## Project Overview
The goal of this project was to predict Survival on the Titanic with LogisticRegression

### Phase 4
My technical edit in Phase 4 was starting my custom project. I created a new notebook and loaded in Seaborn's Titanic dataset.

## Phase 5

### Basis and Data

The Titanic dataset contained 891 instances, with 15 features. The features were: survived	pclass	sex	age	sibsp	parch	fare	embarked	class	who	adult_male	deck	embark_town	alive	alone
### Features

Age (in years) had a minimum of .42, a median of 28, and a maximum of 80.Age was missing 177 values, these values were filled in with the median age. "Deck" was missing 688 values, these values were filled in with the mode since it was a categorical string.
The non-numeric features converted were sex, embark_town, and class. PClass was mapped so that "First"" class had the highest number (3) and Third class assigned to (1).

An initial correlation matrix showed the strongest correlations to surviving to be the fare and 'parch'(the number of parents and children on board)


Family size was calculated by adding the numbers of parents and children, siblings and spouses, and 1 to account for the passenger. Family size might be an important factor because it could affect how much help a person had or also how much of a hinderance trying to help more people could be. If the movie is a reliable reference this could also affect the "woman and children" lifeboat priority.
![Adult Male](images/AdultD.png)

### Modeling Approach
The model included age, fare, passenger class, gender, and family size.
These were selected since they had shown a strong correlation.
![Correlation Matrix](images/Corr.png)


LogisticRegression was used since Survived was a binary target
The model had an accuracy score of 79.89%. The class distributions from the full set, training set, and test set were compared to see if the class ratios were close.

Train size: 712
Test size: 179
Original Class Distribution:
 survived
0    0.616162
1    0.383838

Train Set Class Distribution:
 pclass
3    0.557584
1    0.233146
2    0.209270

Test Set Class Distribution:
 pclass
3    0.525140
1    0.279330
2    0.195531

### Evaluation and Results
The model coefficients provided the feature weight, and it seems like gender had the biggest impact. Although this is expected from previous plots, it's surprising to see that it's the main driving factor. Since men were assigned a 0 and woman a 1 it's possible that the values may have skewed the model.

![Feature Weight](images/FeatureW.png)

The confusion matrix is in line with the accuracy score but it shows the predictions skewed more towards "Did not survive" (more false negatives)

![Confusion Matrix](images/ConfusionMatrix.png)


## Next Steps
This project was a good way to start reading and understanding SciKit documentation. Please refer to the notebook to see even more plots and further model tests using different training split. In the future I could refine the features and model. This project be applied to solve almost any simple binary prediction.
