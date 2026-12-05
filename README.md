**By:** Pransh Patwa

## Introduction

When you're deciding what to cook, one of the first things you check is how long it takes. Recipe sites know this: they promote "30 minutes or less" collections everywhere. But do people actually *like* quick recipes more? This project uses recipes and reviews from [Food.com](https://www.food.com), posted between 2008 and 2018, to answer one question:

**Do recipes that take less time to make receive higher ratings than recipes that take longer?**

If they do, that tells recipe authors and recipe sites something about what home cooks value. If they don't, long recipes aren't being penalized, and the extra time may well be worth it.

The data has **83,782 recipes** and **731,927 user interactions** (ratings and reviews). The columns most relevant to the question:

| Column | Description |
|---|---|
| `minutes` | Minutes to prepare the recipe |
| `rating` | Star rating (1–5) a user gave the recipe; averaged per recipe into `avg_rating` |
| `n_steps` | Number of steps in the recipe |
| `n_ingredients` | Number of ingredients in the recipe |
| `nutrition` | Calories, total fat, sugar, sodium, protein, saturated fat, and carbohydrates (all but calories in % daily value) |
| `tags` | Food.com tags for the recipe, such as `desserts` or `30-minutes-or-less` |
| `steps` | The recipe's instructions, one string per step |
| `submitted` | Date the recipe was posted |

## Data Cleaning and Exploratory Data Analysis

To get one clean table with one row per recipe, I:

1. **Left merged the recipes with the interactions,** so every recipe is kept, even one with no reviews.
2. **Replaced ratings of 0 with missing values.** Food.com's stars run from 1 to 5; a 0 is recorded when someone writes a review without choosing any stars. Many of these "0" reviews are glowing ("the entire family loved it!"), so treating 0 as a real score would unfairly drag averages down.
3. **Computed each recipe's average rating** (and number of ratings) and added it back to the recipes table.
4. **Split the `nutrition` column** (stored as text that looks like a list) into seven numeric columns, and turned the tags, steps, and ingredients into real lists.
5. **Marked the one recipe listing 0 minutes as missing,** since 0 isn't a real preparation time. I kept the very long recipes (homemade liqueurs and vanilla extract really do take months).
6. **Grouped cooking times into categories** using Food.com's own cut-offs: 15 minutes, 30 minutes, 1 hour, and 4 hours.

The first few rows of the cleaned table (selected columns):

| name                                 |   minutes | time_category   |   n_steps |   n_ingredients |   calories |   avg_rating |
|:-------------------------------------|----------:|:----------------|----------:|----------------:|-----------:|-------------:|
| 1 brownies in the world    best ever |        40 | 31–60 min       |        10 |               9 |      138.4 |            4 |
| 1 in canada chocolate chip cookies   |        45 | 31–60 min       |        12 |              11 |      595.1 |            5 |
| 412 broccoli casserole               |        40 | 31–60 min       |         6 |               9 |      194.8 |            5 |
| millionaire pound cake               |       120 | 1–4 hours       |         7 |               7 |      878.3 |            5 |
| 2000 meatloaf                        |        90 | 1–4 hours       |        17 |              13 |      267   |            5 |

<iframe src="assets/cooking-time-distribution.html" width="820" height="500" frameborder="0"></iframe>

Cooking time is strongly right-skewed. The median recipe takes 35 minutes, about 44% of recipes take 30 minutes or less, and spikes at round numbers (20, 30, 60 minutes) show that contributors round their estimates.

<iframe src="assets/rating-by-cooking-time.html" width="820" height="500" frameborder="0"></iframe>

Recipes that take 15 minutes or less have the highest mean rating (4.67 stars), and recipes over 4 hours have the lowest (4.56). Ratings are packed close to 5 stars (59% of rated recipes average a perfect 5), so even small gaps like this are worth testing.

### Interesting Aggregates

| time_category   |   recipes |   mean_rating |   share_perfect_5 |   median_steps |   median_ingredients |   median_calories |
|:----------------|----------:|--------------:|------------------:|---------------:|---------------------:|------------------:|
| 15 min or less  |     16679 |         4.671 |             0.611 |              5 |                    6 |             199.4 |
| 16–30 min       |     20632 |         4.623 |             0.578 |              9 |                    9 |             283.3 |
| 31–60 min       |     25416 |         4.607 |             0.575 |             10 |                   10 |             335.4 |
| 1–4 hours       |     16625 |         4.629 |             0.612 |             12 |                   10 |             388.6 |
| Over 4 hours    |      4429 |         4.555 |             0.543 |              9 |                    9 |             367.5 |

