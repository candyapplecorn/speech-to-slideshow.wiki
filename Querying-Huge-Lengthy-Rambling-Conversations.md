The large language model chat interfaces usually do not except more than about 4000 tokens of user input. However when I like to go on and on and talk about a subject I will tend to say way more than 2000 or 3000 words which is about 4000 tokens I think. So optimally there would be a way for me to summarize what I've talked about ad nauseam into a way that can be processed completely by machine learning. So it looks like the way to do this is to turn a large document a.k.a. a super long conversation into a texting embedding database. By turning the conversation in the text embedding's and then putting those embedding's into a database, we will enable other following steps to query that database a.k.a. query that conversation.

I will need to create an index on a vector database. If I use pine cone, I can do it here: [Pinecone Vector Database Dashboard](https://app.pinecone.io/organizations/-NV6CfYCPYHX-uYdV3sM/projects/asia-southeast1-gcp-free:2dabda0/indexes)

Here is a video tutorial where a guy breaks down how to create an app where you give it a book and then you can ask questions about the book: [video](https://youtu.be/h0DHDp1FbmQ). 

So what we would like to do is create a "Book" out of a conversation and then feed that into the vector database (pinecone) so that we can then query it later. Note, there are free versions of vector databases.

Here's an [article](https://www.pinecone.io/learn/langchain-retrieval-augmentation/) from Pinecone's blog on how to use a text splitter to split up large chunks of data so they can be turned into embeddings.

Looks like Cohere wants [512 or less tokens](https://docs.cohere.com/docs/embeddings) for its embedding content size.