# Grade: 100/100

# Project 3

## E1 — The baseline check

**Question:** How does the vector leg decide which past turns to show the model?

**Answer:** The vector leg selects past turns to show the model by calculating the cosine similarity between the semantic vector representations of a user's current query and the stored history of previous interactions. It ranks these turns based on relevance scores and retrieves the highest-ranking passages or dialogue segments that provide the most context for the model. This retrieval process often utilizes a threshold mechanism to ensure only highly related information is injected into the context window, preventing irrelevant data from diluting the model's performance.

**Explanation:** By the time I ran this, the first batch of documents (llmprompt, llmchat, llmtools and llmHITL) had already been fed. I sent the question under a fresh appID, edu.umich.fresh.amitsail, though, and that appID had no stored turns. Recall only draws on the turns stored under the appID making the request, so the system had nothing to retrieve and the model was answering from general knowledge alone. The answer sounds right, but it could describe almost any retrieval system. It talks about cosine similarity, ranking by relevance, and a threshold to filter out weak matches, and it never mentions anything specific to our project, such as our tables, functions or settings. I'm fairly sure the threshold part is a guess, since it isn't something I took from our code. The model didn't know how our system works, so it gave a confident, generic answer instead of saying it didn't know. A fresh appID gives the bare-LLM baseline even when the database already holds ingested material, and I use this answer as the comparison point for the later runs.

## E2 — Prompt against a not-yet-ingested chunk

**Question:** I have an existing conversations database — how do I add vector recall to it?

**Answer:** Adding vector recall to your existing conversations database typically involves three key steps: embedding your text, storing those embeddings in a vector database, and implementing a retrieval mechanism. First, select an embedding model (such as OpenAI's text-embedding-3 or an open-source model via sentence-transformers) to convert your historical conversation logs into dense vector representations. Second, move these embeddings into a dedicated vector-enabled store like Pinecone, Milvus, Qdrant, or even a pgvector extension for your existing PostgreSQL database. Finally, implement a search service that encodes the user's current query into an embedding vector, performs a K-nearest neighbors (kNN) or cosine similarity search against your vector store, and returns the most semantically relevant conversation fragments as context for your LLM. If your existing database is SQLite, you can integrate the sqlite-vss extension to perform vector similarity searches directly within your current storage infrastructure.

**Explanation:** When I ran this, I hadn't yet fed the document that explains how we add vector recall. The answer is a decent general how-to (pick an embedding model, store the vectors in something like Pinecone or pgvector, run a nearest-neighbor search), but none of it is about our setup. When it guesses that the database might be SQLite, it suggests sqlite-vss, which isn't the extension we use. The relevant information wasn't in the system yet, so there was nothing to retrieve and the model fell back on what it already knew.

## E3 — The vector leg’s benefit

**Question:** I have an existing conversations database — how do I add vector recall to it?

**Answer:** To add vector recall to your existing SQLite conversations database, first ensure you have the sqlite-vector extension installed and registered for every connection via `vector_init()`. You must then add an `embedding` column to your existing `turns` table to store vector representations of your conversation data, and populate it by generating embeddings for your historical entries. Finally, use `vector_quantize()` to create a compressed TurboQuant snapshot from this column, which allows your retrieval logic to perform efficient cosine distance searches across the full dataset.

**Explanation:** I asked the same question as in E2, after feeding the missing document under appID edu.umich.amitsail.Agent. This time the answer matched our actual setup. It talks about loading sqlite-vector on every connection, adding an embedding column to the turns table, filling it in for the old rows, and building a quantized snapshot for cosine search. My question only asked how to "add vector recall." It didn't include any of those terms, so the passage must have been found because it was about the same thing, not because it shared exact words with the question. The only difference between E2 and E3 is that the document had been fed in between.

## E4 — The keyword leg’s benefit

**Question:** Which constant caps how many characters of a recalled turn make it into the recall block?

**Answer:** The constant that caps the number of characters for a recalled turn is MAX_RECALL_ITEM_CHARS.

**Explanation:** The question asks for one specific constant, and the answer gets the name exactly right: MAX_RECALL_ITEM_CHARS. A long, unusual identifier like that is easy for keyword search to find, because either the text contains it or it doesn't. Vector search works from the overall meaning of a passage, so it could mix up constants with similar purposes. The answer leaves out the value, though, which is 4000. I think the passage it pulled in mentioned the constant by name but didn't include the line where it's defined. The model can only repeat what it was given, so if the value isn't in the matched text, it won't show up in the answer.

## E5 — One hybrid probe

**Question:** How do I register the turns table’s embedding column with sqlite-vector, and why don’t stored vectors need normalizing at query time?

**Answer:** You register the embedding column by calling the `vector_init` function on each new database connection with the configuration string `type=FLOAT32,dimension=1024,distance=COSINE,normalized=1`. This registration step prepares the extension to perform similarity operations on the column. You do not need to normalize vectors at query time because the `normalized=1` flag informs the sqlite-vector extension that the stored vectors are already unit-length, allowing the search engine to skip normalization steps and perform cosine similarity calculations directly.

**Explanation:** This question has two parts. The first asks how to register the embedding column, which needs an exact configuration string, and that's the keyword leg's job. The second asks why the vectors don't need normalizing at query time, which is about an idea rather than exact wording, so the vector leg can find it. The answer covers both: it gives the registration call, and it explains that the normalized flag tells the extension the stored vectors are already unit length. One detail is wrong for my setup. The answer says the dimension is 1024, but my server uses 384. I think the model copied the example from the document I fed rather than anything from my actual configuration. Retrieval only returns what has been ingested, so when the documentation and my server don't match, the answer follows the documentation.
