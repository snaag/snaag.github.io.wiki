## 1. 기준일자 전후로 +, - 하기
### DATE_ADD(기준날짜, INTERVAL)
- `SELECT DATE_ADD(NOW(), INTERVAL 1 SECOND)`
- `SELECT DATE_ADD(NOW(), INTERVAL 1 MINUTE)`
- `SELECT DATE_ADD(NOW(), INTERVAL 1 HOUR)`
- `SELECT DATE_ADD(NOW(), INTERVAL 1 DAY)`
- `SELECT DATE_ADD(NOW(), INTERVAL 1 MONTH)`
- `SELECT DATE_ADD(NOW(), INTERVAL 1 YEAR)`
- `SELECT DATE_ADD(NOW(), INTERVAL -1 SECOND)`

### DATE_SUB(기준날짜, INTERVAL)
- `SELECT DATE_SUB(NOW(), INTERVAL 1 SECOND)`

## 2. 임시 테이블 만들기

std | grade | percent
-- | -- | --
96 | S | 0.2
90 | A | 0.15
80 | B | 0.1
0 | C | 0

### Trino
```sql
WITH GradeTable (std, grade, percent) AS (
    VALUES
    (96, 'S', 0.2),
    (90, 'A', 0.15),
    (80, 'B', 0.1),
    (0, 'C', 0.0)
)
SELECT * FROM GradeTable;
```

### MySQL
```sql
with 
    BONUS as (
        select * from (
            select 96 as std, 'S' as grade, 0.2 as percent
            UNION ALL
            select 90 as std, 'A' as grade, 0.15 as percent
            UNION ALL
            select 80 as std, 'B' as grade, 0.1 as percent
            UNION ALL
            select 0 as std, 'C' as grade, 0.0 as percent
        ) as temp
    )

select * from BONUS;
```

## 3. JOIN 시각화 사이트
https://sql-joins.leopard.in.ua/