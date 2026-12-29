# Mall Shopper Segmentation
Practical Exam Set B · Unsupervised Learning

Compare K-Means, Ward clustering and DBSCAN on 200 [mall customers](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python). The notebook tests five new shoppers and saves a two-feature classifier.

![Income and age against spending score](segments.png)

## Run locally
Use Python 3.12 in a fresh environment. Keep Mall_Customers.csv in this directory.

```shell
pip install -r requirements.txt
jupyter notebook MallShopperSegmentation_UnsupervisedLearning.ipynb
```

Run all cells in order to regenerate both joblib files. Load only trusted model files. AnnualIncome is measured in thousands of US dollars.

## Shopper personas
- **Big Spenders** average $86,500 in income and score 82.1, the highest mean in the sample.
- **Young Aspirers** average 25.3 years and score 79.4 despite an average income of $25,700.
- **Everyday Shoppers** sit near the centre, with income of $55,300 and a score of 49.5.
- **Budget Shoppers** combine modest income ($26,300) with a low score of 20.9.
- **Careful Spenders** have the highest average income ($88,200) and the lowest score (17.1).


