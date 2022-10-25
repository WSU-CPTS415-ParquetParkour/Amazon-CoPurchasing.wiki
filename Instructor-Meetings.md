# 2022-10-24
* Limitations & suggestions regarding neo4j - need to expedite node/edge generation (LOAD CSV, json import, code parallelization, etc.)
    * Response:
        * Suggested to examine for bottlenecks in schema and import method (CREATE velocity limitations?)
            * Create nodes with ID specified as ASIN - use built-in PK/UNIQUE constraint and don't create additional indexes
            * See https://www.evandowning.com/benchmarking-neo4j.html for example velocity ratings
            * Experiment with constructed/representative test sets (10, 100, 1000, 10000, ... nodes/edges)
        * Categories: summarize & aggregate, there would be reduced performance to query full tree
            * Create 'descendent'/'grandchild' edges? (i.e.: Books -> Product or Books -> subcategory -> Product?)

* Do meta-attributes need to be calculated at query time, or can these be defined by the ETL?
    * Response:
        * Dataset should be assumed to be 'live' - nodes/edges may be added or removed at any point
        * Any calculation on neighbors or edges should be dynamic
        * Summaries may be pre-defined and added as attributes for expediency in demos, but functionality needs to exist for dynamic responses

* Query handling for end-user interface - does this need to accept a SQL query string, or can this be UI-driven?
    * Response:
        * UI-driven is fine.  Queries need to just be dynamic.

* Subsetting dataset for training and testing data
    * Response:
        * Recommendations exist, no need to generate new recommendations
        * Further discussion at another time suggested
    * JR: I think we can use something like a shopping cart analysis for this where the subsets are randomly selected subgraphs