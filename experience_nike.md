


## DIRECTOR OF DATA SCIENCE, DATA SCIENCE ENXPERIMENTATION AND QUANTITATIVE RESEARCH
 - Dates: 2025-09 through present
 - Reporting to: VP of Data Science Experimentation and Quantitative Research
 - Member of Data Science Experimentation and Quantitative Research Leadership Team, Data Science Leadership Team
 - Number of direct reports: 6
 - Total number reporting up through me (highest during this period): 25
 ### Nested hub-and-spoke organization structure plan
 - Assets:
    - Papers: 
        - `PAPERS/Proposal for a Centralized Hierarchical Hub-and-spoke Working Model for Rapid Experimentation in Data Science.pdf`
        - `PAPERS/Experimentation Literature Review.pdf`
        - 
 ### Paved-path access to product imagery
 - Summary: Nike has many services providing api-gated access to product imagery, but no cetnralized way to get access to many images at once, creating a blocker for computer vision model training. Further, the heterogeous nature of image access here has led to unproductive behaviors by data scientists, such as scraping our own web site to get product images quickly, or hitting our apis for single images until a sufficiently-lareg data set is acquired for model training. This is unproductive, leads to multiple sources of truth, and unnecessarily inflates our data footprint. To address this, we worked with the owners of the historical product image repository to write out their assets to the Nike data lake, assisted with providing sufficient data goernance to prevent data leaks, and then wrote a python library for data scientists. Our library scales down the code needed to query and retrieve arbitrarily large numbers of images from several hundred lines of code, down to one line. The result is an intuitive, composable library that will fit into existing data science and production workflows.
 - Computational tools: python, spark, databricks, deltalake, databricks
 - Algorithmic tools: None
 - Business impact: aligns enterprise to a single tool for product image access; reduction in data footprint, and minimized duplicated workflows will pay dividends in perpetuity  
 ### Similarity as a Service
 - Summary: Data scientists and planners frequently need to visually compare products, to identify logical replacements when something is out of stock, or to identify comps for demand planning for newly-created products. Before Similarity as a Service, there was no single enterprise perspective for how to make these comparisons, leading to duplicative work and misalignment across the enterprise for how to identify comps. Moreover, the process of comparing all products, from a visual perspective, can be incredibly expensive, leading to unnecessary over-spend on creating one-off embedding models. To address this, we built Similarity as a Service, to centralize visual comparison of products. We daily train an embedding model that we write out to Mosaic Vector DB, for optimal performance, and providing production-grade integration into a variety of key consumer-facing and internal systems at Nike, including search and recommendation on nike.com, search for the department of nike archive, the SNKRS app, supply chain and planning logistics, and cold start demand planning, to name several.
 - Computational tools: python, spark, mosaic vector DB, databricks
 - Algorithmic tools: representation learning (embedding models), graph databases
 - Business impact: we've aligned Nike to an enterprise perspective on product comparison, and centralized model training and inference to one highly-optimized service, leading to significant reduction in compute spend and data footprint

 ### Digitizing the Department of Nike Archive Physical Products
 - Summary: The department of nike archive houses physical products of historical or research importance for designers and archivists on campus. 
 ### 2D->3D modeling

## DIRECTOR OF DATA SCIENCE CORE, DATA SCIENCE AND ANALYTICS
- Dates: 2024-03 through 2025-09
- Reporting to: VP of Data Science
- Number of direct reports: 6
- Total number reporting up through me (highest during this period): 15
### Led Databricks Platform Migration for the organization
### Court Vision (GraphRAG)
### ARIMAX Forecasting Experimentation Framework
### LLM and Agentic Evaluation Framework


## DIRECTOR OF DATA SCIENCE CORE, CONSUMER DATA SCIENCE
- Dates: 2020-03 through 2024-03
- Reporting to: Senior Director, Data Science Core
- Number of Direct Reports: 4
- Total number reporting up through me (highest during this period): 8
### Color Proportionality
### Apparel Aesthetics
### Image Annotation Workflow Optimization
### Solution Architecture for human-in-the-loop product image annotation optimization
- Assets:
    - Papers: `PAPERS/Scale AI Pilot Evaluation and Next Steps.pdf`

## SENIOR DATA SCIENTIST IN DATA SCIENCE CORE, CONSUMER DATA SCIENCE
- Dates: 2019-06 through 2020-03
- Reporting to: Director, Data Science Core
### Data Science Factory 
### Recommender System data engineering
### Recommender System performance optimization
- 
### Consumer Data Science spark performance optimization 
- Summary: after joining consumer data science from Intel and looking around at the tools people were using, I realized everyone was working on unoptimized spark clusters. I created stanards and recommendations for how to configure new clusters for optimal performance, and was then promoted to admin for our databricks account, which let me roll out these changes in a more principled way.
- Computational tools: python, spark, benchmarking
- Algorithmic tools: spark optimization knowledge
- Business impact: not adequately measured, but the changes were rolled out passively, updating clusters when they went down. Reports were that compute was much more efficient
