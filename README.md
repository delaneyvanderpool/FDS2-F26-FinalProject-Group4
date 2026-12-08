## Patterns in Mate Selection: Gender, Preferences, and Decision Fatigue
Group Members: Natalie Liu, Delaney Vanderpool, Aya Suleiman 

## Summary of Findings
Regarding gender preferences, we found little to no difference in how males and females use personality traits to decide whether to see their date again, except that males tend to place slightly more emphasis on attractiveness when evaluating. However, we found slight differences in selectivity: men tend to say yes more often, while women tend to be more cautious. 
Regarding partner preferences, Aya's analysis found a very weak positive relationship between preference concentration and mutual-match rates, with a correlation of 0.084. However, the regression model showed almost no predictive value when tested on unseen data, suggesting that having more concentrated preferences does not meaningfully predict mutual-match success.
Regarding a persons goals going into the date, Delaney's analysis was inconclusive. When looking at how participants’ goals for the night affected their ratings, there wasn’t a huge change. The clearest patterns are that the first date tends to get one of the highest ratings, and people looking for a serious relationship rate a little higher overall. The model correctly predicted whether someone said "yes" 74% of the time, compared with 57% from just guessing "no." How much someone liked their date was by far the strongest predictor, while the round number had almost no effect. A person's goal for the event only slightly changed their chances of saying yes.


## Data Source
Dataset: Speed Dating Experiment
Link to Dataset: https://www.kaggle.com/datasets/annavictoria/speed-dating-experiment 

## How to download dataset
1. Click on the link and download from kaggle
2. Unzip the downloaded folder
3. Place in project directory ('data/' folder)
4. Verify: Run '00_load_data.ipynb' to confirm dataset loads properly before running individual notebooks.

## How to Run the Notebooks
1. Ensure you have Python 3 installed along with JupyterLab (or Jupyter Notebook) and the required libraries (pandas, numpy, matplotlib, seaborn, scikit-learn, statsmodels, jupyterlab).
2. Run '00_load_data.ipynb' and verify dataset is successfully downloaded.
3. Once data loading is verified, run the individual notebooks independently in any order!

## Limitations
- There were patches of missing data, which led to more rows being excluded
- Not every event had 22 rounds.
- The same people appear many times.

## References
Morelia, A. L. (n.d.). Speed dating experiment [Data set]. Kaggle. Retrieved December 6, 2026, from https://www.kaggle.com/datasets/annavictoria/speed-dating-experiment 

## Contribution Statement
- Natalie: completed Q1, assembled proposal, and outlined majority of README
- Delaney: completed Q3, assembled notebooks and created github, submitted and ensured all guidelines were met. 
- Aya: Completed Q2 analysis. Contributed to the final presentation and interpretation of findings

## AI Use
- Natalie: AI was used to clean up wording of the results interpretation and conclusion/limitations. It was also used to confirm accuracy of test/train split.
- Delaney: AI was used to improve the appearance of graphs by suggesting visual edits. It was also used to troubleshoot confusing error notifications. 
- Aya: AI was used to help improve the appearance of graphs by suggesting adjustments to visualization settings. It was also used to help with wording, clarity, and organization throughout the notebook.