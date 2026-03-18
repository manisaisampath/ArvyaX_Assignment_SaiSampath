# Error Analysis

I manually looked at some incorrect predictions to understand where the model fails.

---

## 1. Very Short Text

Example: "ok"

The model struggles here because there is almost no information in the text.

Fix:
Reduce confidence and rely more on metadata.

---

## 2. Ambiguous Text

Example: "I’m fine"

This can mean different things depending on context. The model often predicts neutral, but the actual label might be sad.

Fix:
Use previous mood and stress level to improve understanding.

---

## 3. Conflicting Signals

Example: "I feel calm but also stressed"

Here, text says calm but stress level is high.

Fix:
Balance text and metadata instead of trusting one completely.

---

## 4. Noisy / Informal Language

Example: "idk what’s going on lol"

Slang and informal language confuse the model.

Fix:
Better preprocessing or using embeddings could help.

---

## 5. Missing Values

Some rows had missing sleep or mood data.

Fix:
Used median for numerical values and "unknown" for categorical.

---

## 6. Overlapping Emotions

Example: "slightly anxious but okay"

The model predicts only one label, but emotions are not always single.

Fix:
Multi-label classification could improve this.

---

## 7. Wrong Intensity

Sometimes intensity is predicted too low or too high.

Reason:
Model doesn’t fully capture emotional strength from text.

Fix:
Use keyword-based signals like "very", "extremely".

---

## 8. Incorrect Metadata

Sometimes face emotion hint may not match text.

Fix:
Avoid over-relying on a single feature.

---

## 9. Time Context Ignored

Same emotion at night vs morning should lead to different actions.

Fix:
Improve decision engine with stronger time-based rules.

---

## 10. Label Noise

Some labels may not be perfectly accurate.

Fix:
Use more robust models or smoothing techniques.

---

## Overall Insight

Most errors happen due to:

* lack of clear information
* conflicting inputs
* subjective labels

Improving context understanding is key.
