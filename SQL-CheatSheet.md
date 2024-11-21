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

## 4. 윈도우 함수
- 행 집합 (= 윈도우) 에 대해 계산을 수행하고, 각 행에 대한 결과 반환
- `over()` 와 같이 사용

### 윈도우 함수 예시
- row_number(), rank(), dense_rank(), lead(), lag(), sum(), avg(), min(), max()

### 사용 예시
```sql
SELECT
   *,
   ROW_NUMBER() OVER (PARTITION BY EMP_NO ORDER BY SCORE DESC) as rn
FROM EMPLOYEE
```

`EMP_NO` 별로 partition 을 나눠서 행에 번호(row_number) 를 매기는데, 이 때 score 가 큰 값부터 1번

### cf. over 와 group by 
- group by
  - 데이터를 특정 기준에 따라 그룹화
  - 각 그룹별로 집계 함수(예: SUM(), AVG(), MAX(), MIN(), 등)를 적용하여 그 결과를 요약해서 반환
- over
  - 데이터를 그룹화하지만 각 그룹의 개별 행을 유지하면서 각 행에 대해 계산을 수행
  - ex. `SUM() OVER(...)`는 주어진 파티션(그룹) 내 모든 행에 대해 합계를 계산하지만, **각 행의 원래 데이터를 보존하면서 해당 합계를 각 행에 계속 표시**

```sql
# GROUP BY
select book_id, sum(sales)
from book_sales
where year(sales_date) = 2022 and month(sales_date) = 1
group by book_id
order by book_id
```

book_id | sum(sales)
-- | --
1 | 35
2 | 66
3 | 51
4 | 60
5 | 105
6 | 46
7 | 86



```sql
# PARTITION BY
select *, sum(sales) over(partition by book_id) as 'total'
from BOOK_SALES
order by book_id, sales desc
```


book_id | sales_date | sales | total
-- | -- | -- | --
1 | 2022-01-21 00:00:00 | 8 | 35
1 | 2022-01-06 00:00:00 | 6 | 35
1 | 2022-01-05 00:00:00 | 6 | 35
1 | 2022-01-10 00:00:00 | 3 | 35
1 | 2022-01-02 00:00:00 | 3 | 35
1 | 2022-01-18 00:00:00 | 3 | 35
1 | 2022-01-04 00:00:00 | 2 | 35
1 | 2022-01-24 00:00:00 | 1 | 35
1 | 2022-01-31 00:00:00 | 1 | 35
1 | 2022-01-14 00:00:00 | 1 | 35
1 | 2022-01-27 00:00:00 | 1 | 35
2 | 2022-01-07 00:00:00 | 10 | 66
2 | 2022-01-29 00:00:00 | 10 | 66
2 | 2022-01-04 00:00:00 | 9 | 66
2 | 2022-01-16 00:00:00 | 8 | 66
2 | 2022-01-26 00:00:00 | 8 | 66
2 | 2022-01-31 00:00:00 | 6 | 66
2 | 2022-01-01 00:00:00 | 5 | 66
2 | 2022-01-24 00:00:00 | 3 | 66
2 | 2022-01-14 00:00:00 | 3 | 66
2 | 2022-01-20 00:00:00 | 2 | 66
2 | 2022-01-11 00:00:00 | 2 | 66
3 | 2022-01-15 00:00:00 | 9 | 51
3 | 2022-01-09 00:00:00 | 7 | 51
3 | 2022-01-20 00:00:00 | 7 | 51
3 | 2022-01-06 00:00:00 | 6 | 51
3 | 2022-01-17 00:00:00 | 5 | 51
3 | 2022-01-11 00:00:00 | 5 | 51
3 | 2022-01-04 00:00:00 | 4 | 51
3 | 2022-01-22 00:00:00 | 4 | 51
3 | 2022-01-25 00:00:00 | 3 | 51
3 | 2022-01-28 00:00:00 | 1 | 51

## 5. 날짜 비교 (Date)
```sql
# SQL
SELECT *
FROM your_table
WHERE your_date_column = '2024-10-01';
```

## 6. 임시 테이블
```sql
WITH 
  T1 AS ( ... ),
  T2 AS ( ... ),
  T3 AS ( ...)

SELECT *
FROM T1, T2, T3
```

`WITH AS` 구문으로 만들고, 각 임시 테이블 간에는 `,` 로 구분함
그리고 마지막 임시 테이블 시에는 `,` 붙이지 않음 

## 7. Datetime 에서 yyyy-MM-dd 만 출력하기
### MySQL
```sql
SELECT DATE('2022-04-11 00:00:00') AS date_only;
```

### Trino
```sql
SELECT CAST(TIMESTAMP '2022-04-11 00:00:00' AS DATE) AS date_only;
```

## 8. Date 에서 yyyy-MM-dd 만 출력하기
### MySQL
```sql
SELECT DATE_FORMAT(REVIEW_DATE, '%Y-%m-%d') AS date_only
```

### Trino
```sql
SELECT date_format(REVIEW_DATE, '%Y-%m-%d') AS date_only
```

## 9. yyyyMMdd (20241101) 형식의 날짜 조정
```sql
-- trino
SELECT *, date_format(CAST(CONCAT(SUBSTR(dt, 1, 4), '-', SUBSTR(dt, 5, 2), '-', SUBSTR(dt, 7, 2)) AS DATE) - INTERVAL '1' DAY, 'yyyyMMdd') AS PreviousDay
FROM T1
```
