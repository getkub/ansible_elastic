# KNN vs MMR in Elasticsearch ES|QL

## 1. Conceptual difference between KNN and MMR

| Feature | KNN (K-Nearest Neighbors) | MMR (Maximum Marginal Relevance) |
| --- | --- | --- |
| Purpose | Finds the most relevant results based on vector similarity. | Finds relevant results while reducing redundancy. |
| Main objective | Maximize relevance. | Balance relevance and diversity. |
| How it works | Compares the query embedding against document embeddings. | Selects results based on query relevance and similarity to already selected results. |
| Result selection | Returns the closest matching documents. | Selects a diverse subset of relevant documents. |
| Duplicate-like results | Can return many similar results. | Attempts to reduce similar results. |
| Relevance | Prioritizes relevance. | Balances relevance and diversity. |
| Typical use case | Find the 10 most relevant employees. | Find 10 relevant employees with varied skills and experience. |
| Best suited for | Semantic search. | Search result diversification. |

In simple terms:

- KNN: Find the 10 closest matches.
- MMR: Find 10 relevant matches that are not all alike.

## 2. Sample employee dataset

Assume the Elasticsearch `test` index contains the following employees:

| Emp No. | Employee Description |
| --- | --- |
| 101 | Senior Java backend developer |
| 102 | Java Spring Boot developer |
| 103 | Java microservices engineer |
| 104 | Junior Java developer |
| 105 | Java software engineer |
| 106 | Python backend developer |
| 107 | Python Django developer |
| 108 | .NET software engineer |
| 109 | Database administrator |
| 110 | Java cloud engineer |
| 111 | Java API developer |
| 112 | Software architect |
| 113 | DevOps engineer |
| 114 | Java application developer |
| 115 | Kotlin backend developer |

Search phrase:

text

```text
Java developer
```

## 3. KNN output — Top 10 relevant employees

KNN returns the 10 employees whose embeddings are closest to the search phrase.

Illustrative output:

| Rank | Emp No. | Description | Relevance Score |
| --- | --- | --- | --- |
| 1 | 101 | Senior Java backend developer | 0.96 |
| 2 | 102 | Java Spring Boot developer | 0.94 |
| 3 | 103 | Java microservices engineer | 0.93 |
| 4 | 105 | Java software engineer | 0.92 |
| 5 | 111 | Java API developer | 0.91 |
| 6 | 104 | Junior Java developer | 0.90 |
| 7 | 114 | Java application developer | 0.89 |
| 8 | 110 | Java cloud engineer | 0.87 |
| 9 | 106 | Python backend developer | 0.76 |
| 10 | 112 | Software architect | 0.72 |

Observation:

Most of the results are Java developers. They are highly relevant to the search phrase, but many have very similar skills and experience.

## 4. MMR output — Top 10 diversified employees

Now imagine we take the top 20 KNN candidates and apply MMR to select 10 diversified results.

Illustrative output:

| Rank | Emp No. | Description | Relevance to Query |
| --- | --- | --- | --- |
| 1 | 101 | Senior Java backend developer | 0.96 |
| 2 | 106 | Python backend developer | 0.76 |
| 3 | 109 | Database administrator | 0.65 |
| 4 | 102 | Java Spring Boot developer | 0.94 |
| 5 | 108 | .NET software engineer | 0.68 |
| 6 | 103 | Java microservices engineer | 0.93 |
| 7 | 113 | DevOps engineer | 0.63 |
| 8 | 112 | Software architect | 0.72 |
| 9 | 110 | Java cloud engineer | 0.87 |
| 10 | 115 | Kotlin backend developer | 0.75 |

Observation:

MMR introduces employees with different technical specialities instead of returning only Java developers.

Note: These are hypothetical results to demonstrate the concept, not actual Elasticsearch output. MMR does not guarantee different programming languages or categories.

## 5. KNN vs MMR — Output comparison

| Comparison | KNN | MMR |
| --- | --- | --- |
| Search phrase | Java developer | Java developer |
| Candidate selection | Finds nearest vector matches | Diversifies candidate results |
| Results returned | 10 | 10 |
| Java developers | 8 | 4 |
| Python developers | 1 | 1 |
| Database administrators | 0 | 1 |
| .NET developers | 0 | 1 |
| DevOps engineers | 0 | 1 |
| Software architects | 1 | 1 |
| Kotlin developers | 0 | 1 |
| Main objective | Maximum relevance | Relevance + diversity |
| Similar results | More likely | Reduced |

## 6. How does MMR decide which results to return?

MMR uses a relevance-versus-diversity calculation.

Conceptually, the formula is:

text

```text
MMR = λ * Relevance - (1 - λ) * Redundancy
```

Where:

- `Relevance`: Similarity between the employee and the original search phrase.
- `Redundancy`: Similarity between the employee and employees already selected.
- `λ (lambda)`: Controls the balance between relevance and diversity.

For example, suppose MMR has already selected a Senior Java backend developer.

It must now choose between:

| Candidate | Relevance | Similarity to selected employee |
| --- | --- | --- |
| Java Spring Boot developer | 0.94 | 0.95 |
| Python backend developer | 0.76 | 0.30 |

With lambda = 0.5:

Java Spring Boot developer:

text

```text
MMR = (0.5 * 0.94) - (0.5 * 0.95)
    = -0.005
```

Python backend developer:

text

```text
MMR = (0.5 * 0.76) - (0.5 * 0.30)
    = 0.230
```

Python backend developer wins this selection round because it introduces more diversity.

These are simplified illustrative calculations, not guaranteed Elasticsearch scores.

## 7. When should you use KNN vs MMR?

| Scenario | Recommended approach |
| --- | --- |
| Find the 10 most relevant Java developers | KNN |
| Find employees with similar technical skills | KNN |
| Find the most relevant documents | KNN |
| Recommend products without too many similar items | KNN + MMR |
| Show diverse candidates for a job | KNN + MMR |
| Avoid returning nearly identical search results | KNN + MMR |
| Build a diverse recommendation engine | KNN + MMR |

## 8. Final takeaway

KNN = Relevance

Find the employees most similar to the search phrase.

MMR = Relevance + Diversity

Find employees relevant to the search phrase while avoiding too many similar results.

MMR is particularly useful when building recommendation systems, employee discovery platforms, document search systems, and product discovery engines where showing diverse results is as important as showing relevant results.
