# Hi, I'm Rohit Sharma

I'm a final-year computer science student at JECRC University in Jaipur, studying AI and machine learning. I work mostly in Python. My two main projects started with questions I wanted to answer for myself.

[Portfolio](https://sharmarohit30.github.io/rohit-portfolio/) · [Project walkthroughs](https://sharmarohit30.github.io/rohit-portfolio/#architecture)

### [Vision Studio](https://github.com/sharmarohit30/vision-studio)

How well can a browser separate a person from a busy street? I built [a photo editor](https://sharmarohit30.github.io/vision-studio/) where you can compare the original image with a mask, change the background and check the edges.

I fine-tuned a pet breed classifier that reached **89.86% top-1 accuracy** on 3,669 Oxford-IIIT Pet test images. That score applies to the [evaluated checkpoint](https://github.com/sharmarohit30/vision-studio/blob/main/results/oxford-pets-test.json). The browser demo uses separate pretrained models.

### [Data Analyst AI Agent](https://github.com/sharmarohit30/data-analyst-ai-agent)

Which category earned the most revenue? My FastAPI app shows the result alongside the DuckDB query that calculated it, so you can check the grouping and totals yourself.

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
