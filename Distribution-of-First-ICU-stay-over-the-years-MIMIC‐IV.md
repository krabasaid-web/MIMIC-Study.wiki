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
