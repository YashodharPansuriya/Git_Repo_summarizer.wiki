## **Mention the experiments and ideas you have to improve our service for existing approaches:**

**1. We conducted these experiments to improve the performance of our overall task:**
* Compare different techniques for LangChain text summarization and clustering algorithms. Additionally, measure the time each technique 
takes to generate the summary, ensuring a fair comparison by using the same dataset for each experiment. 
* [3.7 Implement DBSCAN Clustering with PCA to improve peformance](https://github.wdf.sap.corp/SmartGitRepo/SmartGitRepo/issues/58)
* [1.23 Generate the summary using langchain stuff method](https://github.wdf.sap.corp/SmartGitRepo/SmartGitRepo/issues/50)

## Table 1: Java Assignment Repo (Token Index: 10000)

| Number of Tokens | Text Summarization Technique | Min-batch Clustering+PCA | Kmeans clustering | Kmeans clustering+PCA | DBSCAN Clustering+PCA |
|------------------|-----------------------------|--------------------------|------------------|----------------------|-----------------------|
| 10000            | Langchain Map-Reduce         | 5m 14s                   | 1m 49s           | 1m 17s               | 1m 7s                 |
|                  | Langchain Stuff              | 4m 33s                   | 1m 33s           | -                    | 1m 3s                 |
|                  | Langchain Refine             | not good                 | not good         | not good             | not good              |

---

## Table 2: Exam Portal Repo (Token Index: 10000)

| Number of Tokens | Text Summarization Technique | Min-batch Clustering+PCA | Kmeans clustering | Kmeans clustering+PCA | DBSCAN Clustering+PCA |
|------------------|-----------------------------|--------------------------|------------------|----------------------|-----------------------|
| 10000            | Langchain Map-Reduce         | -                        | -                | -                    | 59s                   |
|                  | Langchain Stuff              | -                        | -                | -                    | 3m 14s                |
|                  | Langchain Refine             | not good                 | not good         | not good             | not good              |

---

## Table 3: Exam Client Repo (Token Index: 10000)

| Number of Tokens | Text Summarization Technique | Min-batch Clustering+PCA | Kmeans clustering | Kmeans clustering+PCA | DBSCAN Clustering+PCA |
|------------------|-----------------------------|--------------------------|------------------|----------------------|-----------------------|
| 10000            | Langchain Map-Reduce         | -                        | -                | -                    | 3m 24s                |
|                  | Langchain Stuff              | -                        | -                | -                    | 3m 4s                 |
|                  | Langchain Refine             | not good                 | not good         | not good             | not good              |

---

## Table 4: Smart Contact Repo (Token Index: 10000)

| Number of Tokens | Text Summarization Technique | Min-batch Clustering+PCA | Kmeans clustering | Kmeans clustering+PCA | DBSCAN Clustering+PCA |
|------------------|-----------------------------|--------------------------|------------------|----------------------|-----------------------|
| 10000            | Langchain Map-Reduce         | -                        | -                | -                    | 3m 59s                |
|                  | Langchain Stuff              | -                        | -                | -                    | 12m 4s                |
|                  | Langchain Refine             | not good                 | not good         | not good             | not good              |

## Table 5: Java Assignment Repo (Token Index: 15000)

| Number of Tokens | Text Summarization Technique | Min-batch Clustering+PCA | Kmeans clustering | Kmeans clustering+PCA | DBSCAN Clustering+PCA |
|------------------|-----------------------------|--------------------------|------------------|----------------------|-----------------------|
| 15000            | Langchain Map-Reduce         | 5m 76s                   | -                | -                    | 1m 20s                |
|                  | Langchain Stuff              | 4m 24s                   | 1m 58s           | -                    | 1m 27s                |
|                  | Langchain Refine             | not good                 | not good         | not good             | not good              |

