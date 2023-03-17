
In this example, the program uses the sentence-transformers library to load a pre-trained BERT-based model that can generate sentence embeddings. It then computes the pairwise cosine similarity between the embeddings to identify pairs of sentences that have a similarity score above a specified threshold.

The program outputs the pairs of similar sentences along with their corresponding page numbers. Note that the threshold value controls the sensitivity of the similarity detection, with higher values resulting in more strict similarity criteria.

Again, note that this program assumes that the book text is stored in a plain text file and that each sentence is separated by a period followed by a space. If your book uses a different sentence separator or has other formatting differences, you may need to modify the program accordingly.