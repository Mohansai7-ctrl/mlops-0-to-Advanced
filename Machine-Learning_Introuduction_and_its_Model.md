# Introuduction

### What Is Machine Learning?

We need to think of machine learning as teaching a computer to learn patterns from data instead of programming every rule manually.

With normal programming, you write rules yourself.
With machine learning, you give the computer examples, and it figures out the rules.

Example: Metals Prediction

Suppose you want a system that predicts whether a metal is Gold, Titanium, or Diamond based on features like:

Metal Strenth

Metal Density

Metal Color

Metal Price

You could try writing if-else conditions — but it's nearly impossible to capture every pattern.

Instead, you give the computer:

150 Metal samples

Each sample has its own properties.

Each sample has the correct Metal label

The machine learning algorithm then learns the relationship between properties and metals.

That learned relationship is called a model.

### What Is a Model?

A model is the final output of machine learning.

It is not the data.
It is not the algorithm.
It is the pattern the algorithm learned from the data.

Think of the model as:

A mathematical function the computer created

It takes inputs (flower properties/characteristics)

It outputs predictions (species)

Example: Metal Prediction Model

After training, the model may learn things like:

If Metal Density/Strength is very small, it's likely Diamond.

If Metal Price is high and color is yellow, it’s probably Gold.

You never coded these rules.
The algorithm found them automatically based on the training data.

When you pass a new metal’s properties/charecteristics into the model:

Input: Metal Density = 19.32, Metal Colore = Yellow  
Output: Metal = Gold


The model is simply applying what it learned earlier.