# Scam Detective

A hybrid recruitment fraud detection system combining machine learning with modern Hong Kong scam warning signs.

## Interactive Demo

![Scam Detective Demo](images/demo_screenshot.png)

## Project Objectives

- Detect historical recruitment fraud using machine learning.
- Investigate whether modern Hong Kong scam rules can complement historical ML models.
- Evaluate detection performance, false positives and system limitations.

## Dataset

- Historical dataset: EMSCAD (17,880 original records)
- Modern HK evidence: 5 case summaries from 3 sources
- Synthetic evaluation: 20 controlled scenarios

## Methodology

1. Data cleaning and exploratory data analysis
2. Duplicate and near-duplicate detection
3. Stratified group-based data splitting
4. TF-IDF feature extraction
5. Logistic Regression with class weighting
6. Threshold optimisation
7. Evidence-based rule engine
8. Hybrid detection using OR logic
9. Functional and regression testing
10. Interactive Gradio demo

## System Architecture

![System Architecture](images/architecture.png)

The system combines historical machine learning with
modern Hong Kong scam detection rules using OR logic.

## Historical Test Results

| Method | Precision | Recall | F1-score | F2-score |
|---|---:|---:|---:|---:|
| Baseline ML | 62.86% | 77.46% | 69.40% | 74.02% |
| Weighted ML | 66.47% | 80.99% | 73.02% | 77.60% |
| Rule-only | N/A | 0% | 0% | 0% |
| Hybrid | 66.47% | 80.99% | 73.02% | 77.60% |

## Synthetic Evaluation

| Method | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Baseline ML | 57.14% | 40% | 47.06% |
| Weighted ML | 57.14% | 40% | 47.06% |
| Rule-only | 75% | 60% | 66.67% |
| Hybrid | 54.55% | 60% | 57.14% |

## Key Findings

- Class-weighted ML achieved 97.31% historical test accuracy.
- Hybrid detection improved synthetic recall from 40% to 60%.
- Hybrid detection introduced additional false positives.
- Rule-only detection performed best on the synthetic scenarios.
- Combining ML and rules does not guarantee better overall performance.

## Software Testing

- 12 rule engine tests passed after defect correction.
- 4 integration tests passed.
- Confirmation and regression testing were performed.
- False-positive and false-negative analysis was conducted.

## Technology Stack

Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Regex, Gradio and Google Colab.

## How to Run

1. Open Scam_Detective.ipynb in Google Colab.
2. Run all notebook cells in sequence.
3. Launch the Gradio interface.
4. Enter a recruitment advertisement for analysis.

## Limitations

- Limited modern Hong Kong evidence.
- Synthetic scenarios are not independent real-world validation data.
- Limited English-only rule coverage.
- Real-world modern Hong Kong performance remains unknown.
- ML scores are not calibrated fraud probabilities.

## Disclaimer

This project is a research prototype, not a production-ready fraud detection service.
