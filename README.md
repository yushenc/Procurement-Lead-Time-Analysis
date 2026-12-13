# Procurement lead times by spending area

[Data preparation](data_preparation_EDA.ipynb)  | [Regression and tests](models_and_tests.ipynb) | [Step-by-step exploration](data_preparation_EDA_original.ipynb)

**Where could planning around the median leave procurement managers short on time?**

For items on standard purchase orders with three-way matching and the invoice recorded before goods receipt, the model estimated a median lead time of **6.75 days** for Trading & End Products and **14.10 days** for Packaging. At the 90th percentile, the comparison reversed. The estimates were **64.80 days** for Trading & End Products and **32.08 days** for Packaging.

Lead time runs from item creation to the first recorded goods receipt. A manager planning around a one-week median for Trading & End Products could leave too little time for slower orders.


## Where to investigate first

The blue dots show typical lead times (P50). The orange diamonds show when 90% of comparable items are estimated to have a first receipt on record (P90). The chart holds item category and purchasing document type constant.

![Estimated median and 90th-percentile lead times for standard purchase orders with three-way matching and invoice before goods receipt. Titanium Dioxides has the highest estimates at both percentiles.](visuals/lead-times-by-spending-area.png)

I flagged groups whose estimated lead time was **at least seven days longer than Packaging’s at P50 or P90**. All six flagged groups met the cutoff at P90, and four also met it at P50. I would start with the three identified spending areas below, each with at least 1,500 items.

| Spending area | Median vs. Packaging | P90 vs. Packaging|
| --- | ---: | ---: |
| Titanium Dioxides | +43.38 days | +59.34 days |
| Trading & End Products | −7.35 days | +32.72 days |
| Pigments & Colorants | +7.77 days | +21.88 days |

The other three groups require different follow-up. **Workforce Services** (107 items) and **Commodity Resins** (386 items) have smaller samples, so their P90 estimates warrant caution. For **Spend Area Unidentified** (2,618 items), I would first trace the items to their spending areas.

Confirming lateness requires promised and actual delivery dates. A first receipt may cover only part of a shipment or be recorded after arrival.

**Questions for procurement managers:**
1. Do purchasing plans already allow for consistently longer lead times?
2. Are the longest waits concentrated among a few vendors?
3. Which orders took longer than their agreed delivery windows? 

## How the analysis works

1. **Prepare the data.** I matched creation and receipt timestamps across 1,595,923 events. Of 234,447 items created in 2018 with a recorded receipt, 6,963 had their first receipt in 2019. I kept them because a December 31 cutoff would have excluded some of the longest waits.
2. **Compare 17 spending-area groups.** Requiring at least 30 items per group left 234,445 items. The 17 groups include Spend Area Unidentified, which combines 33 items already labeled that way with 2,585 missing a spending area. I used quantile regression for P50 and P90 and linear regression for the mean, adjusting for item category and document type. Packaging, the largest group, served as the reference.
3. **Check sensitivity.** I refit the models after excluding only the 2,585 items with missing spending areas. The remaining 231,860 items still covered all 17 groups, and the same six met the seven-day cutoff.

<details>
<summary><strong>Data quality check — could missing receipts hide longer waits?</strong></summary>

Among 2018 items that required a receipt and had no deletion event, 7,720 lacked a recorded receipt. Buyers created 62.2% of those items in November or December. In December, the missing receipt rate reached 26.19% even as purchasing volume fell.

![Monthly purchase order volume falls in December while the share of items missing a recorded receipt rises sharply.](visuals/missing-receipts-by-month.png)

Some purchases may still have been open when the event log ended. Excluding them could make longer waits look less common.

</details>

These estimates describe one company’s history. Lead times for items from the same vendor or purchase order may be correlated. The models did not account for this clustering, so the reported standard errors may be too small. I did not test predictions on future orders.

## Reproduce the analysis

1. Download **BPIChallenge2019CSV** from the [challenge page](https://icpmconference.org/2019/icpm-2019/contests-challenges/bpi-challenge-2019/). Extract the file to `data/BPI_Challenge_2019.csv`.
2. From the repository root, install the [required packages](requirements.txt) and start JupyterLab. The notebooks used Python 3.14.2 and require Python 3.12 or newer for their syntax.

   ```bash
   python -m pip install -r requirements.txt
   python -m jupyterlab
   ```

3. Run [data preparation and EDA](data_preparation_EDA.ipynb) to create both datasets in `data/processed/`.
4. Run [regression models and statistical tests](models_and_tests.ipynb) for the estimates, joint Wald tests, and sensitivity analysis.

The optional [full exploratory notebook](data_preparation_EDA_original.ipynb) shows the intermediate checks for missing values, repeated receipts, and outliers. Running it overwrites the same two CSVs as step 3.

**Data source** · van Dongen, B. F. (2019). [BPI Challenge 2019](https://doi.org/10.4121/uuid:d06aff4b-79f0-45e6-8ec8-e19730c248f1). 4TU.Centre for Research Data.