Up to the 1–4 hour group, longer recipes are more complex (more steps and ingredients) and higher in calories. Recipes over 4 hours break the pattern: they have *fewer* steps than 1–4 hour recipes, because many of them are mostly waiting (marinating, slow cooking, steeping). That group also has the lowest mean rating and the lowest share of perfect 5-star averages.

## Assessment of Missingness

Three columns of the cleaned table have missing values: `name` (1 recipe), `description` (70 recipes), and `avg_rating` (2,609 recipes).

**NMAR analysis.** I believe the individual `rating` column (before averaging) is likely **NMAR**. A rating is missing when a user writes a review without picking any stars, and whether someone picks stars plausibly depends on the rating they *would* have given. Someone who had a mediocre experience, or who changed the recipe so much that rating it feels unfair, may leave a comment instead of a low score. Someone asking a question before cooking has no rating to give yet. To make this missingness explainable by observed data (MAR), I'd want to know **whether each reviewer actually made the recipe** and a **sentiment score for each review**.

**Missingness dependency.** I tested whether the missingness of `avg_rating` (recipes that were never rated) depends on other columns. Each permutation test used the absolute difference in the column's mean between unrated and rated recipes as its test statistic, with 5,000 shuffles and a 0.05 significance level.

- **Number of steps (`n_steps`): depends.** Unrated recipes have 11.55 steps on average, compared with 10.06 for rated recipes. None of the 5,000 shuffles produced a gap that large (p < 0.0002). Complicated recipes are made less often, so fewer of them ever get rated.
- **Sodium (`sodium_pdv`): does not depend.** Unrated and rated recipes average 28.60% and 28.95% of daily sodium, and a gap that large is common under random shuffling (p = 0.87).

<iframe src="assets/missingness-steps.html" width="820" height="500" frameborder="0"></iframe>

The distribution of steps for unrated recipes is shifted to the right of the rated recipes' distribution.

<iframe src="assets/missingness-sodium.html" width="820" height="500" frameborder="0"></iframe>

For sodium, the observed difference (0.35) sits in the middle of the differences produced by chance.

Because unrated recipes lean complex (and complex recipes take longer), the rated recipes used in the hypothesis test below lean slightly toward simpler, quicker ones. Only 3% of recipes are unrated, so this is unlikely to change the conclusion.

## Hypothesis Testing

