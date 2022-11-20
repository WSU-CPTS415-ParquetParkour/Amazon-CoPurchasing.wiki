# Project Statement for Milestone 3  

<p style="text-align: center;">
    <b>Parquet Parkour</b>
</p>

<p style="text-align: center;">
    Catherine Dennis, Alex King, Andrew Lemly, Sean McCord, Jarret Russell
</p>

In this report you should focus on the formal description of the sequential or parallel algorithms you are developing for your course project.
1. Problem statement and Algorithm description:
    * Give a formal problem statement related to the algorithms. It should consists of (1) input; (2) output, and (3) goal for your solution.
        * Derive from ms01 docs
        1. input [TODO]
        2. output [TODO]
        3. goal [TODO]
    * Give a pseudo-code and corresponding description of your sequential or parallel algorithms. If your project targets at multiple problem, give the pseudo-code algorithms for each of the problem.
        * [TODO] Catherine: collaborative filtering
    * Discussion of the optimization techniques you are evaluating or have implemented.
        * Jarret: overview of switching from individual Cypher calls in Python to batch processing via neo4j-admin

2. Experimental plan. At this point you have around 1 months to start implementing and testing your solutions. You should have an experimental plan as a part of your final report. The experimental plan has several components you should report:
    * Dataset description (use what you have in M2)
        Jarret
        | Element                       | Value     |
        |:------------------------------|:----------|
        | Product Nodes                 | 548,552   |
        | Product Node Attributes (6)   | 3,291,312 |
        | Product-Product Edges         | 1,788,725 |
        | Review Nodes                  | 7,781,990 |
        | Product-Review Edges          | 7,781,990 |
        | Category Nodes                | 2,509,699 |

    * Algorithm description (specify what are baseline algorithms, and what are your algorithms you will test; give references for each of the baseline algorithm if applicable)
        * [TODO] Catherine: collaborative filtering
    * Setting: CPU and memory information of your machine. If you are using platforms e.g., Hadoop, Spark, give description of the platform.
        * [TODO] All: 
          Alex: 11th Gen Intel(R) Core(TM) i7-1165G7 @ 2.80GHz   2.80 GHz, 16 GB Memory
    * Plan: in sections, you specify (1) the algorithms you want to compare, (2) the performance metric (runtime, data shipment, accuracy, etc), (3) the factor that you are testing that may have impact of the result (size of datasets, size of query, etc). You should give a statement on what would be the expected result in each subsection you may expect and why.
        1. [TODO] algorithms: collaborative filtering (expected result: subset of recommended items) + 
        2. [TODO] performance metric: execution time, classification error(?) (expected result: ~80% match rate)
        3. [TODO] testing factor impacts: subset sizes, query complexity
    * Completion plan: It’s also the time you think about what’s the most important result/figure you want to show/present in the experimental study. For example, if you are testing parallel algorithm, scalability/data shipment are two critical factor you want to show case.
        * [TODO] recommended products & their metadata
        * [TODO] relation summarization & extraction
        * [TODO] graph translation to tabular structures

3. Project Plan and Contributions:
    * List each team member’s contribution in Milestone 3.
    * What’s your plan for final presentation and demonstrations?
        * 12/09 @ 4:00 - 4:25
        * intro & project description
            * problem statement
            * hardware & database configuration
            * data stats
        * 'live' demo
            * data parsing & import overview; performance results
            * summarised data embedded in nodes for expediency
                * ensure functions exist to pull data
            * walkthrough of 'golden path' use case
                * what are the purchasing patterns (first hop) for a given product type? stretch: category & union of type & category
                * demonstration of algorithm results
                    * recommended items with metadata (type, category, summary statistics, etc.)
        * Q&A