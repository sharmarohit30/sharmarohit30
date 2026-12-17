# Hi, I'm Rohit Sharma

I build computer vision and data analysis tools in Python. Explore a live image editor or follow a sales analysis from a plain-English question to the SQL behind the answer.

## Featured projects

### [Vision Studio](https://github.com/sharmarohit30/vision-studio)

Upload a photo to classify it, find objects or change the background. [Try the live demo](https://sharmarohit30.github.io/vision-studio/) with a street photo to see how the detector separates people and vehicles.

I fine-tuned a pet breed classifier that reached **89.86% top-1 accuracy** on 3,669 Oxford-IIIT Pet test images. That score applies to the [evaluated checkpoint](https://github.com/sharmarohit30/vision-studio/blob/main/results/oxford-pets-test.json). The browser demo uses separate pretrained models.

### [Data Analyst AI Agent](https://github.com/sharmarohit30/data-analyst-ai-agent)

Ask a question about a CSV or Excel file and inspect the chart, result table and SQL behind the answer. I built the app with FastAPI and DuckDB.

[Try the sales walkthrough](https://github.com/sharmarohit30/data-analyst-ai-agent#try-the-sales-demo) to compare revenue across four categories using sample data. Demo mode runs locally without an API key.

#### How to check the answer

Ask **Which category had the most revenue?** The agent groups 192 synthetic sales records and sums revenue for each category. Compare the displayed SQL with this query.

```sql
SELECT category, SUM(revenue) AS total_revenue
FROM data
GROUP BY category
ORDER BY total_revenue DESC
LIMIT 10;
```

Electronics leads with **2,047,157** out of **3,084,704** in total revenue. Each category has 48 records, so the difference comes from units sold and unit prices.

## Tools I use

**Computer vision** · PyTorch, TorchVision, Transformers.js  
**Data and APIs** · Python, SQL, pandas, DuckDB, FastAPI  
**Testing** · Playwright, GitHub Actions
