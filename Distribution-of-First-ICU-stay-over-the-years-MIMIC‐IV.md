WITH first_icu AS (
  SELECT
    icu.subject_id, icu.hadm_id, icu.stay_id, icu.intime,
    ROW_NUMBER() OVER (PARTITION BY icu.subject_id ORDER BY icu.intime) AS rn
  FROM `physionet-data.mimiciv_3_1_icu.icustays` icu
),
adult_first AS (
  SELECT f.*, p.anchor_year, p.anchor_age
  FROM first_icu f
  JOIN `physionet-data.mimiciv_3_1_hosp.patients` p
    ON f.subject_id = p.subject_id
  WHERE f.rn = 1
    AND (p.anchor_age + (EXTRACT(YEAR FROM f.intime) - p.anchor_year)) >= 18
)
SELECT * FROM adult_first;



<img width="1626" height="750" alt="image" src="https://github.com/user-attachments/assets/21fd5fe1-ae36-4e6e-92f9-ffd9175843ea" />


The visualization clearly shows two clusters of lines. One cluster is located at the top half of the chart, with counts primarily ranging from approximately 40 to 100. The second cluster is at the bottom half of the chart, with counts generally below 30. This suggests that - first ICU stays count grouped by month and year - data, has a bimodal distribution, meaning it has two peaks.


#==================================================================================================================================================#

WITH first_icu AS (
  SELECT
    icu.subject_id, icu.hadm_id, icu.stay_id, icu.intime, icu.outtime, round(icu.los, 2) AS los_in_days,
    ROW_NUMBER() OVER (PARTITION BY icu.subject_id ORDER BY icu.intime) AS rn
  FROM `physionet-data.mimiciv_3_1_icu.icustays` icu
),
adult_first AS (
  SELECT
    f.*,
    p.gender,
    p.anchor_year,
    p.anchor_age,
    EXTRACT(YEAR FROM f.intime) AS admission_year,
    p.anchor_age + (EXTRACT(YEAR FROM f.intime) - p.anchor_year) AS age_at_admission
  FROM first_icu f
  JOIN `physionet-data.mimiciv_3_1_hosp.patients` p
    ON f.subject_id = p.subject_id
  WHERE f.rn = 1
    AND (p.anchor_age + (EXTRACT(YEAR FROM f.intime) - p.anchor_year)) >= 18
)
SELECT * FROM adult_first;



<img width="1619" height="756" alt="image" src="https://github.com/user-attachments/assets/4fba5fd8-e10d-4042-aef2-9c46a6032f39" />


Gemini:
The fact that the clusters are split by the year 2190 is not a coincidence; it is a direct consequence of how the MIMIC-IV database handles dates to protect patient privacy.

The years you are seeing (< 2190 and > 2190) are not real calendar years. They are shifted dates that have been a part of the MIMIC data for de-identification purposes. All dates for a given patient are shifted by a random number of days, but by the same amount, to preserve the time difference between events while obscuring the true date.

Understanding the Two Clusters
The two distinct clusters in your chart likely represent two separate batches of data collection or processing. It's highly probable that the MIMIC-IV database was populated with data from two different periods, with each period's dates anchored to a different year range.

The upper cluster with years < 2190 corresponds to the first set of data.

The lower cluster with years > 2190 corresponds to the second, more recent set of data.

This means that while your query is correct and the data is valid, the visualization is showing the monthly trends for two distinct, non-consecutive periods of time. The difference in the counts between the two clusters could be due to changes in hospital size, patient demographics, or data collection methods that occurred between these two periods.
