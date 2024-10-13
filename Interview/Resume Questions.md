## TRDDC \[Systems Engineer\]
- Engineered a **Data Migration Co-Pilot** tool: automating data mapping and transformation.
- Deployed tool on **Cloud** as an **API Service** for seamless integration with BUs.
- Enhanced **Enumerative Search Synthesizer**, for advanced search capabilities and **Program Synthesis** efficiency.
- Conducted **Benchmark Testing**, and optimizing **DSLs** for enhanced tool performance.
- Authored impactful **Research Papers** in the field of **Neuro-Symbolic AI**.
- Integrated **LLM** for improved accuracy in existing tool.

## Amazon SDE Intern
- Published oversized Amazon SNS/SQS messages, addressing **critical message size challenges**.
- Automated an existing system through **RESTful APIs**.
- Significantly **reduced service latency**, resulting in annual savings of approximately **INR 2.8M**.
- Implemented **Amazon Kinesis Firehose** for enhanced system monitoring using **Business Metrics**.
- Demonstrated extensive **AWS** proficiency in SNS/SQS, S3, SWF, DynamoDB, CloudWatch, Lambda, and more.
- Optimized performance across various services, contributing to efficiency in **OE-related** tasks.

### What is Data Migration?
Data migration is a process in which the data is migration from the source system, which can be a legacy or on-premise system to a target system which is generally more robust/versatile that the source system or it could be on a cloud.
A typical data migration project involves two major steps:
1. Data Matching: This step involves matching the source and target system, particularly the source and target fields.
2. Data Transformation: This step actually migrates the data from the source system to the target system.

### What is our Data Migration tool?
There are a lot of data migration tools already available in the market, but they don't actually solve the problem that is faced by many migration projects which is the manual efforts put into the migration. A normal migration project involves ... of manual effort hours, then there is major issue of human error involved, validation issues as well.
The tool we developed mitigates these problems. Using ML algorithms, we generate a skeleton structure of the ideal source-target matching and after manual validation, we generate the corresponding transformation rules using technique called as Program Synthesis. In program synthesis, we take in a specification as an input, and generate a set of programs which would satisfy this specification.

### How Matching Works?
Follows paradigm of latent variable inference and the algorithm used is Expectation Maximization. The matching tool infers the latent variables like logical names, semantic types at the Expectation step and optimizes the associated parameters at the Maximization step.
Also, the tool is capable of Active Learning, in which we find out which variables the tool should ask feedback for so that the Maximization step benefits most out of it. In our particular use case, the latent variables are the target fields.

### Business Impact?
We had done POCs and Pilots with 4 different TCS internal BUs and were successful in deploying and integrating our solution with their product.
We were successfully able to cut down the manual efforts by 40-50% based on one of the end-to-end migration project carried out by one of the BUs we deployed our product to.

Also, we had filed 2 patents and published around 10 research papers in various conferences such as ICSE, SANER and LLM4Code in both industrial and research track.

## Projects

### What is Abstract Review Summarization?
This was our final year ML project. It was about summarizing the reviews of a given product (at that time, we did it for Amazon products) and to provide an overall sentiment score of whether the product is good or bad like a rating out of 5 star. It is worth noting that the project target towards abstractive summarization rather than extractive summarization, which basically just extracts the parts of the sentences and doesn't take the meaning into context. Also, we gave the strength and weakness of that product.
For the dataset, we scraped the reviews from Amazon.com, performed all the cleaning and structuring of data, the training of the model and wrote a research paper for the same.

Significance of this project: At that time, the reviews provided on Amazon were very raw and the user had to go through most of the reviews to get an idea if the product is good. Hence, the abstract summary of review along with a sentiment score and highlighted keywords, proved useful to make the user a decision regarding that product.

Technologies used: an Attentional Sequence‐to‐Sequence RNN model with Encoder‐Decoder capabilities and Pointer Generator
Network to boost performance. Hosted it online using FASTApi.

### What is Weather Monitoring Station?
This was our second year project. We had built a device to forecast the local weather conditions. We built a device, which captured the current surrounding weather conditions in real‐time, and used the 1-hr average window over the day to predict the weather conditions for the following days.
It used various parameters such as humidity, temperature, pressure, wind speed, precipitation and AQI which was measured using CO<sub>2</sub> sensor.
For the dataset, we used the open source Indian weather dataset.

Significance of this project: To generate a weather forecasting report for a local area.

Technologies used: Arduino microcontroller as hardware, Time Series Forecasting using ARIMA model. Hosted it online on AWS EC2.

### What is Alzheimer's Disease Detection?
This was our third year project. We developed a mobile game to test navigating skills of a user and predict the probability of
having the disease on our own generated dataset.

Significance of this project: For early detection of Alzheimer's Disease in old-age patients.

Technologies used: C#, Unity game engine, Ensemble Learning.

### What is COVID-19 Report?
This was a side project, in which I performed the analysis, visualizations and predictions of the then covid conditions in various different countries.
Performed the gathering, cleaning, interactive visualization and SIRD prediction of data.

### What is Real‐Time Speech‐to‐Text with Feature Extraction?
This was another side project, in which I built a voice prescription tool. I used feature extraction from speech using fuzzy logic, MFCC and DTW. Finally, generating a medical prescription based on the extracted features.

## Tips in General
### Have you solved this coding question previously?

The question seems familiar, and I believe I may have encountered a similar type of question before. Well, I don't remember the exact details, but I can try to solve this question.