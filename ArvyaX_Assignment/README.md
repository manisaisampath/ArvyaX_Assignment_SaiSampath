# ArvyaX ML Assignment

## Understanding the Problem

This assignment is not just about predicting emotions. The main goal is to build a system that can actually understand a user's state and then guide them.

The input data is quite messy — short journal entries, missing values, and sometimes even conflicting signals (like calm text but high stress). So instead of treating this as a simple classification task, I approached it as a system design problem.

---

## My Approach

I divided the solution into three main parts:

1. Understanding (emotion + intensity prediction)
2. Decision making (what the user should do and when)
3. Handling uncertainty (because predictions are not always reliable)

For prediction, I used machine learning models. But for decision making, I used a rule-based system because it gives more control and makes the system more interpretable.

---

## Pipeline Overview

The system works in the following steps:

* Clean and preprocess the text
* Handle missing values in metadata
* Convert text into numerical features using TF-IDF
* Combine text features with metadata (like sleep, stress, energy)
* Predict emotional state using Logistic Regression
* Predict intensity using Random Forest
* Calculate confidence of prediction
* Pass everything into a decision engine to generate actions

---

## Features Used

I used both text and metadata because relying only on text is not enough in real-world scenarios.

Text:

* Journal reflections (TF-IDF)

Metadata:

* sleep_hours
* stress_level
* energy_level
* duration
* time_of_day
* previous_day_mood
* ambience_type
* face_emotion_hint
* reflection_quality

I noticed that metadata becomes especially useful when the text is short or unclear.

---

## Model Choices

For emotion prediction, I used Logistic Regression. It is simple, fast, and works well with text features.

For intensity prediction, I used Random Forest since emotional intensity is not linear and depends on multiple factors.

---

## Decision Logic

This is the most important part of the system.

Instead of blindly using ML outputs, I designed rules based on real-world reasoning.

Some examples:

* If stress is very high → suggest immediate calming (like breathing)
* If energy is low → suggest rest
* If user is focused and has high energy → suggest deep work
* If anxious → suggest grounding within 15 minutes

The goal was to make suggestions feel practical and useful.

---

## Handling Uncertainty

I used prediction probabilities to estimate confidence.

I reduce confidence in cases like:

* Very short text ("ok", "fine")
* Conflicting signals (happy text but high stress)
* Noisy inputs

If confidence is low, I mark the prediction as uncertain.

---

## Ablation Insight

I compared:

* Text-only model
* Text + metadata model

The second one performed better, especially in difficult cases.

This shows that context matters a lot.

---

## Challenges Faced

* Many texts were vague or unclear
* Some inputs had missing values
* Emotional labels can be subjective
* Conflicting signals made prediction harder

---

## How to Run

Install dependencies:
pip install pandas numpy scikit-learn scipy

Run:
python main.py

This will generate predictions.csv.

---

## Final Thoughts

This assignment helped me understand that real-world ML is not just about accuracy.

It’s more about:

* handling messy data
* making meaningful decisions
* and designing systems that are actually useful
