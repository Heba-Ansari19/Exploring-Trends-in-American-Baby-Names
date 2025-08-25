# Exploring-Trends-in-American-Baby-Names
This project explores trends in American baby names from 1920 to 2020 using SQL. We identify "Classic" vs "Trendy" names, analyze the most popular male names, track female names that persisted across generations, and uncover how naming preferences evolved over a century.
<br>
<br>

## Project Overview
This project looks at how American baby name preferences have changed from 1920 to 2020. Using data from the U.S. Social Security Administration, it highlights which names stayed popular for many years and which were short-lived. It also compares long-running favorites with more recent choices. A working assumption is that a name is “Classic” if it appears in 50 or more years, and “Trendy” otherwise. 

The analysis shows how certain names persist across generations while others reflect short-term fashion, giving a clear picture of long-term patterns and recent shifts.
<br>
<br>

## Objective / Key Questions
* List the first five names in alphabetical order and determine whether each is **“Classic” or “Trendy.”**
* Identify the top 20 male names overall and assess how the name **Paul** ranks among them.
* Find female names that appear in both **1920 and 2020.**
<br>

## Dataset
* **Source:** U.S. Social Security Administration (SSA), aggregated for analysis.
* **Table:** `baby_names`
* **Structure:**

| Column      | Type    | Description                      |
| ----------- | ------- | -------------------------------- |
| year        | int     | Year of record                   |
| first_name  | varchar | First name of baby               |
| sex         | varchar | Gender (M/F)                     |
| num         | int     | Number of babies given this name |
  
* **Sample preview:**
  ```
  sql
  
  SELECT *
  FROM baby_names
  LIMIT 10;
  ```
A quick slice to sanity-check the feed: verify years span, gender codes, magnitude of num, and that values look consistent before concluding. It prevents misinterpretation later (e.g., if the data were truncated or mislabeled).
<br>
<br>

## Tools & Skills Used

* **SQL (PostgreSQL) concepts**: `SELECT, GROUP BY, SUM, COUNT, CASE, ORDER BY, LIMIT, RANK() window function, DISTINCT, INNER JOIN`
* **Techniques used**: data exploration, aggregation across years, popularity classification, ranking, cross-year matching, result slicing for quick viewing.
<br>

## Analysis & Approach

### 1. Exploring the dataset

```
sql

SELECT *
FROM baby_names;
```
A complete view of all records across the century. It confirms names span many decades, shows how counts vary by year, and makes it clear that some names appear repeatedly while others show up in specific periods. Seeing everything together highlights the breadth of the dataset before focusing on specific questions.

<img width="1170" height="624" alt="image" src="https://github.com/user-attachments/assets/0c25f0f3-733c-4df8-a873-849d6fa481a9" />



### 2. Understanding the table metadata

```
sql

SELECT column_name, data_type
FROM information_schema.columns
WHERE table_name = 'baby_names';
```
A clear list of all columns and their types. It confirms the table holds the year, name, sex, and counts as expected, which supports meaningful summaries such as total babies per name, gender-specific lists, and comparisons across years.

<img width="1164" height="220" alt="image" src="https://github.com/user-attachments/assets/4cb42319-c2a5-4708-aa36-68912663e030" />



### 3. Classic vs. Trendy

```
sql

SELECT
  first_name,
  SUM(num),
  CASE WHEN COUNT(*) > 10 THEN 'Over Ten'
       ELSE 'Not Over Ten' END AS popularity_type
FROM baby_names
GROUP BY first_name
ORDER BY first_name
LIMIT 5;
```
An alphabetical snapshot of the very first five names, each paired with its total number of babies across all years and a longevity label. This gives an immediate sense of which names show up across many different years (signs of lasting appeal) and which don’t (signs of shorter presence). It’s a quick way to see how longevity differs even among the first few names alphabetically, setting the stage for deeper comparisons.

<img width="1174" height="254" alt="image" src="https://github.com/user-attachments/assets/dffb9362-e202-457c-a623-d260bd7355a2" />



### 4. Top 20 male names overall + benchmarking Paul

```
sel

SELECT
  RANK() OVER(ORDER BY first_name DESC) AS name_rank,
  first_name,
  SUM(num)
FROM baby_names
WHERE sex = 'M' -- filter for male name
GROUP BY first_name
ORDER BY name_rank
LIMIT 20;
```
A ranked list of male names paired with their total number of babies, allowing you to quickly see a focused set of prominent male names and where Paul appears within that displayed set. It makes Paul’s position easy to point out relative to other common male names, showing whether it clusters near widely used names or sits lower compared with other visible entries.
image

<img width="1166" height="626" alt="image" src="https://github.com/user-attachments/assets/aec43487-14ca-4dc6-a9d8-4436089e95fb" />



### 5. Female names persist across 1920 and 2020

```
sql

SELECT DISTINCT
    b1.first_name AS first_name,
    (b1.count + b2.count) AS total_occurrences
FROM baby_names AS b1
INNER JOIN baby_names AS b2
    ON b1.first_name = b2.first_name  -- Match names, not years
WHERE 
    b1.sex = 'F'  -- Filter for female names
    AND b2.sex = 'F'  -- Filter for female names
    AND b1.year = 1920  -- Names from 1920
    AND b2.year = 2020  -- Names from 2020
GROUP BY b1.first_name;
```
A clean list of female names that truly bridge a century by appearing in both the earliest and latest years of the dataset. This set highlights names with long-term staying power. The combined total column provides an at-a-glance sense of how visible each of these enduring names was across those two anchor years.

<img width="1168" height="287" alt="image" src="https://github.com/user-attachments/assets/cbf9f7b5-e3d4-4e12-b90c-b552fa5d21f3" />
<br>
<br>

## Insights & Findings

* **Long-lasting vs. short-lived**: Even among the very first few names alphabetically, you can already see differences in longevity—some names keep showing up over many years while others are tied to narrower periods.
* **Male name landscape**: Viewing the focused set of male names with totals makes it easy to position **Paul among other familiar names**. You can immediately tell whether it sits alongside highly common choices or appears further down compared with others shown.
* **Century-spanning female names**: The list of names present in both 1920 and 2020 highlights a **small group that persisted across generations**, signaling steady cultural appeal that outlasts short-term naming waves.
* **Overall pattern**: Across the century, a mix emerges—timeless names that remain recognizable and waves of names that rise and fade, reflecting shifting tastes and moments in culture.
<br>

## Final Notes

This project turns a century of naming data into clear takeaways: a quick view of how often names appear across many years, an easy way to position a specific male name (like Paul) among widely used options, and a shortlist of female names that truly link 1920 to 2020. Together, these views show how some names stay familiar over generations while others capture a moment in time, offering a simple, comprehensive picture of changing preferences and lasting favorites.
<br>
