# Project Statement for Milestone 1

<p style="text-align: center;">
    <b>Parquet Parkour</b>
</p>

<p style="text-align: center;">
    Catherine Dennis, Alex King, Andrew Lemly, Sean McCord, Jarret Russell
</p>


In this report you should prepare a brief summary of your project. Your report should cover the following subtopics and answer the questions listed:

1. Problem Statement:
    1. Give a formal description of the project. What’s the input and output of the problem?
        * Summary: Amazon Co-purchasing Analysis
        * Data: Text file containing metadata and review information for 548,552 products scraped from Amazon's website.
        * Problem: Implement a co-purchasing data analytics engine
            * Input:
                1. SQL-like query examining searchable and non-searchable (indirect) attributes which supports inequality operators.
                2. SQL-like query which finds the first $k$ entries with minimized evaluation cost.
                3. User pattern detection via supervised learning.
            * Output:
                1. Tuples matching the criteria provided.
                2. The first $k$ entries matching the criteria provided, with a minimized evaluation cost.
                3. Identification of common co-purchasing patterns, the customers with those patterns, and the most significant pattern.
    2. Why the problem you want to address is important? What’s its application?
        * Target Problem: Targeting suggested products which fit a given user's purchase patterns.
        * Application: E-Commerce
    3. Why it is hard? Where is the challenge?
        * Source of Difficulty:
            * Subjective product evaluation data is unstructured (in reviews) and will need to be evaluated to determine the veracity of ratings values provided.
            * Multiple data structures are needed to support the outcomes.
        * Locus of Challenge:
            * Processing and structuring data for efficient & consistent querying.
    4. Specify the goal you want to achieve (a new problem, improvement for algorithms, and/or a thorough experimental evaluation of existing algorithms).
        * Goal:
            * Identification of purchasing patterns/behaviors, including product association strength.
            * Entity cluster analysis examining for certain products which are central hubs of connectivity.
                * Cross-examination of clustering via KNN, k-means, hierarchical clustering, and quadratic discriminant analysis

2. Team:
    1. Who are the team members?
        * Catherine Dennis, Alex King, Andrew Lemly, Sean McCord, and Jarret Russell.
    2. What knowledge and skills do the team have from previous courses, projects or internships?
        * Catherine Dennis:
            * Currently working on an internship creating data visualizations using tableau for the Carson College of Business.
            * Data Analytics major with a Business minor, and have completed the following courses:
                * DATA: 115
                * CPT_S: 215, 315, 451
                * STAT: 360, 419, 437
        * Alex King:
            * Took CPT_S 437 (Machine Learning) and have many personal projects in ML as well
            * Experience working with extremely large datasets, and developing projections and values based on the data
            * Familiar with many data processing algorithms and ideas
            * Took CPT_S 315,437,350, 475 for data processing and algorithm details
        * Andrew Lemly:
            * [TODO]
        * Sean McCord:
            * Currently working for WSU's EIT Dept as a intern using MSSQL and asp.net core
            * python from CPT_S 317, 350, and 437
        * Jarret Russell:
            * Currently working in software publishing as a Sr. QA Analyst with 15 years experience in the field.
            * Certified Scrum Master, has worked in various Agile implementations with colocated and globally distributed teams.
            * Familiar with all phases of the software development lifecycle from planning and pre-production to sustainment and maintenance.
            * Developing a data pipeline with automated reporting by connecting QA data sources to Tableau using Python, R, and SQL within a Docker container.
            * Studying via the Data Analytics major with a Business minor, and have completed the following related courses:
                * DATA: 115
                * CPT_S: 215, 315, 451
                * STAT: 360, 435, 437
    3. What will be each team member’s roles and responsibilities in the current project?
        * Catherine Dennis:
            * [TODO]
        * Alex King:
            * [TODO]
        * Andrew Lemly:
            * [TODO]
        * Sean McCord:
            * [TODO]
        * Jarret Russell:
            * [TODO]

3. Dataset and Tools:
    1. Give the link and description of the dataset.
        * Link: https://snap.stanford.edu/data/amazon-meta.html
        * Description: Amazon product co-purchasinng network metadata
    2. Briefly state what tools you are considering for implementing the project.
        * Python
        * MS SQL Server Express/Azure SQL Edge
        * Docker/Podman
        * Qt5

4. Project Progress:
    * What have you done for preparing the data sets?
        * Initial assessment of data structure & ETL planning.
        * Investigation of database engine options, opting for a MS SQL Server-based system due to the team's familiarity and desire to become better acquainted with it.
    * What’s your plan for Milestone 2?
        * Implementation of ETL.
        * Construction of database, tables, and stored procedures for inserting data.
        * Implementation of view, functions, and/or stored procedures for basic summarizing & subsetting of data.
