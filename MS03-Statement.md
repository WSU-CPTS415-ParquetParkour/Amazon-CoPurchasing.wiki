# Project Statement for Milestone 3  

<p style="text-align: center;">
    <b>Parquet Parkour</b>
</p>

<p style="text-align: center;">
    Catherine Dennis, Alex King, Andrew Lemly, Sean McCord, Jarret Russell
</p>

In this report you should focus on the formal description of the sequential or parallel algorithms you are developing for your course project.
1. Problem statement and Algorithm description: [Task 17](https://github.com/WSU-CPTS415-ParquetParkour/Amazon-CoPurchasing/issues/17)
    1. Give a formal problem statement related to the algorithms. It should consists of (1) input; (2) output, and (3) goal for your solution.
        * SQL-like query examining searchable and non-searchable (indirect) attributes which supports inequality operators.
            1. Input: UI-driven query parameters, structured in an SQL-like paradigm, which are translated into Cypher queries.
            2. Output: Tuples matching the criteria provided.
            3. Goal: Provide a more familiar interface for users to examine the contents of the graph database.
        * SQL-like query which finds the first $k$ entries with minimized evaluation cost.
            1. Input: UI-driven query parameters, structured in an SQL-like paradigm, which are translated into Cypher queries.
            2. Output: The first $k$ entries matching the criteria provided, with a minimized evaluation cost.
            3. Goal: Provide a more familiar interface for users to examine the contents of the graph database.
        * User pattern detection via supervised learning.
            1. Input: The algorithm will ingest training and testing data subsets derived from the graph database.
            2. Output: A list of co-purching patterns and the customers with those patterns, ordered by weight or frequency.
            3. Goal: The algorithm will identify common co-purchasing patterns, the customers with those patterns, and the most significant pattern.

    2. Give a pseudo-code and corresponding description of your sequential or parallel algorithms. If your project targets at multiple problem, give the pseudo-code algorithms for each of the problem. [Task 18](https://github.com/WSU-CPTS415-ParquetParkour/Amazon-CoPurchasing/issues/18)
        * Collaborative Filtering
            <table>
            <tr>
            <td>Pseudocode</td><td>Elaboration</td>
            </tr>
            <tr>
            <td>

            ```python
            from sklearn.neighbors import NearestNeighbors

            knn = NearestNeighbors(metric='cosine', algorithm='brute')
            knn.fit(df.values)
            distances, indices = knn.kneighbors(df.values, n_neighbors=3)
            ```
            
            </td>
            <td>
            
            The `NearestNeighbors()` in the sklearn.neighbors library can be used to calculate the distance between products using the cosine similarity and find the nearest neighbors for each product.
            
            </td>
            </tr>
            <tr>
            <td>
            
            ```python
            def recommend_products(user, num_recommended_products):
                print('The list of the products {} Has purchased \n'.format(user))
                for m in df[df[user] > 0][user].index.tolist():
                    print(m)
                    print('\n')

                recommended_products = []
                for m in df[df[user] == 0].index.tolist():
                    index_df = df.index.tolist().index(m)
                    predicted_rating = df1.iloc[index_df, df1.columns.tolist().index(user)]
                    recommended_products.append((m, predicted_rating))
            ```

            </td>
            <td>

            The following code is the function to show the recommended products for a selected user using the updated dataset.

            </td>
            </tr>
            <tr>
            <td>
            
            ```python
            sorted_rm = sorted(recommended_products, key=lambda x:x[1], reverse=True)
            print('The list of the Recommended Products \n')
            rank = 1
            for recommended_products in sorted_rm[:num_recommended_products]:
                print('{}: {} - predicted rating:{}'.format(rank, recommended_product[0], recommended_product[1]))
                rank = rank + 1
            ```

            </td>
            <td>
            
            This portion of the code creates the print statement that gives the format for how the user views their recommended products.

            </td>
            </tr>
            <tr>
            <td>
            
            ```python
            recommend_products('user_ID', 5)
            ```

            </td>
            <td>
            
            This call will give 5 recommended products for `user_ID`.

            </td>
            </tr>
            </table>

        * Bidirectional search to search for keyword in nodes starting at goal node and starting node [1](#reference_1)

            ![](https://github.com/WSU-CPTS415-ParquetParkour/Amazon-CoPurchasing/blob/seandev/bidirectkey.png?raw=true)

            ![](https://github.com/WSU-CPTS415-ParquetParkour/Amazon-CoPurchasing/blob/seandev/bidirct.png?raw=true)

        * Backward Expanding search [2](#reference_2)

            ![](https://github.com/WSU-CPTS415-ParquetParkour/Amazon-CoPurchasing/blob/seandev/backward.png?raw=true)

   3. Discussion of the optimization techniques you are evaluating or have implemented. [Task 19](https://github.com/WSU-CPTS415-ParquetParkour/Amazon-CoPurchasing/issues/19)
        * The prototype parser relied on direct Cypher query execution via the Bolt interface to insert data and create edges, which resulted in a highly protracted execution time (over 16 hours) for only the product nodes and their relations to one another.  Investigation into using the `LOAD CSV` import interface greatly expedited this to where the prototype subset could be reliably imported in ~50 seconds on an ARM64 system.  Tuning the batch size and upgrading the server hardware yielded further improvements to the point that the product nodes and properties could be generated in ~22 seconds, however, generating relations would still take in excess of six minutes.  Experimentation with the `neo4j-admin database import` CLI showed even further improvements, in exchange for restructuring the CSV files generated by the parser, to such a degree that all nodes and relations for the prototype subset could be imported in an average of ~13 seconds.
            * _Note_: Import times for `LOAD CSV` AND `neo4j-admin database import` do not include the preprocessing or transfer times and are restricted to the duration taken to ingest CSVs stored on the server.
        * During the exploration of `LOAD CSV` and manual query imports, ensuring that indexes were present for certain properties made a significant difference in execution times.  Unique constraints helped as well, but to a much lesser degree.
        * There are points in the parser where further optimization may be possible by way of asynchronous processing (file output) and/or producer/consumer applications (initial parsing, file output).  Apache Kafka is being explored as an option for the latter, but is not a major priority at the moment due to the time cost of server configuration and implementation.


2. Experimental plan. At this point you have around 1 months to start implementing and testing your solutions. You should have an experimental plan as a part of your final report. The experimental plan has several components you should report:
    * Dataset description (use what you have in M2)
        | Element                       | Value     |
        |:------------------------------|----------:|
        | Product Nodes                 |   548,552 |
        | Product Node Attributes (8)   | 4,388,416 |
        | Product-Product Edges*        | 1,231,439 |
        | Review Nodes*                 | 7,593,244 |
        | Product-Review Edges*         | 7,593,244 |
        | Category Nodes**              |    46,215 |
        | Product-Category Edges**      |    46,215 |
        * _Notes_:
            1. Quantities differ from those initially stated in Milestone 01 and on the SNAP archive page as we have filtered out certain items where products are discontinued.
            2. Category nodes are currently utilizing the entire path, and experiments are being run on breaking out each element of the path to its own node which will impact the final counts for the number of Category nodes and relations to them.

    2. Algorithm description (specify what are baseline algorithms, and what are your algorithms you will test; give references for each of the baseline algorithm if applicable)
        * Our baseline algorithm will be BFS to search the nodes for keywords to return items to the user. The algorithms that we will test are the following.
        * Collaborative Filtering uses similarities between users and items simultaneously to provide recommendations. This allows for serendipitous recommendations; that is, collaborative filtering models can recommend an item to user B based on the interests of a similar user A.
            * Input: User A purchase history
            * Output: 5 recommendations for User B, based off the purchases of user A
            * Goal: Our goal is to implement a recommender system so we can provide recommendations for amazon users. This will hopefully encourage users to buy more products and ultimately boost revenue for Amazon.
            * Our technique falls under heuristic optimization where we have no guarantee that an optimal solution is found. Since we are recommending other products, we cannot assume every recommendation will suit a user perfectly.
        * Bidirectional Search: Bidirectional expansion for keyword search on graph databases[2].
        * Backward Expanding search: Keyword searching and browsing in databases using BANKS[1].

    3. Setting: CPU and memory information of your machine. If you are using platforms e.g., Hadoop, Spark, give description of the platform.
        * All: provided machine details
        * Catherine Dennis:
            * Development:
                * CPU: 1.6 GHz Dual-Core Intel Core i5
                * RAM: 8 GB 2133 MHz LPDDR3
        * Alex:
            * Development:
                * CPU: 11th Gen Intel(R) Core(TM) i7-1165G7 @ 2.80GHz
                * RAM: 16GB
        * Andrew Lemly:
            * Development:
                * CPU: Intel(R) Core(TM) i5-8265U CPU @ 1.60GHz   1.80 GHz
                * RAM: 8GB
        * Sean McCord:
            * Development:
                * CPU: 12th gen Intel(R) Core(TM) i7-12700, 3610Mhz, 12 core(s)
                * RAM: 16GB DDR5
        * Jarret Russell:
            * Database:
                * CPU: AMD Phenom II x4 960T (x86_64 arch, 4 cores, 3.0 GHz)
                * RAM: 4GB DDR2 800
            * Development:
                * CPU: AMD FX-8370 (x86_64 arch, 8 cores, 4.2 GHz)
                * RAM: 32GB DDR3 1866


    4. Plan: in sections, you specify (1) the algorithms you want to compare, (2) the performance metric (runtime, data shipment, accuracy, etc), (3) the factor that you are testing that may have impact of the result (size of datasets, size of query, etc). You should give a statement on what would be the expected result in each subsection you may expect and why.
        * Collaborative Filtering
            * Expected Result: A query-defined-length set of recommeneded products for a given user.
            * Performance: Since this is relying on a KNN algorithm at its core, running the analysis live may present some latency concerns for large datasets with many products to rank/group.
            * Factors:
                * The size of the query: Query size is closely coupled with considerations for the subset of data being examined - the more specific the query is, the smaller the dataset and confidence in the suitability of recommendations, with the converse holding true as well.
                * The size of the data: While larger datasets are expected to give greater confidence in the association of products to users, this will also increase processing time for generating and testing models.
               
                * Our technique falls under heuristic optimization where we have no guarantee that an optimal solution is found. Since we are recommending other products, we cannot assume every recommendation will suit a user perfectly. However we can also predict user ratings to justify why the system recommended certain products as a way to fact check our recommendations.

        * Bidirectional Search
            * Expected Result: a rooted directed tree containing at least one node.
            * Performance: we expect to have a execution time of a few seconds and have accuracy between 3 and 6 incorrect/missing nodes. These performance metrics are expected to be similar to the stats given from the article Bidirectional Expansion For Keyword Search on Graph Databases.
            * Factors:
                * The size of the query: the amount of keywords to search for may significantly impact the performance of the algorithms since it will need to check every additional word and add it to the returned answer.
                * The size of the data: since this algorithm starts at two different spots, the amount of nodes between the nodes varies greatly between different queries.

        * Backward Expanding Search
            * Expected Result: a rooted directed tree containing at least one node.
            * Performance: we expect to have a execution time of a few seconds and have accuracy between 8 and 12 incorrect/missing nodes. I expected these performance metrics to be similar to the stats given from the article Keyword Searching and Browsing in Databases using BANKS.
            * Factors:
                * The size of the query: the amount of keywords to search for may significantly impact the performance of the algorithms since it will need to check every additional word and add it to the returned answer.
                * The size of the data: the data used in the article was about 100,000 nodes. Our data set is much larger and may impact the performance from a few seconds to into the ten's of seconds 


    5. Completion plan: It’s also the time you think about what’s the most important result/figure you want to show/present in the experimental study. For example, if you are testing parallel algorithm, scalability/data shipment are two critical factor you want to show case.
        * Translation of graph querying to SQL-like, UI-driven methods to expedite users' exploration of the dataset and providing data back in tabular structures.
        * Navigation of graph structures to examine purchasing patterns by recommended products & their metadata.
        * Node relation summarization & extraction.

3. Project Plan and Contributions: [Task 21](https://github.com/WSU-CPTS415-ParquetParkour/Amazon-CoPurchasing/issues/21)
    1. List each team member’s contribution in Milestone 3.
        * Catherine Dennis:
            * Collaborated on MS03 planning.
            * Investigated applicable algorithms.
            * Provided Pseudo code for collaborative filtering algorithm
            * Collaborated on final presentation/demonstration plan.
        * Alex King:
            * Collaborated on MS03 planning.
            * Collaborated on planning and mockup for UI (Task #7).
            * Collaborated on planning and mockup for UX flow (Task #8).
            * Collaborated on UI prototyping.
            * Collaborated on final presentation/demonstration plan.
        * Andrew Lemly:
            * Collaborated on MS03 planning.
            * Collaborated on planning and mockup for UI (Task #7).
            * Collaborated on planning and mockup for UX flow (Task #8).
            * Collaborated on UI prototyping.
            * Collaborated on final presentation/demonstration plan.
        * Sean McCord:
            * Collaborated on MS03 planning.
            * Investigated structuring of category nodes (full path per node vs expanded graph for each branch in the path).
            * Investigated additional algorithms for possible testing. 
            * Collaborated on final presentation/demonstration plan.
        * Jarret Russell:
            * Collaborated on MS03 planning.
            * Deconstructed MS03 requirements into actionable tasks with success criteria in GitHub.
            * Investigated data import performance improvement options (`LOAD CSV` vs `neo4j-admin database import full`).
            * Refactored parser to arrange data to support the `neo4j-admin` import.
            * Expanded parser to roughly capture review and category data.
            * Started drafting templatized Cypher queries for integration with UI.
            * Collaborated on final presentation/demonstration plan.
            * Drafted responses for MS03 Statement sections 1.1, 1.3, 2.1, & 2.5.
            * Contributed toward MS03 Statment section 2.3.
            * Briefly started exploring Kafka for asynchronous stream processing.

    2. What’s your plan for final presentation and demonstrations?
        * Final presentation currently scheduled for 2022-12-09 @ 4:00PM - 4:25PM, PT
        * Current plan for presentation structure:
            1. Introductions & project description (~5 minutes)
                * Problem statement
                * Hardware & database configuration
                * Data summary statistics
            2. Demonstration (~10 minutes)
                * Data parsing & import overview; performance results
                * Summarised data embedded in nodes for expediency
                    * ensure functions exist to pull data
                * Walkthrough of 'golden path' use case
                    * What are the purchasing patterns (first hop) for a given product type? stretch: category & union of type & category
                    * Demonstration of algorithm results
                        * Recommended items with metadata (type, category, summary statistics, etc.)
            3. Plans for future improvements (~5 minutes)
            3. Q&A (~5 minutes)

References: 

* #<a name = "reference_1"></a> [1] G. Bhalotia, C. Nakhe, A. Hulgeri, S. Chakrabarti, and S. Sudarshan. Keyword searching and browsing in databases using
BANKS. In ICDE, 2002

* #<a name = "reference_2"></a> [2] V. Kacholia, S. Pandit, S. Chakrabarti, S. Sudarshan, R. Desai, and H. Karambelkar. Bidirectional expansion for keyword
search on graph databases. In VLDB, 2005.
