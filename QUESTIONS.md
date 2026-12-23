# CIC-IDS2017 · Questions and answers

**ZhuSab** · Sabina Turatbek & Inzhu Zhakuova

The references use saved execution numbers. **01** is [the detector notebook](01_detector.ipynb) and **02** is [the leakage experiment](02_leakage_experiment.ipynb). For example, 01 [5] refers to input cell 5 in the detector notebook. The [report](report/report.pdf) includes the corresponding figures and tables.

## Task 1. Data audit

**1. Which audit finding poses the greatest risk to evaluation?**

Repeated flows can put the same example on both sides of the split. We counted 331,200 duplicate rows (11.70%) before cleaning. In naive A, 103,693 of 424,612 test rows had a matching training vector. For nearly a quarter of that test set, a correct prediction could reflect familiarity with the input. Even a lower score would leave the test compromised.

*Evidence* · 01 [5, 9] · 02 [7]

**2. Why does Monday contain only benign traffic, and how is it useful?**

The [data collectors](https://www.unb.ca/cic/datasets/ids-2017.html) used Monday to record normal activity and began the attack scenarios on Tuesday. All 529,918 Monday flows carry the BENIGN label. Any alert on a held-out Monday flow is therefore a false alarm. In fact, 16 of the 96 false alarms from gradient boosting came from Monday. With no attacks that day, we cannot estimate recall from Monday alone.

*Evidence* · 01 [3, 37]

## Task 2. Cleaning and splitting

**3. Why remove duplicates before splitting?**

If we split first, one copy can survive in training and another in testing even after we deduplicate each part separately. We kept one row per unambiguous vector before assigning rows to splits. We checked again after conversion to float32 because rounding created new matches. Removing 343 validation rows and 364 test rows left zero matches between every pair of splits.

*Evidence* · 01 [10, 15–16] · 02 [7]

**4. Why remove columns first? What happens if we drop Destination Port later?**

Two flows that differ only by port look distinct during deduplication but identical to a detector that never sees the port. When we tried that order, 299,350 duplicates reappeared. We therefore removed the port and repaired invalid values first. This also let us identify 311 remaining feature vectors that carried both binary labels.

*Evidence* · 01 [5, 10, 19]

**5. Which preprocessing steps learn from the data, and why does that matter?**

The imputer learns column medians, the variance filter identifies constant columns, and the scaler estimates means and standard deviations. We fitted these steps on training rows only. Otherwise, the held-out distribution would affect the model inputs. The log1p transform, clipping at zero and flagging missing TCP windows use fixed rules. The separate audit identified redundant columns before splitting.

*Evidence* · 01 [7, 10, 13–14]

## Task 3. Classical baselines

**6. What does each baseline tell us beyond the MLP result?**

Logistic regression shows how far a linear model gets. Its validation PR-AUC was 0.97760, but it missed every Bot flow on the test set. Boosting shows what a different nonlinear model can do. Its validation PR-AUC was 0.99995 against the MLP mean of 0.99975. On test, boosting made 96 false alarms, compared with 205 for MLP seed 42.

*Evidence* · 01 [29, 31–34]

**7. Why do trees work well with tabular flow features?**

A packet count can mean different things for a short exchange and a long connection. A tree can split on duration first, then apply a different packet-count threshold in each branch. Logistic regression needs explicit interaction terms to express that pattern. On SSH-Patator, boosting caught all 483 flows while logistic regression caught 18. The counts illustrate the gap without identifying a particular tree rule.

*Evidence* · 01 [21–22, 34]

## Task 4. Training the MLP

**8. What does pos_weight change, and how was its value chosen?**

In binary cross-entropy, pos_weight multiplies the loss term for an attack. We divided the 1,304,087 benign training flows by the 235,325 attacks, giving 5.542. An attack therefore contributes about 5.54 times the loss of an equally wrong benign prediction. This balances the total class weights. We chose the decision threshold separately on validation data.

*Evidence* · 01 [17, 25, 30–31]

**9. Why use validation data for early stopping?**

Selecting an epoch is a tuning decision. Looking at test scores after every epoch would let test noise influence which weights we keep. We saved the best validation PR-AUC and allowed five epochs without improvement. All runs reached the 30-epoch limit, but for seed 44 we restored epoch 29. The test set played no role in that choice.

*Evidence* · 01 [25, 27, 29]

**10. How much do the three seeds vary, and how should we interpret the gap?**

Across seeds 42, 43 and 44, the validation standard deviations were 0.00002 for PR-AUC and 0.00021 for F1. The test PR-AUC standard deviation was 0.0000143. Boosting led the MLP mean by 0.000210 on test, about 15 times that spread. This comparison covers initialisation and batch order on one split. A different week could change the ranking.

*Evidence* · 01 [29, 32]

## Task 5. Evaluating the detector

**11. Why use PR-AUC as the primary metric instead of accuracy?**

Calling every flow BENIGN gives 84.72% accuracy while detecting zero attacks. We used average precision for PR-AUC to see how reliably the model ranks attacks as we vary the threshold. We also checked recall by attack family. Logistic regression reached 92.84% overall recall yet missed every Bot and web attack in the test set.

*Evidence* · 01 [29, 32, 34–35]

**12. How many false alarms should a SOC expect per million flows per day?**

Boosting raised 96 false alarms among 279,147 benign test flows, an FPR of 0.03439%. With the raw traffic mix, 80.30% of a million daily flows would be benign. Multiplying 803,000 by 96/279,147 gives about 276 false alarms per day. If all one million flows were benign, the estimate would be 344. Both estimates assume a stable FPR.

*Evidence* · 01 [3, 17, 33, 35]

**13. How much does a vendor's claim of 99.9% accuracy tell us?**

Boosting reached 99.915% accuracy here and still missed 80 of 210 Bot flows. A vendor could meet the advertised figure while missing more than a third of this family. We would ask for the traffic mix, the threshold, false alarms per day and recall by family on a later capture from the intended network.

*Evidence* · 01 [32–35, 37]

## Task 6. Leakage experiment

**14. Which metric changed most between the clean and naive pipelines, and why?**

For boosting with the same features (A), precision fell most, by 0.240 percentage points. The false positive rate roughly tripled. Conflicting labels accounted for 188 of 561 errors. Excluding these rows raised F1 from 0.99667 to 0.99740. With the port retained (B), recall rose most, by 0.178 points. Copies, global preprocessing and a different traffic mix changed together, so we cannot isolate one cause.

*Evidence* · 02 [6–8, 10–11]

**15. How could a reviewer detect leakage in another study?**

Request the split indices and feature list. Rebuild the splits, hash rows without labels or row IDs, and compare all three pairs before and after preprocessing. Distinct indices alone can hide identical inputs. Inspect where each fit occurs, then check that only validation scores guide tuning. The saved manifests support reconstruction. A separate split by day can reveal dependence on the same campaign.

*Evidence* · 01 [14–18, 31] · 02 [6–7]
