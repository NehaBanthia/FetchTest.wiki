# ER Diagram

[![](https://mermaid.ink/img/pako:eNqFVcGOozAM_RXEeeYHel7tZS8r7RUpcoOhkSDJJs50q07_fZ1AhgClwwGBn7Hfs1_aey1Ni_WpRvdDQe9gbHSjg0d3b3TFl2qrEPj2-9f07gkIK8J_NL1LhxxoRZvCakROGO2EDeBJDKZXeos4M5RFlBcgSX1gdTaMAFN4RKTRksv2xt0O2GS4JDSHhIYx93hEUdL2B1UcdmXi2YFuv2koMvAzA7bfxc7g4nQLcqm02ATJWJGARX0M7_hnrZ-f7-_mPtWqTtUFfBL3NN5oRTgeiCk6vKJbyloGlNvF-ks3hxKVpYOGZ8PWEtYoTV4gOI1t1Q0G6BAWbC9v9M5wT_0WY8JL0LHuBuuUVv5yYNTRtKq7PYVmNnAF1x58vdazMLXBSR7Lc64Z5PHyANkSQVPFdbIjYz8v5nGKeOqCX3mGYBDeIn9VTDAe3P2-YjSva66425h44ZOvlG_9nbRs03j0zNU6JbHkmnJ3UY3IujskeWH1Hwqv61NhwZGOIudOxbg5ncchCFyPJHqws5XWBf4G0KToJr42sIw9ja8boO95L3t1K1jjNZFYV1-l7MSt0Exkav8odrHZlSiPWHp-gddv9YhuBNXyj3raZ1PTBUds6hM_tthBGKipuSOnQiDz56ZlfSIX8K0ONnp1_ieYgo__susqlg?type=png)](https://mermaid.live/edit#pako:eNqFVcGOozAM_RXEeeYHel7tZS8r7RUpcoOhkSDJJs50q07_fZ1AhgClwwGBn7Hfs1_aey1Ni_WpRvdDQe9gbHSjg0d3b3TFl2qrEPj2-9f07gkIK8J_NL1LhxxoRZvCakROGO2EDeBJDKZXeos4M5RFlBcgSX1gdTaMAFN4RKTRksv2xt0O2GS4JDSHhIYx93hEUdL2B1UcdmXi2YFuv2koMvAzA7bfxc7g4nQLcqm02ATJWJGARX0M7_hnrZ-f7-_mPtWqTtUFfBL3NN5oRTgeiCk6vKJbyloGlNvF-ks3hxKVpYOGZ8PWEtYoTV4gOI1t1Q0G6BAWbC9v9M5wT_0WY8JL0LHuBuuUVv5yYNTRtKq7PYVmNnAF1x58vdazMLXBSR7Lc64Z5PHyANkSQVPFdbIjYz8v5nGKeOqCX3mGYBDeIn9VTDAe3P2-YjSva66425h44ZOvlG_9nbRs03j0zNU6JbHkmnJ3UY3IujskeWH1Hwqv61NhwZGOIudOxbg5ncchCFyPJHqws5XWBf4G0KToJr42sIw9ja8boO95L3t1K1jjNZFYV1-l7MSt0Exkav8odrHZlSiPWHp-gddv9YhuBNXyj3raZ1PTBUds6hM_tthBGKipuSOnQiDz56ZlfSIX8K0ONnp1_ieYgo__susqlg)

# Queries
### What are the top 5 brands by receipts scanned for most recent month?
```
SELECT B.ID, COUNT(RI.ID) AS NUM_SCANS
FROM RECEIPT AS R
JOIN RECEIPT_ITEM AS RI ON R.ID = RI.RECEIPT_ID
JOIN ITEM AS I ON RI.ITEM_ID = I.ITEM_ID
JOIN BRAND AS B ON I.BRAND_ID = B.ID
WHERE EXTRACT(MONTH FROM R.DATE_SCANNED) = EXTRACT(MONTH FROM CURRENT_TIMESTAMP)
  AND EXTRACT(YEAR FROM R.DATE_SCANNED) = EXTRACT(YEAR FROM CURRENT_TIMESTAMP)
GROUP BY B.ID
ORDER BY NUM_SCANS DESC
LIMIT 5
```

### How does the ranking of the top 5 brands by receipts scanned for the recent month compare to the ranking for the previous month?
Ranking for recent month
```
SELECT B.ID, COUNT(RI.ID) AS NUM_SCANS
FROM RECEIPT AS R
JOIN RECEIPT_ITEM AS RI ON R.ID = RI.RECEIPT_ID
JOIN ITEM AS I ON RI.ITEM_ID = I.ITEM_ID
JOIN BRAND AS B ON I.BRAND_ID = B.ID
WHERE EXTRACT(MONTH FROM R.DATE_SCANNED) = EXTRACT(MONTH FROM CURRENT_TIMESTAMP)
  AND EXTRACT(YEAR FROM R.DATE_SCANNED) = EXTRACT(YEAR FROM CURRENT_TIMESTAMP)
GROUP BY B.ID
ORDER BY NUM_SCANS DESC
LIMIT 5
```

Ranking for previous month
```
SELECT B.ID, COUNT(RI.ID) AS NUM_SCANS
FROM RECEIPT AS R
JOIN RECEIPT_ITEM AS RI ON R.ID = RI.RECEIPT_ID
JOIN ITEM AS I ON RI.ITEM_ID = I.ITEM_ID
JOIN BRAND AS B ON I.BRAND_ID = B.ID
WHERE EXTRACT(MONTH FROM R.DATE_SCANNED) = EXTRACT(MONTH FROM CURRENT_TIMESTAMP - INTERVAL '1' MONTH)
  AND EXTRACT(YEAR FROM R.DATE_SCANNED) = EXTRACT(YEAR FROM CURRENT_TIMESTAMP - INTERVAL '1' MONTH)
GROUP BY B.ID
ORDER BY NUM_SCANS DESC
LIMIT 5
```
Compare result of both queries
### When considering average spend from receipts with 'rewardsReceiptStatus’ of ‘Accepted’ or ‘Rejected’, which is greater?
```
SELECT REWARDS_RECEIPT_STATUS, AVG(TOTAL_SPENT)
FROM RECEIPT
WHERE REWARDS_RECEIPT_STATUS = 'Accepted' OR REWARDS_RECEIPT_STATUS = 'Rejected'
GROUP BY REWARDS_RECEIPT_STATUS
```

### When considering total number of items purchased from receipts with 'rewardsReceiptStatus’ of ‘Accepted’ or ‘Rejected’, which is greater?
```
SELECT REWARDS_RECEIPT_STATUS, AVG(PURCHASED_ITEM_COUNT)
FROM RECEIPT
WHERE REWARDS_RECEIPT_STATUS = 'Accepted' OR REWARDS_RECEIPT_STATUS = 'Rejected'
GROUP BY REWARDS_RECEIPT_STATUS
```

### Which brand has the most spend among users who were created within the past 6 months?
```
SELECT B.ID, B.NAME, SUM(RI.FINAL_PRICE) AS TOTAL_SPEND
FROM RECEIPT AS R
   JOIN USER AS U ON U.ID = R.USER_ID
   JOIN RECEIPT_ITEM AS RI ON R.ID = RI.RECEIPT_ID
   JOIN ITEM AS I ON I.ID = RI.ITEM_ID
   JOIN BRAND AS B ON B.ID = I.BRAND_ID
WHERE U.CREATED_DATE >= CURRENT_TIMESTAMP - INTERVAL '6' MONTH
GROUP BY B.ID, B.NAME
ORDER BY TOTAL_SPEND DESC
LIMIT 1
```

### Which brand has the most transactions among users who were created within the past 6 months?
```
SELECT B.ID, B.NAME, COUNT(RI.ID) AS TOTAL_TRANSACTIONS
FROM RECEIPT AS R
   JOIN USER AS U ON U.ID = R.USER_ID
   JOIN RECEIPT_ITEM AS RI ON R.ID = RI.RECEIPT_ID
   JOIN ITEM AS I ON I.ID = RI.ITEM_ID
   JOIN BRAND AS B ON B.ID = I.BRAND_ID
WHERE U.CREATED_DATE >= CURRENT_TIMESTAMP - INTERVAL '6' MONTH
GROUP BY B.ID, B.NAME
ORDER BY TOTAL_TRANSACTIONS DESC
LIMIT 1
```

### To identify data quality issues we can use several queries:

#1. Missing Values:
SELECT *
FROM RECEIPTS 
WHERE _ID IS NULL OR CREATED_DATE IS NULL OR DATE_SCANNED IS NULL OR TOTALSPENT IS NULL;

#2. Inconsistent Formatting:
SELECT *
FROM USERS 
WHERE LEN(STATE) <> 2;

#3. Duplicate Records:
SELECT _ID, COUNT(*)
FROM RECEIPTS 
GROUP BY _ID
HAVING COUNT(*) > 1;

#4. Data Integrity:
SELECT *
FROM RECEIPTS r
LEFT JOIN USERS u ON r.USERID = u._ID
WHERE u._ID IS NULL;

### Construct an email or slack message that is understandable to a product or business leader who isn’t familiar with your day to day work. This part of the exercise should show off how you communicate and reason about data with others. Commit your answers to the git repository along with the rest of your exercise.

Subject: Data Quality Review: Action Items and Next Steps

Hi [Name],

I hope this message finds you well. I wanted to provide an update on our recent data quality review and discuss some action items moving forward.

Questions About the Data:

Are you familiar with the data schemas provided, and do you have any questions or concerns about the data structure?
Do you have specific expectations or requirements regarding data quality and accuracy for our analysis?

Discovery of Data Quality Issues:
We identified potential data quality issues through a series of checks and validations, including:
1.Reviewing data sources and schemas for completeness and accuracy.
2.Conducting data profiling and analysis to detect anomalies and inconsistencies.
3.Cross-referencing data with external sources and stakeholders to ensure accuracy.

Resolving Data Quality Issues:
To address these data quality issues effectively, we need:
1.Clear guidelines and criteria for data validation and quality assurance.
2.Collaboration with data engineers and domain experts to implement data cleaning and preprocessing procedures.
3.Access to additional resources or tools for data validation and quality monitoring.

Optimizing Data Assets:
To optimize our data assets and improve overall data quality, we require:
1.Insights into specific use cases or analysis requirements to prioritize optimization efforts.
2.Feedback and input from end users or stakeholders to understand their data needs and preferences.
3.Resources and support for ongoing data governance and quality improvement initiatives.

Performance and Scaling Concerns:
In production, we anticipate potential challenges related to data volume, processing speed, and resource utilization. To address these concerns, we plan to:
1.Implement optimization techniques such as indexing and query tuning to improve query performance.
2.Monitor system performance and scalability metrics closely and iterate on optimizations as needed.
3.Invest in scalable infrastructure and data management solutions to support future growth and demand.

I'm happy to discuss these points in more detail or answer any questions you may have. Please let me know a convenient time to connect.

Best regards,
Neha



