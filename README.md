# Statistics-Notes

# What Is Statistics?

Statistics is a mathematical discipline concerned with:

1. Collecting data
2. Organizing data
3. Summarizing data
4. Interpreting data

It provides systematic techniques to reduce complexity and improve decision-making.
Statistics is the science of collecting, organizing, analyzing, interpreting, and presenting data so we can make sense of the world and make better decisions.
# Why Learn Statistics?

Learning statistics transforms raw, chaotic data into clear, actionable decisions. Without statistics, we rely on intuition and gut feeling; with statistics, we turn observations into predictable patterns, quantify risk, and test whether something works by chance or by design.

# Core Reasons to Learn Statistics
**Make Data-Driven Decisions:** Move from guessing ("I think this ad works") to knowing ("This ad increases conversions by 14% with 95% confidence").

**Quantify Risk & Uncertainty:** Understand variance so you don't panic over short-term fluctuations or trust an unstable process.

**Detect Patterns & Correlations:** Identify hidden relationships between variables (e.g., studying hours vs. exam scores, diet vs. blood pressure).

**Avoid Being Misled:** Recognize skewed data, cherry-picked metrics, and misleading averages presented in news or marketing.

**Practical Real-World Example: Choosing a Restaurant (Mean vs. Standard Deviation)**

Imagine you are choosing between two restaurants based on customer rating scores (out of 10) from 5 customers:<br>
**Restaurant A**: 8, 8, 8, 8, 8<br>
**Mean ($\bar{x}$):** $8.0$<br>
**Standard Deviation ($s$):** $0.0$ (Zero variation — perfectly consistent experience every time)<br>
**Restaurant B:** 2, 10, 2, 10, 16 (Note: scaled rating system where top scores vary)<br>
**Mean ($\bar{x}$)**: $8.0$<br>
**Standard Deviation ($s$)**: $6.0$ (High variation — hit-or-miss experience)<br>


# Introduction to Statistics
"So, the statistical way of thinking typically involves formulating a problem first and then collecting the data needed to solve that problem."

Simple Explanation:
1. Formulate the Problem: First, identify what problem you want to solve.
2. Collect the Data: Gather relevant data to understand the problem.
3. Analyze the Data: Apply statistical methods to analyze the collected data.
4. Draw Conclusions: Use the results to make informed decisions.
Example:

Problem: Why are students getting low marks in exams?
- Step 1: Identify the problem.
- Step 2: Collect students' marks and attendance data.
- Step 3: Analyze the data.
- Step 4: Identify the reasons for low performance.


"The machine learning way of looking at things typically says, 'Here is the data. Tell me what the data is telling you.' Many of my colleagues and I have..."

Simple Explanation:

In Machine Learning, we generally follow a data-driven approach.
1. Collect the Data: Start with the available dataset.
2. Explore the Data: Understand the patterns, trends, and relationships.
3. Build a Model: Apply machine learning algorithms.
4. Train the Model: Allow the model to learn from the data.
5. Make Predictions: Use the trained model to predict outcomes or discover insights.
Example: Student Performance Analysis

Suppose we have student data containing:
- Student attendance
- Study hours
- Assignment scores
- Previous exam marks
- Final exam results
Instead of starting with a specific problem, we explore the available data to discover patterns.

For example, we might discover that students who study more hours and maintain regular attendance tend to achieve higher marks.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/5adfbd07-9623-4ead-8e5a-7f105e7f1720" />

Simple Example for Students:
- Statistical Thinking: Why are students failing? Collect attendance, study hours, and exam marks to investigate.
- Machine Learning Thinking: Here is student data. Find patterns and predict which students are likely to fail.
  
Remember:
- Statistics: Problem → Data → Analysis → Conclusion.
- Machine Learning: Data → Learning → Model → Prediction.

The question here is my data what can you say and the statistician answers with something like what do you want to know and the business guy says but that's why i want to hire you and the statistician says but if you don't tell me what you want to know how do i know what to tell you and this goes round and round no one's happy about this entire process so there's a difference in the way these.

In this world the data is cheap and the question is expensive and you're paid for asking the right question in this world the question is cheap and the data is expensive.

1. The first is called descriptive
2. The second is called predictive
3. The third is called prescriptive

what is a descriptive problem the descriptive problem is a problem that says that this drive for me where i'm i'm losing my sales and when i'm losing my sales it just describes the problem for me it tells me where the problem is it locates
The predictive problem says look at this data and give me an idea as to what might happen or what would happen if i change this that or the other so let's suppose i do the following kind of idea i say that let me relate my sales to my prices 

<img width="1389" height="309" alt="image" src="https://github.com/user-attachments/assets/2c2d3ce5-84d8-485b-9e2c-64b7d66d70b7" />
<img width="817" height="201" alt="image" src="https://github.com/user-attachments/assets/d8f160dd-3b70-40f0-bfde-7e099365c641" />


<img width="1641" height="1261" alt="image" src="https://github.com/user-attachments/assets/2094e9e0-0adc-43c3-a636-9072454b467d" />

