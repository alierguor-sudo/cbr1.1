# Case-Based Reasoning (CBR) System

**Author:** Alier Athou Guor  
**Registration Number:** 672710  
**Course:** APT3020B  
**Date:** February 2026

## Overview

This project implements a simple yet effective **Case-Based Reasoning (CBR) system** that demonstrates how artificial intelligence can solve new problems by referencing and adapting solutions from past cases. The system predicts outcomes based on the similarity between current facts and previously experienced scenarios.

## What is Case-Based Reasoning?

Case-Based Reasoning is an AI problem-solving paradigm that works through the following approach:

1. **Retrieve** - Find past cases similar to the current problem
2. **Reuse** - Adapt the solution from the most similar past case
3. **Revise** - Modify the solution if necessary for the current context
4. **Retain** - Store the new experience for future use

## System Implementation

### Core Components

The `ColdCBR` class implements a CBR system with the following key methods:

- **`add_fact(fact)`** - Adds a current fact to the system
- **`add_case(problem_facts, outcome)`** - Stores a past case with its problem description and outcome
- **`similarity(case_problem)`** - Calculates similarity between current facts and a case by counting matching facts
- **`infer()`** - Retrieves the most similar case and returns it along with the similarity score

### Similarity Metric

The system uses **set intersection** to measure similarity:
```
Similarity Score = Number of matching facts between current situation and past case
```

The case with the highest similarity score is selected for the prediction.

## Pre-configured Scenarios

The system includes three real-world cold weather scenarios:

### Case 1: Cold with Jacket
- **Problem Facts:** "It is cold", "I have a jacket"
- **Predicted Outcome:** "I stayed completely warm"

### Case 2: Cold without Jacket
- **Problem Facts:** "It is cold", "I do not have a jacket"
- **Predicted Outcome:** "I got completely cold"

### Case 3: No Cold Weather
- **Problem Facts:** "It is not cold"
- **Predicted Outcome:** "No weather problem"

## How to Use

### Basic Usage

1. Open `CBR_System.ipynb` in Jupyter Notebook
2. Run the code cell to execute the system with default facts
3. Modify the facts in section 3 (lines 76-81) to test different scenarios
4. Run the cell again to see the predicted outcome

### Testing Different Scenarios

Edit the facts section and uncomment one of the alternatives:

```python
# Scenario 1: Default (cold with jacket)
kbs.add_fact("It is cold")
kbs.add_fact("I have a jacket")

# Scenario 2: Try this instead
# kbs.add_fact("It is cold")
# kbs.add_fact("I do not have a jacket")

# Scenario 3: Or this
# kbs.add_fact("It is not cold")
```

## Example Output

**Input:** Current facts: {'It is cold', 'I have a jacket'}
```
Current facts: {'It is cold', 'I have a jacket'}
Match score: 2
Predicted outcome: I stayed completely warm
```

## Files Included

- `CBR_System.ipynb` - Main Jupyter notebook with the implementation
- `README.md` - This documentation file

## Key Learning Points

1. **Similarity-based Reasoning** - Problems are solved based on how similar they are to past cases
2. **Set Theory** - Uses Python sets for efficient fact matching
3. **Simple yet Effective** - The system is simple to understand but demonstrates powerful AI concepts
4. **Extensibility** - Easy to add more cases, facts, or use different similarity metrics

## Potential Extensions

- Use weighted similarity scores for different fact types
- Implement case adaptation logic for more complex revisions
- Add case retention mechanisms to learn from new scenarios
- Use domain-specific similarity measures instead of simple intersection
- Integrate with a database for larger case bases

## Requirements

- Python 3.7+
- Jupyter Notebook

## Running the Code

To run this CBR system:

1. Install Jupyter: `pip install jupyter`
2. Navigate to the project directory
3. Start Jupyter: `jupyter notebook`
4. Open `CBR_System.ipynb`
5. Run the cells to execute the CBR system

---

*This project demonstrates fundamental concepts of artificial intelligence and knowledge-based systems for academic purposes.*
