### Problem

LLM's token cost can really pump up your infra's cost. Meaning you would want only to invoke an LLM when necessary. This is especially true when dealling with agentic applications for these tend to consume more tokens. 
Caching seems like the perfect solution for this, if you see a request that has been dealt with before you return the answer previously provided instead of a newly generated one. The issue with traditional caching on NL is that it resorts to classic string matching, resulting in very few cache calls because there are many ways to ask the same thing (paraphrasing).

### A possible solution: Semantic caching

Semantic caching deals with the string matching problem by embedding the user inputs, run a NN seacrh on the existing semantc cache - which holds previous user questions - and if it finds something within a similarity threshold it intantly returns an answer, otherwise it calls your LLM, or Rag, or Agentic, system to respond and saves the answer back into the cache.

1 - embed user question
2 - compare similarity
3 - classify as cache hit or miss
4 - LLM call 
5 - LLM response
6 - Update cache

### Semantic cache Production concerns

1 - Cache effectiveness. Are we retreiving the correct results from cache? Are we hitting the cache when we are supposed to ? Can we serve the cache at scale without impacting round trip latency ?

2 - Can we refresh, invalidate or warm the semantic cache as data evolves?

3 - Observability, can we we measure latency, cost and cache quality ?


## The walmart caching example

Walmart is a success case when it comes to serving high quality caching both on their internal uses cases has in their client facing applications. 
They followed the following caching system design:

1 - User requestes get routed through a load balancer to a specific node that has got copies of the caches in it. Allowing the app to scale horizontally to serve more users according to deman. 
2 - on each node you would have 2 different type of cache storage. L1 caching, in which you have your vector database to be used in the retreival of similar queries. L2 caching, which is you classic Redis style caching in which you perform a simple database lookup using the retreived vectors from the L1 cache.
3 - They used multi-tenancy, so they have multiple tenants (teams) using the same cache storage.
4 - they used a decision engine that evaluates wether or not to try to use caching to answer a user question. So before, if at all, going through the L1 caching the user query goes through this decision engine that classifies the user query as, for example, something that is time context dependat, and if so it skipps caching as jumps straight towards the LLm.


### Redis and Redis VL semantic caching

Redis allows for semantic caching using an embedder of your choice, checking the cache is around 2 orders of magnitude faster than using LLm calls.
An important time in Redis' semantic caching is the TTL (time to live). TTL is the lifespan of a cached entry — it defines how long a cached result is considered valid before it expires and gets evicted from the cache. TTL is important because semantically cached responses (especially from LLMs) can become stale — the underlying data or model behavior may change over time. Once TTL expires, the next similar query will trigger a fresh computation/LLM call, and the new result gets cached again. Setting the right TTL is a balance: too short = poor cache hit rates, too long = stale/outdated responses.
For example, in tools like GPTCache or Redis with semantic search, you might set a TTL of 3600 seconds (1 hour) for responses that are likely to change, or much longer for stable factual content.


### Evaluating your caching system

Which metrics should one look at when evaluating one's caching system?

* CHR - cache hit rate - how many queries hit the cache.
* Precision - TP/(TP+FP) - maximizing Precision means minimizing the cache hits that should not have happened
* Reccal -  TP/(TP+FN) - maximizing Reccal means minimizing the cache hits that should have happened but did not
* F1score - a mix of precision and recall that will help us find the best threshold to satify both metrics without the degradation of one another
* WCL - with cache latency - a measure of how introducing cache shapes the average latency of your system
* Saving costs dues to tokens none usage

Redis has its own LLM as a Labeller class that can take a dataset of questions and retreived caches per question and labbel them as properly retreived or not. This is really useful to build a proper evaluation dataset for your caching system.


### How to improve caching effectiveness, meaning improving the retreival process

1 - Sweep several thresholds of distance and pick the one with the best performing metrics for a golden dataset of trust.

2 - Use a **Cross Encoder** - an encoder model trained to receive 2 inputs and return a value of similarity. But this is slower, so you fetch the top k hits for a user query (10 closest cache hits) then run it through a cross encoder to get a better idea of which one is the best. This should reduce the amount of FP, improving precision.

3 - LLM Reranker/validator - same idea of the cross encoder, but it as more latency and higher token cost. Even if you use smaller LLM's.

4 - Fuzzy Matching - It is an algo that you build, using edit distances between strings (jaccard etc), to compare distances between 2 strings. It is usefull to fix typos and for keyword search. If not set up correctly it can lead to false positives.


All of this needs to be done manually by the developers, althought you have a lot of usefull tools in the REDISSVL skd : redisvl, such as EmbeddingsCache, SemanticCache etc. You can look at this integration closer in cache/wrapper.py 