1. Descriptive statistics describes the data you already have. If you record the marks of all 40 students in a class and report the average (72), you are only summarizing that group.
2. Inferential statistics uses a sample to say something about a larger population. If you survey 1,000 voters and use the result to predict how the whole country will vote, you are drawing a conclusion beyond the data you measured.

Descriptive statistics
Question: What is the common age in your stats class?
Method: Calculate Mean(Ages).
Idea: You only describe the group you actually measured. If the ages in the class are 20, 22, 21, 23 and 24, the mean is 22. That number summarizes this class and says nothing beyond it.

Inferential statistics
Question: Are the ages of students in the classroom similar to the ages of the students in the university?
Idea: The class is a sample (the small circle in your sketch). The university is the population (the big circle). You use the sample to conclude something about the population, which is the arrow between them.
Example: The class mean is 22. You ask whether that is consistent with the university-wide average, say 21, or whether the class is unusually old or young.
Typical tools: hypothesis tests and confidence intervals.


# Sampling Technique
<img width="1641" height="1261" alt="image" src="https://github.com/user-attachments/assets/f90bce22-59ac-4dfb-8913-b659e7281c74" />

Definition: a sample is a subset of the population.
Example: in an exit poll, the media asks "Which party will win?"
State A diagram: the circle is the population (eligible voters, age > 18), and the x marks are the sampled voters.
Conclusion: the sample's answers are used to predict the result for the whole state.

Descriptive	Inferential
Data used	The group you measured (the class)	A sample (the class) standing in for a larger group (the university)
Goal	Summarize what you see	Draw conclusions beyond the data
Class example	The mean age of this class is 22	Is a class mean of 22 typical for the whole university?





# Data Warehouse Schema

This diagram represents the relationships between warehouse, SKU,
and event tables.

```mermaid
erDiagram
    DIM_WAREHOUSE ||--o{ DIM_SKU_WAREHOUSE : "warehouse_id"
    DIM_SKU ||--o{ DIM_SKU_WAREHOUSE : "sku_id"

    DIM_WAREHOUSE ||--o{ FACT_EVENTS : "warehouse_id"
    DIM_SKU ||--o{ FACT_EVENTS : "sku_id"

    DIM_WAREHOUSE {
        int warehouse_id PK
        string warehouse_name
    }

    DIM_SKU {
        int sku_id PK
        int supplier_id FK
        string sku_name
    }

    DIM_SKU_WAREHOUSE {
        int warehouse_id FK
        int sku_id FK
    }

    FACT_EVENTS {
        int warehouse_id FK
        int sku_id FK
        int supplier_id FK
        int event_id PK
    }
```

# Step 1: Import libraries
import numpy as np
import tensorflow as tf
import matplotlib.pyplot as plt

from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

# Step 2: Create a small dataset
hours = np.array([
    1, 2, 3, 4, 5, 6, 7, 8, 9, 10,
    1.5, 2.5, 3.5, 4.5, 5.5, 6.5, 7.5, 8.5, 9.5, 10.5
], dtype=np.float32)

# 0 = Fail, 1 = Pass
labels = (hours >= 4).astype(np.float32)

# Step 3: Split the dataset
X_train, X_test, y_train, y_test = train_test_split(
    hours.reshape(-1, 1),
    labels,
    test_size=0.25,
    random_state=42,
    stratify=labels
)

# Step 4: Build a single-layer perceptron
tf.keras.utils.set_random_seed(42)

model = tf.keras.Sequential([
    tf.keras.layers.Input(shape=(1,)),
    tf.keras.layers.Dense(1, activation="sigmoid")
])

# Step 5: Compile the model
model.compile(
    optimizer=tf.keras.optimizers.SGD(learning_rate=0.1),
    loss="binary_crossentropy",
    metrics=["accuracy"]
)

# Step 6: Train the model
history = model.fit(
    X_train,
    y_train,
    epochs=200,
    verbose=0
)

# Step 7: Evaluate the model
loss, keras_accuracy = model.evaluate(
    X_test, y_test, verbose=0
)

probabilities = model.predict(X_test, verbose=0)
predictions = (probabilities >= 0.5).astype(int).flatten()

accuracy = accuracy_score(y_test, predictions)

print("Test Loss:", round(loss, 4))
print("Test Accuracy:", round(accuracy * 100, 2), "%")

print("\nActual vs Predicted:")
for actual, predicted in zip(y_test.astype(int), predictions):
    print(f"Actual: {actual}, Predicted: {predicted}")

# Step 8: Plot the training loss curve
plt.figure(figsize=(8, 5))
plt.plot(history.history["loss"])
plt.title("Perceptron Training Loss Curve")
plt.xlabel("Epoch")
plt.ylabel("Binary Cross-Entropy Loss")
plt.grid(True)
plt.show()



Test Loss: 0.2262
Test Accuracy: 100.0 %

Actual vs Predicted:
Actual: 0, Predicted: 0
Actual: 0, Predicted: 0
Actual: 1, Predicted: 1
Actual: 1, Predicted: 1
Actual: 1, Predicted: 1


<img width="691" height="470" alt="image" src="https://github.com/user-attachments/assets/abcec196-c97e-4dfc-83cb-fd807b67ab8b" />

