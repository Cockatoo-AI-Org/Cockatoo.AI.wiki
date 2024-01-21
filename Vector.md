A vector store is a type of data store that is optimized for storing and retrieving large quantities of data that can be represented as vectors. These types of databases allow for efficient querying and retrieval of subsets of the data based on various criteria, such as similarity measures or other mathematical operations.

In order to efficiently search our embeddings, we need to index them. Indexing is the second important component of a vector database. The index provides a way to map queries to the most relevant documents or items in the vector store without having to compute similarities between every query and every document.

There are a few popular ones; a well-known one is Pinecone, but even [Postgres](https://innerjoin.bit.io/vector-similarity-search-in-postgres-with-bit-io-and-pgvector-c58ac34f408b) can be used as a vector database. These vector databases are specifically designed for storing, managing, and efficiently searching through large amounts of embeddings. They are optimized for high-dimensional vector data and can handle operations such as nearest neighbor search, which is crucial for finding the most similar items to a given query.

More readings ....

* https://medium.com/the-techlife/an-overview-of-semantic-search-knowledge-graphs-vector-databases-27588925f33f
* https://medium.com/@david.gutsch0/vector-databases-the-unseen-powerhouse-of-the-ai-revolution-part-1-6685653abd92
* https://drlee.io/chunking-strategies-for-llm-applications-7a37d56e2b15
* https://towardsdatascience.com/all-you-need-to-know-about-vector-databases-and-how-to-use-them-to-augment-your-llm-apps-596f39adfedb
* https://medium.com/@kelvin.lu.au/what-we-need-to-know-before-adopting-a-vector-database-85e137570fbb
* https://medium.com/@yu-joshua/why-vectors-should-be-stored-together-with-knowledge-graph-41e4280e2f02
* https://medium.com/google-cloud/vector-databases-are-all-the-rage-872c888fa348
* https://medium.com/predict/vector-databases-for-your-streamlit-ai-apps-56cd0af7bbba
* https://medium.com/madhukarkumar/the-ultimate-guide-to-vector-databases-2024-and-beyond-16dfb15bef12
* https://medium.com/@iamsamurai/vector-databases-and-importance-in-building-ai-powered-applications-fb34584489c1