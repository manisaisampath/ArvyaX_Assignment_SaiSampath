# Edge Deployment Plan

## Goal

The goal is to run this system on a mobile device without relying on external APIs.

---

## Model Choice

I used lightweight models:

* Logistic Regression for emotion
* Random Forest for intensity

These are small and fast enough to run locally.

---

## Optimization

To make it suitable for mobile:

* Reduce TF-IDF features (3000 → 1000)
* Store models efficiently
* Avoid heavy computations

---

## Performance

* Prediction time is very low (under 100ms)
* Can work in near real-time

---

## Trade-offs

* Slight drop in accuracy
* But faster and works offline

---

## Benefits

* No internet required
* Better privacy
* Faster response

---

## Handling Real-World Issues

* Missing values are handled
* Short text is handled using confidence reduction
* Noisy input still produces reasonable output

---

## Final Thought

This system can realistically be deployed on-device with some optimizations, making it practical for real-world use.
