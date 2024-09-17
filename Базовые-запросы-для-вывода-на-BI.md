
![изображение](https://github.com/user-attachments/assets/9b4b19c7-f0f4-4f79-ad02-e641a19cd24e)


```

SELECT toStartOfHour(toDateTime(`d`)) AS `d_8277e0`,
       max(`uniqExact(UserID)`) AS `количество уникальных посетителей по часам_5e2b43`
FROM
  (select date_trunc('hour', EventTime) d,
          uniqExact(UserID)
   from datasets.hits_v1
   group by d) AS `virtual_table`
GROUP BY toStartOfHour(toDateTime(`d`))
ORDER BY `количество уникальных посетителей по часам_5e2b43` DESC
LIMIT 1000;
```
![изображение](https://github.com/user-attachments/assets/85604074-95b9-4f1d-a9a8-f83356183f6a)

```
SELECT `RegionID` AS `RegionID_83767e`,
       AVG(`u`) AS `AVG(u)_67794d`
FROM
  (select uniqExact(UserID) u,
          RegionID
   from datasets.hits_v1
   group by RegionID
   order by u DESC
   limit 10) AS `virtual_table`
GROUP BY `RegionID`
ORDER BY `AVG(u)_67794d` DESC
LIMIT 100;
![изображение](https://github.com/user-attachments/assets/ebd9470a-1e68-49c4-b8e0-bb12fbce08b9)
```
```
SELECT max(`r`) AS `MAX(r)_fa92ca`
FROM
  (select uniqExact(Referer) r
   from datasets.hits_v1) AS `virtual_table`
LIMIT 50000;
```
![изображение](https://github.com/user-attachments/assets/3ed47b7f-a59d-4487-869e-a266c5901321)

```
SELECT sum(`count()`) AS `SUM(count())_a36792`
FROM
  (select count(*)
   from datasets.hits_v1 ht) AS `virtual_table`
LIMIT 50000;
```
![изображение](https://github.com/user-attachments/assets/d5b29ea2-1c02-4d02-889c-f6f43998174d)
```
SELECT AVG(`uniqExact(Title)`) AS `AVG(uniqExact(Title))_be902d`
FROM
  (select uniqExact(Title)
   from datasets.hits_v1) AS `virtual_table`
LIMIT 50000;
```
![изображение](https://github.com/user-attachments/assets/c76ccd4a-af49-4ac4-a93c-890c42e1cd4d)
```
SELECT `CounterID` AS `CounterID_76360f`,
       `c` AS `c_4a8a08`
FROM
  (SELECT CounterID,
          count() AS c
   FROM datasets.hits_v1
   GROUP BY CounterID
   ORDER BY c DESC
   LIMIT 10) AS `virtual_table`
LIMIT 1000;
![изображение](https://github.com/user-attachments/assets/3bd73731-7f5b-46e3-923d-e983d9da454e)
```
```
SELECT `cnt` AS `cnt_2817f7`,
       `Referer` AS `Referer_6144bb`
FROM
  (select count(UserID) cnt,
          Referer
   from datasets.hits_t
   group by Referer
   order by cnt desc
   limit 10) AS `virtual_table`
LIMIT 1000;
```