Is the gap between quick and longer recipes real, or could it have come from random chance? I split recipes at 30 minutes (Food.com's "30-minutes-or-less" cut-off) and ran a permutation test.

- **Null hypothesis:** Quick recipes (30 minutes or less) and longer recipes (over 30 minutes) have the same distribution of average ratings; the observed difference is due to random chance.
- **Alternative hypothesis:** Quick recipes have higher average ratings than longer recipes.
- **Test statistic:** mean average rating of quick recipes minus mean average rating of longer recipes. The alternative points in one direction, so a signed difference fits.
- **Significance level:** 0.05.

The observed difference is **0.035 stars**. None of 10,000 random shufflings of the quick/longer labels produced a difference that large, so the **p-value is below 0.0001** and I **reject the null hypothesis**.

<iframe src="assets/hypothesis-test.html" width="820" height="500" frameborder="0"></iframe>

The data are consistent with quick recipes being rated higher than longer ones. But the gap is small, and this is observational data, so it doesn't show that cooking time *causes* higher ratings. Quick recipes are also simpler, and simpler recipes may have fewer ways to go wrong.

## Framing a Prediction Problem

I'll predict **whether a recipe can be made in 30 minutes or less**. This is a **binary classification** problem, with the response variable `is_quick` (`minutes` ≤ 30). It follows from the hypothesis test: if quick recipes are rated higher, it's useful to know which recipes are quick, for example to flag a recipe whose listed time looks off.

The model only uses information available when a recipe is submitted: its steps, ingredients, nutrition, and tags. It excludes Food.com's time tags (like `30-minutes-or-less`), which are generated from the cooking time itself, and ratings, which only arrive after a recipe is posted.

I evaluate models with the **F1-score**. The classes are somewhat imbalanced (45% quick), and both kinds of mistakes matter: calling a two-hour recipe "quick" frustrates a cook in a hurry, and missing quick recipes hides them from people looking for them.

## Baseline Model

The baseline is a **logistic regression** built in a single `sklearn` `Pipeline`, with three features:

| Feature | Type | Encoding |
|---|---|---|
| `n_steps` | Quantitative | Used as-is |
| `n_ingredients` | Quantitative | Used as-is |
| `course` (from `tags`: dessert, main dish, side dish, …) | Nominal | One-hot encoded |

On a held-out test set (20% of recipes), the baseline reaches an **F1-score of 0.65** and **accuracy of 0.71**, compared with 0.55 accuracy for always guessing "not quick." Training and test scores are nearly identical, so the model isn't overfitting. It's *underfitting*: counts of steps and ingredients can't tell a 10-minute salad from a dish that bakes for an hour. It's a reasonable start, but not yet a good model.

## Final Model

The baseline knows how *much* a recipe asks of the cook, but not how *long* each part takes: a 3-step pot roast and a 3-step salad look the same to it. The final model keeps the baseline's features and adds features that describe the cooking process:

- **Time written in the steps (`stated_minutes`).** Contributors write the slow parts into the instructions ("bake for 45 minutes", "chill 2 hours"). Adding up every time mentioned in the steps is the most direct evidence of total time available when a recipe is posted. For a range I take the upper end, and "overnight" counts as 8 hours.
- **Waiting-step flags.** Words like *marinate*, *chill*, *freeze*, *rise*, *soak*, and *slow cooker*. Many slow recipes are slow because of one unattended step that takes a single line to describe, and its duration isn't always written down.
- **Instruction length in words (`n_words`).** Long, detailed instructions usually mean more hands-on work. The number of steps misses this, because some contributors cram a whole recipe into one or two long steps.
- **Calories.** Full meals tend to be higher in calories and take longer than drinks, dips, and dressings.

**Model and tuning.** I used a **random forest**, because the relationship is full of thresholds and interactions. A recipe that says "overnight" is slow no matter how few steps it has, and decision trees capture rules like that directly. I tuned three hyperparameters with `GridSearchCV` (3-fold cross-validation on the training set, scored by F1):

- `max_depth`: 10, 20, or unlimited;
- `min_samples_leaf`: 1, 5, or 10;
- `n_estimators`: 100 or 200.

The best combination was **`max_depth=20`, `min_samples_leaf=5`, `n_estimators=200`**.

**Results.** On the same test set as the baseline, the final model reaches an **F1-score of 0.80** (baseline: 0.65) and **accuracy of 0.82** (baseline: 0.71).

<iframe src="assets/confusion-matrix.html" width="820" height="500" frameborder="0"></iframe>

The two kinds of errors are balanced. When the model calls a recipe quick, it's right 80% of the time (precision), and it finds 81% of the recipes that really are quick (recall).

## Fairness Analysis

Does the final model work equally well for **desserts** (Group X) and **main dishes** (Group Y), the two largest course types? They're made in very different ways: desserts bake, set, and chill, while main dishes simmer, roast, and marinate.

- **Evaluation metric: precision.** Among recipes the model labels "quick", what share really are quick? This is what a cook in a hurry relies on.
- **Null hypothesis:** The model is fair. Its precision for desserts and main dishes is roughly the same, and any difference is due to random chance.
- **Alternative hypothesis:** The model is unfair. Its precision for desserts is different from its precision for main dishes.
- **Test statistic:** absolute difference in precision between the two groups.
- **Significance level:** 0.05.

The model's precision is **0.724 for desserts** and **0.741 for main dishes**, a gap of 0.017. A gap at least that large appeared in 38% of 10,000 random shufflings of the group labels, so the **p-value is 0.38** and I **fail to reject the null hypothesis**.

<iframe src="assets/fairness-test.html" width="820" height="500" frameborder="0"></iframe>

The data are consistent with the model being equally precise for desserts and main dishes. That doesn't prove the model is fair; it means I found no evidence of a difference between these two groups.
