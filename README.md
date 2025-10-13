# Personalized-Visual-Search-Fashion- (Ongoing)
Goal: To help users find cloting items similar to those they have already purchased.

Hypothesis: if rank items according to the user's taste ('taste vector') → the likelihood of purchase will increase.
Approach: constructed a customer 'taste' vector based on purchases embeddings and ranked items by similarity (using cosine distance).

Results: Offline metrics showed that this approach did not provide significant gains compared to the baseline (random).
Conclusion / next steps: multi-modal approach?

| Метод       | Recall\@K | ARPU        |
| ----------- | --------- | ------------|
| Random      | 0.15      | $35         |
| Taste-based | 0.17      | $36         |

ARPU - average revenue per user. 

Next step: CLIP+FAISS 
Build system using CLIP-based embeddings and FAISS-like indexing.
