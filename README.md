**By:** (Pransh Patwaxxxxxxxxx)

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
| `submitted` | Date the recipe was posted |

## Data Cleaning and Exploratory Data Analysis

To get one clean table with one row per recipe, I:

1. **Left merged the recipes with the interactions,** so every recipe is kept, even one with no reviews.
2. **Replaced ratings of 0 with missing values.** Food.com's stars run from 1 to 5; a 0 is recorded when someone writes a review without choosing any stars. Many of these "0" reviews are glowing ("the entire family loved it!"), so treating 0 as a real score would unfairly drag averages down.
3. **Computed each recipe's average rating** (and number of ratings) and added it back to the recipes table.
4. **Split the `nutrition` column** (stored as text that looks like a list) into seven numeric columns, and turned the tags, steps, and ingredients into real lists.
5. **Marked the one recipe listing 0 minutes as missing,** since 0 isn't a real preparation time. I kept the very long recipes (homemade liqueurs and vanilla extract really do take months).
6. **Grouped cooking times into categories** using Food.com's own cut-offs: 15 minutes, 30 minutes, 1 hour, and 4 hours.

<iframe src="assets/cooking-time-distribution.html" width="820" height="500" frameborder="0"></iframe>

Cooking time is strongly right-skewed. The median recipe takes 35 minutes, about 44% of recipes take 30 minutes or less, and spikes at round numbers (20, 30, 60 minutes) show that contributors round their estimates.

<iframe src="assets/rating-by-cooking-time.html" width="820" height="500" frameborder="0"></iframe>

Recipes that take 15 minutes or less have the highest mean rating (4.67 stars), and recipes over 4 hours have the lowest (4.56). Ratings are packed close to 5 stars (59% of rated recipes average a perfect 5), so even small gaps like this are worth testing.

## Assessment of Missingness

*Coming soon.*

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

*Coming soon.*

## Fairness Analysis

*Coming soon.*
