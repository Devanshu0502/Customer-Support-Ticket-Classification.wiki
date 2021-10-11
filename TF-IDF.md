Term Frequency-Inverse Document Frequency (TFIDF) is another method of representing text data in a vector format. In TF-IDF each document is taken as a list whose length is equal to the number of unique words/tokens in all documents (corpus), but the vector here not only represents the presence and absence of a word but also the frequency of the word—both in the current document and the whole corpus.

This technique is based on the idea that the rarely occurring words are better representatives of the document than frequently occurring words. Hence, this representation gives more weightage to the rarer or less frequent words than frequently occurring words. 

It does so with the following formula:

tf-idf(t, d) = tf(t, d) * idf(t), and the idf is computed as idf(t) = log [ n / df(t) ] + 1 (if smooth_idf=False )

While calculating the tf-idf vectors we had limited the maximum numbers of features to 5000.
