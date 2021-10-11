The vector representations discussed in the preceding section have some serious disadvantages, as discussed here:
Sparsity and large size: The sizes of frequency-based vectors depend upon the number of unique words in the corpus. This means that when the size of the corpus increases, the number of unique words increases, thereby increasing the size of the vectors in turn.
Context: None of these vector representations consider the words with respect to their context while representing it as a vector. However, the meaning of a word in any language depends upon the context it is used in. Not taking the context into account can often lead to inaccurate results.
Prediction-based word embeddings or Vector Space try to address both problems. These methods represent words with a fixed number of dimensions. Moreover, these representations are actually learned from the different contexts in which the word has been used at different places. Learned word embeddings are actually a collective name given to a set of language models that represent words in such a way that words with similar meanings have somewhat similar representations. There are different techniques for creating learned word embeddings, such as Word2Vec, Fast text, and GloVe.
So due to the above-mentioned disadvantages of TF-IDF, we have further trained our model using 3 different Vector Space models. Those are Word2Vec, Fast text, and Glove.

**Word2Vec:** Word2vec is a two-layer neural net that processes text by “vectorizing” words. Its input is a text corpus and its output is a set of vectors: feature vectors that represent words in that corpus. While Word2vec is not a deep neural network, it turns text into a numerical form that deep neural networks can understand.

The purpose and usefulness of Word2vec are to group the vectors of similar words together in vector space. That is, it detects similarities mathematically. Word2vec creates vectors that are distributed numerical representations of word features, features such as the context of individual words.

And we got an accuracy of 93.72% on our model.


**FastText:** FastText differs in the sense that word vectors a.k.a word2vec treat every single word as the smallest unit whose vector representation is to be found but FastText assumes a word to be formed by a n-grams of character, for example, sunny is composed of [sun, sunn, sunny],[sunny, unny,nny], etc, where n could range from 1 to the length of the word.

And we got an accuracy of 93.55% on our model.

**Glove:** The glove is an unsupervised learning algorithm for obtaining vector representations for words. Training is performed on aggregated global word-word co-occurrence statistics from a corpus, and the resulting representations showcase interesting linear substructures of the word vector space.

And we got an accuracy of 96.13% on our model.
