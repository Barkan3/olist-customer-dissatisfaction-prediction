# Predicting low ratings after delivery | Olist

Which customers might give an order one or two stars? This project uses 95,824 delivered, rated orders to flag potential dissatisfaction after delivery and before a review. The model uses 23 inputs, including delivery delays, shipping costs and order composition. Review scores define the target and are excluded from the inputs.

[Explore the notebook](notebooks/Olist_Analysis.ipynb) · [Read the report](report.pdf) · [Get the data](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The notebook and report are in Turkish. The report retains the original page numbers after removal of the submission cover.

## Why accuracy can mislead

Only 12.8% of orders received a low rating. A classifier that always predicts a rating of three or higher gets 87.20% accuracy while missing every low rating. The table shows the saved results on 19,165 held-out orders after a stratified 80/20 split.

| Model | Accuracy | Recall | Precision | F1 |
|---|---:|---:|---:|---:|
| Majority baseline | 87.20% | 0% | 0% | 0 |
| Decision tree | 83.05% | 53.02% | 38.30% | 0.4447 |
| K-nearest neighbors | 88.08% | 25.71% | 57.78% | 0.3559 |

The tree caught roughly twice as many low ratings as KNN. Its precision means that only about 38 of every 100 alerts corresponded to low ratings. A support team would need to weigh that workload against the cost of missing unhappy customers.

![Confusion matrices for the three classifiers](images/classification.png)

## Delivery and customer behavior

Low ratings were more common for late deliveries (62.4%) than for on-time deliveries (9.3%). The comparison describes an association. It does not establish how much a delivery intervention would change ratings.

![Low ratings by delivery status](images/delivery.png)

K-means separated a smaller group of 2,801 higher-spending repeat shoppers from the rest of the customer base. The chart projects the clusters onto two principal components.

![Customer clusters projected onto two dimensions](images/segments.png)

Apriori used only the 727 orders containing at least two categories. In that subset, 38% of baskets with toys also contained baby products. The pair appeared in just 19 orders, so the rule is a candidate for testing before a broad rollout.

## Run in Google Colab

1. Download the linked Olist dataset and extract the nine CSV files.
2. Open [Colab](https://colab.research.google.com/) and upload notebooks/Olist_Analysis.ipynb using File → Upload notebook.
3. In the Files sidebar, upload all nine CSVs directly to /content. Wait for the uploads to finish, then select Runtime → Run all. Upload the CSVs again if the runtime resets.

## Run locally

With Python and Jupyter installed, put the nine CSVs directly in a folder named data at the repository root. Run these commands from the repository root.

```bash
python -m pip install -r requirements.txt
jupyter notebook notebooks/Olist_Analysis.ipynb
```

The notebook includes saved results from the original run. Package versions are not pinned to that environment. Model selection uses five-fold cross-validation and can take time.

## Credits

Data from Olist, Brazilian E-Commerce Public Dataset by Olist, linked above. Raw CSVs are excluded. This coursework builds on a course starter notebook. The notebook and report document the use of ChatGPT and Codex for coding, analysis and writing.
