Ashley Brown
December 8th, 2026
Failure Analysis
Final Project SFT 

### Failure Analysis 1: Retrieval Failure (T071)

In test case T071, the model was asked to compare two customer review ratings, where the first review had 5 stars and the second had 1 star. The expected answer was A (yes). However, the TF-IDF retriever returned five irrelevant passages about unrelated products, including hairbrushes and combs. These passages did not contain the reviews or rating information needed to answer the question. RAG responded D (cannot tell), resulting in an incorrect answer. This failure was primarily caused by retrieval because the necessary evidence was not included in the retrieved context. It demonstrates that even when a language model can reason about rating comparisons, it cannot reliably complete an evidence-dependent task when retrieval supplies irrelevant information.

### Failure Analysis 2: Generation Failure (T074)

In test case T074, the model was asked to identify a word explicitly appearing in a customer review. The correct answer was C (inches). The retrieved evidence contained the original review, which explicitly stated that the product was approximately four inches tall. Therefore, retrieval successfully returned relevant evidence containing the answer. However, RAG responded D instead of C. This indicates a generation failure rather than a retrieval failure because the necessary information was available in the retrieved context but was not correctly extracted by the model. This example demonstrates that successful retrieval does not guarantee a correct response; the language model must also accurately interpret and follow the question's instructions.