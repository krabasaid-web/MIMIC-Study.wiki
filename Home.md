Welcome to the MIMIC-Study wiki!

SELECT
subject_id, hadm_id,
MIN(charttime) AS first_culture_time
FROM `learnclinicaldatascience.mimic3_demo.MICROBIOLOGYEVENTS`
GROUP BY subject_id, hadm_id
order by subject_id, hadm_id,first_culture_time
LIMIT 5;

<img width="425" height="162" alt="image" src="https://github.com/user-attachments/assets/8ca99fab-b1c5-48e3-b9ed-b6879ba17c19" />
