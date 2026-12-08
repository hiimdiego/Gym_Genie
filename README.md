## GymGenie Demo Video
[Watch the GymGenie Demo Video](https://mediaspace.illinois.edu/media/t/1_3qww61t8)

# GymGenie

**A personalized, equipment-aware workout recommendation system powered by Information Retrieval and Text Mining.**

GymGenie is a web application designed to make fitness more accessible and flexible by generating personalized workouts based on users' available equipment, target muscle groups, experience levels, and workout preferences.

Whether you're training at a fully equipped gym, traveling, or exercising at home, GymGenie helps you discover suitable exercises and build workouts that adapt to your environment.

## Overview

Traditional workout plans often depend on specific machines or equipment, making them difficult to follow when access to those resources changes.

GymGenie addresses this problem through an exercise recommendation system that combines structured filtering, text-based information retrieval, relevance ranking, and workout generation.

Users can customize workouts based on:

- **Available Equipment:** Select the machines, weights, or other equipment currently accessible.
- **Target Muscle Groups:** Choose one or more muscle groups.
- **Experience Level:** Select beginner, intermediate, or advanced.
- **Exercise Category:** Choose strength, stretching, cardio, Olympic lifting, plyometrics, or all categories.
- **Workout Duration:** Specify the available workout time.
- **Number of Exercises:** Choose the desired workout size.
- **Ranking Algorithm:** Select Rule-Based, TF-IDF, or Hybrid ranking.

GymGenie retrieves compatible exercises from the RepDB dataset, ranks them according to relevance, and assembles personalized strength-training workouts.

## Key Features

### Interactive Workout Customization

GymGenie provides a Streamlit interface where users can specify their workout preferences and generate recommendations.

### Equipment-Aware Exercise Filtering

Exercises are filtered based on equipment availability, including additional equipment requirements. Exercises requiring unavailable equipment are excluded from the initial recommendations.

### Muscle Group and Difficulty Filtering

GymGenie identifies exercises targeting the requested muscle groups and removes exercises exceeding the user's selected experience level.

### Personalized Exercise Recommendations

The recommendation engine supports three ranking approaches:

- Rule-Based Ranking
- TF-IDF Ranking with Cosine Similarity
- Hybrid Ranking

Users can choose which method to apply when generating recommendations.

### Personalized Workout Generation

GymGenie assembles structured strength-training workouts from ranked exercise recommendations.

The workout generator:

- Prioritizes exercises targeting requested muscle groups.
- Encourages coverage of multiple selected muscle groups.
- Avoids repeated exercise variations using movement-family detection.
- Generates sets, repetitions, and rest periods.
- Assigns time-based prescriptions to identified static holds.
- Estimates workout duration, including rest and transitions.
- Respects the selected estimated workout time limit.

Workout durations and exercise prescriptions are approximate.

### Exercise Substitutions

Users can find alternative exercises when their available equipment changes.

The substitution system filters candidates by equipment requirements, experience level, exercise category, and primary muscle overlap.

Compatible alternatives are ranked using:

- Primary muscle similarity
- TF-IDF text similarity
- Movement-family similarity
- Exercise mechanic similarity

Users can replace exercises in their current workout without regenerating the entire routine.

### Saved Workouts

GymGenie uses SQLite for local workout storage.

Users can:

- Save generated workouts with custom names.
- View previously saved workouts.
- Reload saved exercises and workout preferences.
- Modify loaded workouts using exercise substitutions.
- Save modified workouts as new entries.
- Delete saved workouts.

Saved workouts remain available across local application restarts.

## How It Works

GymGenie follows an Information Retrieval and workout-generation pipeline.

1. **User Input:** Users specify available equipment, target muscle groups, experience level, exercise category, available time, and desired exercise count.
2. **Exercise Filtering:** The system applies equipment, muscle, and difficulty constraints to identify compatible exercise candidates.
3. **Text Preprocessing:** Exercise names, descriptions, muscle information, equipment metadata, difficulty, categories, synonyms, tags, and goals are combined into searchable text representations.
4. **TF-IDF Feature Extraction:** The exercise corpus is transformed into numerical representations using Term Frequency–Inverse Document Frequency (TF-IDF).
5. **Relevance Ranking:** Compatible exercises are ranked using Rule-Based, TF-IDF, or Hybrid scoring.
6. **Workout Generation:** For strength workouts, GymGenie selects exercises using relevance, muscle coverage, movement variety, and estimated time constraints.
7. **Exercise Substitution:** When equipment availability changes, users can retrieve and select suitable replacement exercises.
8. **Workout Storage:** Users can save and reopen workouts through the local SQLite database.

## Information Retrieval and Text Mining

GymGenie applies techniques from both Information Retrieval and Text Mining.

### Information Retrieval

The system retrieves and ranks relevant exercises from a structured collection. Its IR functionality includes:

- Constraint-based candidate filtering
- Query construction from selected muscle groups
- TF-IDF document representation
- Cosine similarity ranking
- Rule-Based relevance scoring
- Hybrid relevance scoring
- Retrieval of compatible exercise substitutions

### Text Mining and Feature Extraction

GymGenie preprocesses natural-language exercise information to construct searchable representations.

The text-processing pipeline uses:

- Text cleaning and missing-value handling
- Combining multiple text and metadata fields
- Tokenization through scikit-learn's TF-IDF vectorizer
- English stop-word removal
- Unigram and bigram extraction
- Sublinear term-frequency scaling
- TF-IDF feature weighting

These text-derived features support the retrieval and ranking of exercise recommendations.

The current implementation focuses on text feature extraction for retrieval rather than standalone tasks such as topic modeling or document clustering.

## Recommendation Approach

GymGenie implements three recommendation algorithms in `src/ranking.py`.

### 1. Rule-Based Ranking

Rule-Based Ranking uses muscle-group relevance to determine how closely an exercise matches the user's requested muscles.

| Muscle Match | Score |
|---|---:|
| Primary muscle match | 1.00 |
| Secondary muscle match | 0.35 |
| No match | 0.00 |

Scores are averaged across the requested muscle groups. Equipment and experience-level compatibility are enforced through filtering before ranking.

### 2. TF-IDF and Cosine Similarity

TF-IDF converts exercise text into numerical feature vectors. GymGenie uses scikit-learn's `TfidfVectorizer` with English stop-word removal, unigrams and bigrams, and sublinear term-frequency scaling.

A textual query is constructed from the user's selected muscle groups and corresponding muscle terms. Cosine similarity compares the query vector with exercise vectors and produces a text relevance score.

### 3. Hybrid Ranking

Hybrid Ranking combines structured muscle relevance with text similarity:

**Hybrid Score = 0.75 × Muscle Score + 0.25 × TF-IDF Score**

This combines the two retrieval signals rather than relying entirely on one approach.

After ranking, the workout generator applies additional selection rules for muscle coverage, movement diversity, equipment utilization, and estimated duration.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Application and recommendation logic |
| Streamlit | Interactive web interface |
| Pandas | Exercise data processing and evaluation |
| NumPy | Numerical utilities |
| scikit-learn | TF-IDF feature extraction and cosine similarity |
| SQLite | Local workout storage |
| Git & GitHub | Version control and team collaboration |
| RepDB | Exercise dataset |

## Project Structure

```text
Gym_Genie/
├── app.py
├── data/
│   ├── free.en.json
│   └── gymgenie.db
├── src/
│   ├── __init__.py
│   ├── data_loader.py
│   ├── exercise_filter.py
│   ├── ranking.py
│   ├── workout.py
│   ├── substitutions.py
│   ├── database.py
│   └── evaluation.py
├── evaluation/
│   ├── automated_results.csv
│   └── automated_summary.csv
├── requirements.txt
├── .gitignore
└── README.md
```

The exercise dataset and SQLite database are local files and are not required to be committed to the repository.

## Getting Started

### Prerequisites

- Python 3
- Git
- pip

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/hiimdiego/Gym_Genie.git
cd Gym_Genie
```

**2. Create a virtual environment**

```bash
python -m venv .venv
```

**3. Activate the virtual environment**

macOS / Linux:

```bash
source .venv/bin/activate
```

Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

**4. Install dependencies**

```bash
python -m pip install -r requirements.txt
```

**5. Download and set up the exercise dataset**

The exercise dataset is not included in the GitHub repository and must be obtained separately.

Create the `data` directory if it does not already exist:

```bash
mkdir -p data
```

Visit the [RepDB Exercise Dataset repository](https://github.com/RepDB/exercise-dataset).

Download the [RepDB free dataset ZIP](https://cdn.repdb.co/repdb-assets/site/repdb-free.zip).

Extract the ZIP and locate `free.en.json`. Place the file at:

```text
Gym_Genie/
└── data/
    └── free.en.json
```

**Important:** The application expects the dataset at `data/free.en.json`.

The local SQLite database will be initialized automatically when the application runs.

**6. Launch GymGenie**

```bash
python -m streamlit run app.py
```

Open the application at <http://localhost:8501>.

## Testing and Evaluation

GymGenie includes automated evaluation of workout generation and retrieval behavior.

The evaluation framework uses 30 workout scenarios representing different equipment configurations, muscle groups, and experience levels. Each query is evaluated using Rule-Based, TF-IDF, and Hybrid Ranking, producing **90 workout-generation attempts**.

### Automated Evaluation Metrics

The evaluation measures:

- **Equipment Compatibility:** Whether generated exercises satisfy equipment restrictions.
- **Primary Muscle Relevance:** Whether selected exercises directly target at least one requested muscle group.
- **Primary Muscle Coverage:** The proportion of requested muscle groups directly targeted by a workout.
- **Exercise Diversity:** The proportion of unique exercise families within a workout.
- **Estimated Time Feasibility:** Whether workouts remain within their estimated duration limits.
- **Exercise Count Fulfillment:** Whether workouts contain the requested number of exercises.

### Evaluation Results

Across the 30 test scenarios, all three ranking approaches produced the following aggregate results:

| Metric | Rule-Based | TF-IDF | Hybrid |
|---|---:|---:|---:|
| Workout generation success | 100% | 100% | 100% |
| Equipment compatibility | 100% | 100% | 100% |
| Primary muscle relevance | 100% | 100% | 100% |
| Primary muscle coverage | 95% | 95% | 95% |
| Exercise-family diversity | 100% | 100% | 100% |
| Estimated time feasibility | 100% | 100% | 100% |
| Exercise count fulfillment | 93.3% | 93.3% | 93.3% |

The matching workout-quality scores indicate that the shared filtering and workout-generation constraints strongly influence final workout feasibility.

### Ranking Algorithm Comparison

GymGenie measures top-five recommendation overlap using Jaccard similarity:

| Algorithm Comparison | Average Top-5 Overlap |
|---|---:|
| Rule-Based vs. TF-IDF | 19.6% |
| Rule-Based vs. Hybrid | 52.0% |
| TF-IDF vs. Hybrid | 40.2% |

The low overlap between Rule-Based and TF-IDF indicates that structured muscle scoring and text similarity often prioritize different exercises. Hybrid Ranking shares recommendations with both methods.

These results demonstrate differences in retrieval behavior, but do not independently establish which algorithm provides the most relevant recommendations.

### Evaluation Limitations

The current evaluation primarily measures constraint satisfaction and rule-defined workout properties. It does not independently establish recommendation relevance through human judgments.

Metrics such as Precision@K, Recall@K, and NDCG@K could be added in future work using a manually labeled relevance dataset.

Workout duration estimates are approximate and do not represent measured completion times.

### Running the Evaluation

From the project root, run:

```bash
python -m src.evaluation
```

The script generates automated evaluation results in the `evaluation` directory.

## Current Limitations

GymGenie is a functional prototype with several limitations:

- Structured workout generation currently focuses on strength training.
- Workout times are estimated rather than measured.
- Exercise-family detection uses dataset metadata and heuristic rules.
- Exercise prescriptions are generalized and are not individualized training plans.
- Saved workouts use a local SQLite database rather than cloud-based user accounts.
- Recommendation quality has not been independently validated through human relevance judgments.
- Text mining currently focuses on preprocessing and TF-IDF feature extraction.

## Project Status

**Functional Prototype Implemented**

GymGenie currently includes:

- Streamlit workout customization
- RepDB dataset integration
- Equipment, muscle, and difficulty filtering
- Rule-Based, TF-IDF, and Hybrid ranking
- Personalized strength workout generation
- Exercise substitutions
- Sets, repetitions, static holds, and duration estimates
- SQLite workout saving, loading, and deletion
- Automated evaluation of retrieval behavior and workout constraints

The core application and recommendation algorithms have been implemented and tested through representative workout scenarios.

## Future Enhancements

Potential improvements include:

- Exercise demonstration images and instructional videos
- Natural-language workout queries
- Semantic search using text embeddings
- Text clustering and other text-mining techniques
- User profiles and authentication
- Cloud-based workout storage
- More advanced exercise substitution algorithms
- Workout history and progress tracking
- Additional structured workout categories
- Human relevance evaluation using Precision@K, Recall@K, and NDCG@K

## About the Project

GymGenie explores how Information Retrieval, text feature extraction, relevance ranking, and recommendation techniques can be applied to personalized fitness planning.

The project demonstrates how structured constraints and text-based retrieval can work together to help users discover exercises and assemble workouts suitable for their preferences and available equipment.

Developed as a collaborative project for **CS 410: Text Information Systems**.

### Data Attribution

Exercise data by [RepDB](https://repdb.co).

The RepDB dataset is obtained separately and is not redistributed as part of this repository.
