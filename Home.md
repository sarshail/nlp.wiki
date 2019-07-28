Welcome to the nlp wiki!

Syntactic: structure or grammar

# Word Embeddings
Word embedding is the modern way of representing words as vectors. The aim of word embedding is to redefine the high dimensional word features into low dimensional feature vectors by preserving the contextual similarity in the corpus.

How do we define the meaning of words?

One Hot encoding, Bag of words model (use presence/absence 0 or 1, use frewuency, use tf-idf)
word1 = [0,0,1,0,....] d dimensional vector (d = size of Vocabulary)]

No way to represent similarity. hotel and motel are same as hotel and any other word
Distributional Similarity based representation
represent a words by its neighbors (within a context window) 

Create concurrence matrix
Full Document vs window.
Full document - all words in the document are used. It ignores word order and local context. We lose notion of syntax, pos.
useful for Latent Sematic Analysis/LDA and coming up with topics for a document.

Window 
of size n on both sides(generally 5-10)
captures both syntactic (POS) and semantic information

Co-occurence matrix projected into lower dimension space, so we get a dense vector

