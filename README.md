# Final Project RDB

## Task 1

```sql
CREATE SCHEMA pandemic;

USE pandemic;

SELECT COUNT(*)
FROM infectious_cases ic;
```

![Query 1.1 Result](./p1.1.png)

## Task 2
```sql
USE pandemic;

CREATE TABLE IF NOT EXISTS countries (
    id INT AUTO_INCREMENT PRIMARY KEY,
    entity VARCHAR(255),
    code VARCHAR(10)
);

INSERT INTO countries (entity, code)
SELECT DISTINCT Entity, Code FROM infectious_cases;

ALTER TABLE infectious_cases ADD COLUMN country_id INT;

UPDATE infectious_cases ic
JOIN countries c ON ic.Entity = c.entity AND (ic.Code = c.code OR (ic.Code IS NULL AND c.code IS NULL))
SET ic.country_id = c.id;

ALTER TABLE infectious_cases DROP COLUMN Entity, DROP COLUMN Code;

SELECT COUNT(*) FROM infectious_cases;
```

![Query 1.1 Result](./p2.1.png)

## Task 3
```sql
USE pandemic

SELECT 
    c.entity, 
    c.code, 
    AVG(ic.Number_rabies) AS avg_rabies, 
    MIN(ic.Number_rabies) AS min_rabies, 
    MAX(ic.Number_rabies) AS max_rabies, 
    SUM(ic.Number_rabies) AS sum_rabies
FROM infectious_cases ic
JOIN countries c ON ic.country_id = c.id
WHERE ic.Number_rabies IS NOT NULL AND ic.Number_rabies != ''
GROUP BY c.id
ORDER BY avg_rabies DESC
LIMIT 10;
```

![Query 1.1 Result](./p3.1.png)

## Task 4
```sql
USE pandemic;

SELECT 
    Year,
    STR_TO_DATE(CONCAT(Year, '-01-01'), '%Y-%m-%d') AS jan_1st_date,
    CURDATE() AS today_date,
    TIMESTAMPDIFF(YEAR, STR_TO_DATE(CONCAT(Year, '-01-01'), '%Y-%m-%d'), CURDATE()) AS diff_years
FROM infectious_cases;
```

![Query 1.1 Result](./p4.1.png)

## Task 5
```sql
USE pandemic;

DROP FUNCTION IF EXISTS calculate_year_diff;

DELIMITER //

CREATE FUNCTION calculate_year_diff(year_val INT) 
RETURNS INT
DETERMINISTIC
BEGIN
    DECLARE diff INT;
    SET diff = TIMESTAMPDIFF(YEAR, STR_TO_DATE(CONCAT(year_val, '-01-01'), '%Y-%m-%d'), CURDATE());
    RETURN diff;
END //

DELIMITER ;

SELECT Year, calculate_year_diff(Year) AS years_passed
FROM infectious_cases;
```

![Query 1.1 Result](./p5.1.png)