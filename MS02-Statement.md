# Project Statement for Milestone 2  

<p style="text-align: center;">
    <b>Parquet Parkour</b>
</p>

<p style="text-align: center;">
    Catherine Dennis, Alex King, Andrew Lemly, Sean McCord, Jarret Russell
</p>

In this report you should focus on the datasets description, dataset preparation and formatting, description of data collection tools you use. Typically, the process involves writing a parser to extract the information you need, using data structures to store the data in memory and uploading / ingesting the date to a database of choice. Your report should cover the following subtopics and answer the questions listed:

1. Data Model and Database tools:
    * Describe the data model you will be use to represent the dataset?  Justify why the data model is an appropriate one for the dataset.
        * (Task #3)
    * What database will you be using to store the data? (Task #2)
        * We will be using neo4j Community Edition for data storage and querying.

2. Dataset Statistics: (Task #5)
    * How large is the dataset you will be dealing with? Report the following statistics for your datasets:
        * How many nodes and edges?
        * How many attributes are there for the nodes/edges?
        * Is it labelled?
        * Is it directed?
        * What’s the average degree of the nodes?
        * What’s the density of the graph/network data?
        * What’s the physical storage size (in KB/MB/GB)?
    Note: You would need to present and demonstrate a ‘Big Data’ solution. This means that you should be choosing distributed database / datastore that are readily (freely) available. For this reason, I recommend against choosing a Relational database.
    * In data processing, you may need to develop a parser to transform the raw data into the format/tools you are using. Briefly describe the functions of the parser you have implemented so far.
        * (Task #5)
    * You should have successfully loaded the data into the database management software of your choice. What’s the estimated loading time, if you have the result?
        * Total loading time: 16:19:20.586
        * Breakdown:
            | Action        | Duration      |
            |:--------------|:--------------|
            | Parse         | 00:02:08.388  |
            | Create Nodes  | 03:32:28.802  |
            | Create Edges  | 12:44:43.397  |

3. Data structure and auxiliary structure.
    * What data structure have you developed of your own to represent the data, if any? For example, if you are using graphs, put up pseudo code that represent the data. If you are using a collection to represent the data, provide pseudo code on collection definition. Do you use any types of indexes? If so, briefly describe the indexes you developed for fast access the data.
        * (Task #3)

4. Project Plan and Contributions: 
    * List each team member’s contribution in Milestone 2.
        * Catherine Dennis:
            * Collaborated on selection of database engine (Task #2).
        * Alex King:
            * Collaborated on selection of database engine (Task #2).
        * Andrew Lemly:
            * Collaborated on selection of database engine (Task #2).
        * Sean McCord:
            * Collaborated on selection of database engine (Task #2).
        * Jarret Russell:
            * Collaborated on selection of database engine (Task #2).
            * Deconstructed MS02 requirements into actionable tasks with success criteria in GitHub.
            * Defined methods for interfacing with the neo4j Python driver to create nodes & relations (Task #5).
            * Implemented MVP methods for measuring execution time and operation counts (Task #6).
            * Defined initial code repo file structure (Task #15).
            * Proposed initial meta-attribute list and means of calculating (Task #10)
            * Assisted with data processing troubleshooting.
    * What’s your plan for Milestone 3?
        * Algorithm description and implementation draft for co-purchasing analysis.
        * Define experiment plan.
        * UI implementation.
        * Tech debt resolution & performance improvements.
