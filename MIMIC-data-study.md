Welcome to the MIMIC-Study wiki!

SELECT
subject_id, hadm_id,
MIN(charttime) AS first_culture_time
FROM `learnclinicaldatascience.mimic3_demo.MICROBIOLOGYEVENTS`
GROUP BY subject_id, hadm_id
order by subject_id, hadm_id,first_culture_time
LIMIT 5;

<img width="425" height="162" alt="image" src="https://github.com/user-attachments/assets/8ca99fab-b1c5-48e3-b9ed-b6879ba17c19" />


with mycte as (
SELECT
subject_id, hadm_id,
charttime first_culture_time,
ROW_NUMBER() OVER (PARTITION BY SUBJECT_ID, HADM_ID order by CHARTTIME) AS rn
FROM `learnclinicaldatascience.mimic3_demo.MICROBIOLOGYEVENTS`
)
select * from mycte 
where rn = 1
order by subject_id, hadm_id,first_culture_time
LIMIT 5;


<img width="574" height="158" alt="image" src="https://github.com/user-attachments/assets/23ce2522-b74a-47ac-9541-772706132aea" />


SELECT *
FROM `learnclinicaldatascience.mimic3_demo.MICROBIOLOGYEVENTS`
where subject_id = 10011 AND  hadm_id = 105331
ORDER BY charttime


<img width="1016" height="234" alt="image" src="https://github.com/user-attachments/assets/64dc98a7-5b14-4acc-af53-8c471ffa5be3" />

