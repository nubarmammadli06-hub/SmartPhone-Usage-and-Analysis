-- 1. TB_Customers cədvəlinin yaradılması
CREATE TABLE TB_Customers (
    user_id VARCHAR2(50) PRIMARY KEY,
    name VARCHAR2(100),
    surname VARCHAR2(100),
    job VARCHAR2(100),
    marital VARCHAR2(50),
    education VARCHAR2(100),
    country VARCHAR2(100),
    gender VARCHAR2(50)
);

-- 2. TB_Smartphone_Usage cədvəlinin yaradılması
CREATE TABLE TB_Smartphone_Usage (
    transaction_id VARCHAR2(50) PRIMARY KEY,
    user_id VARCHAR2(50),
    age NUMBER,
    daily_screen_time_hours NUMBER(5,2),
    social_media_hours NUMBER(5,2),
    gaming_hours NUMBER(5,2),
    work_study_hours NUMBER(5,2),
    sleep_hours NUMBER(5,2),
    notifications_per_day NUMBER,
    app_opens_per_day NUMBER,
    weekend_screen_time NUMBER(5,2),
    stress_level VARCHAR2(50),
    academic_work_impact VARCHAR2(50),
    addiction_level VARCHAR2(50),
    addicted_label NUMBER CHECK (addicted_label IN (0, 1)),
    CONSTRAINT fk_customer_usage FOREIGN KEY (user_id) REFERENCES TB_Customers(user_id)
); 
SELECT * FROM TB_CUSTOMERS;
SELECT * FROM TB_SMARTPHONE_USAGE;

--1)Task 1
--Qoyuluş: Hər istifadəçinin ən yüksək ekran vaxtını (daily screen time) tapın.
--Sütunlar: user_id, daily_screen_time_hours
SELECT  
    user_id, 
    MAX(daily_screen_time_hours) AS daily_screen_time_hours 
FROM TB_Smartphone_Usage 
GROUP BY user_id;

--2)Task 2
--Qoyuluş: Ən çox ekran vaxtı olan istifadəçinin adını, soyadını, peşəsini və ekran vaxtını göstərin.
--Sütunlar: daily_screen_time_hours, name, surname, job
SELECT  
    s.daily_screen_time_hours,
    c.name, 
    c.surname, 
    c.job 
FROM TB_Customers c
JOIN TB_Smartphone_Usage s ON c.user_id = s.user_id
ORDER BY s.daily_screen_time_hours DESC
FETCH FIRST 1 ROWS ONLY;

--3)Task 3
--Qoyuluş: Asılı (addicted) istifadəçilərin ümumi sayını tapın.
--Sütunlar: addicted_label
SELECT 
    COUNT(*) AS addicted_label 
FROM TB_Smartphone_Usage 
WHERE addicted_label =1;

--4)Task 4
--Qoyuluş: Hər istifadəçi üzrə orta ekran vaxtını hesablayın. Nəticəni yuvarlaqlaşdırın və istifadəçi adlarını böyük hərflə göstərin.
--Sütunlar: user_id, daily_screen_time_hours, name
SELECT 
    c.user_id,
    ROUND(AVG(s.daily_screen_time_hours),2) AS daily_screen_time_hours,
    UPPER(c.name) AS name
FROM TB_Customers c
JOIN TB_Smartphone_Usage s ON c.user_id = s.user_id
GROUP BY c.user_id, c.name;

--5)Task 5
--Qoyuluş: Ən yüksək ekran vaxtına malik ilk 10 istifadə rekordunu çıxarın.
--Sütunlar: daily_screen_time_hours
SELECT 
    daily_screen_time_hours 
FROM TB_Smartphone_Usage 
ORDER BY daily_screen_time_hours DESC 
FETCH FIRST 10 ROWS ONLY;

--6)Task 6
--Qoyuluş: Hər stress səviyyəsi üzrə istifadəçi sayını və orta ekran vaxtını tapın.
--Sütunlar: stress_level, user_count, daily_screen_time_hours
SELECT 
    s.stress_level,
    COUNT(*) AS user_count,
    ROUND(AVG(s.daily_screen_time_hours),2) AS daily_screen_time_hours
FROM TB_Smartphone_Usage s
GROUP BY s.stress_level;

--7)Task 7
--Qoyuluş: İstifadəçiləri yaş qruplarına bölün (<25, 25–40, 40+) və hər qrup üzrə orta ekran vaxtı və asılı istifadəçi sayını göstərin.
--Sütunlar: age, daily_screen_time_hours, addicted_label
SELECT 
    CASE 
        WHEN age < 25 THEN '<25'
        WHEN age BETWEEN 25 AND 40 THEN '25-40'
        ELSE '40+'
    END AS age,
    ROUND(AVG(daily_screen_time_hours), 2) AS daily_screen_time_hours,
    COUNT(CASE WHEN addicted_label = 1 THEN 1 END) AS addicted_label
FROM TB_Smartphone_Usage
GROUP BY 
    CASE 
        WHEN age < 25 THEN '<25'
        WHEN age BETWEEN 25 AND 40 THEN '25-40'
        ELSE '40+'
    END;
    
--8)Task 8
--Qoyuluş: Gender-ə görə orta sosial media istifadəsini və orta oyun vaxtını hesablayın.
--Sütunlar: gender, social_media_hours, gaming_hours
SELECT 
    c.gender,
    ROUND(AVG(s.social_media_hours), 2) AS social_media_hours,
    ROUND(AVG(s.gaming_hours), 2) AS gaming_hours
FROM TB_Customers c
JOIN TB_Smartphone_Usage s ON c.user_id = s.user_id
GROUP BY c.gender;

--9)Task 9
--Qoyuluş: Gün ərzində ən çox tətbiq açan (app opens) ilk 5 istifadəçini göstərin.
--Sütunlar: app_opens_per_day, name, surname
SELECT 
    s.app_opens_per_day,
    c.name,
    c.surname
FROM TB_Customers c
JOIN TB_Smartphone_Usage s ON c.user_id = s.user_id
ORDER BY s.app_opens_per_day DESC
FETCH FIRST 5 ROWS ONLY;

--10)Task 10
--Qoyuluş: Hər təhsil səviyyəsi üzrə orta ekran vaxtını və asılı istifadəçi sayını tapın.
--Sütunlar: education, daily_screen_time_hours, addicted_label
SELECT 
    c.education,
    ROUND(AVG(s.daily_screen_time_hours),2) AS daily_screen_time_hours,
    COUNT(NULLIF(s.addicted_label,0)) AS addicted_label
FROM TB_Customers c
JOIN TB_Smartphone_Usage s ON c.user_id = s.user_id
GROUP BY c.education;

--11)Task 11
--Qoyuluş: Eyni ada malik (duplicate) istifadəçiləri müəyyən edin və onların məlumatlarını göstərin.
--Sütunlar: name
SELECT * 
FROM TB_Customers 
WHERE name IN (
    SELECT name 
    FROM TB_Customers 
    GROUP BY name 
    HAVING COUNT(*) > 1
);

--12)Task 12
--Qoyuluş: Hər istifadəçi üçün həftəsonu və gündəlik ekran vaxtı fərqini tapın və ən böyük fərqə malik ilk 10 istifadəçini göstərin.
--Sütunlar: weekend_screen_time, daily_screen_time_hours, user_id
SELECT 
    s.weekend_screen_time,
    s.daily_screen_time_hours,
    s.user_id
FROM TB_Smartphone_Usage s
ORDER BY ABS(s.weekend_screen_time - s.daily_screen_time_hours) DESC
FETCH FIRST 10 ROWS ONLY;

--13)Task 13
--Qoyuluş: Gender-ə görə asılı və asılı olmayan istifadəçilərin sayını çıxarın.
--Sütunlar: gender, addicted_label, user_count
SELECT 
    c.gender,
    s.addicted_label,
    COUNT(*) AS user_count
FROM TB_Customers c
JOIN TB_Smartphone_Usage s ON c.user_id = s.user_id
GROUP BY c.gender, s.addicted_label
ORDER BY c.gender, s.addicted_label;

--14)Task 14
--Qoyuluş: Həftəlik ekran vaxtını hesablayın (daily_screen_time_hours * 7) və ümumi orta həftəlik istifadəni tapın.
--Sütunlar: daily_screen_time_hours
SELECT 
    ROUND(AVG(s.daily_screen_time_hours * 7),2) AS daily_screen_time_hours
FROM TB_Smartphone_Usage s;

--15)Task 15
--Qoyuluş: Hər istifadəçi üçün ən yüksək və ikinci ən yüksək ekran vaxtı arasındakı fərqi hesablayın (yalnız 2 və daha çox qeydi olan istifadəçilər üçün).
--Sütunlar: user_id, daily_screen_time_hours
WITH RankedScreenTime AS ( 
    SELECT  
        s.user_id, 
        s.daily_screen_time_hours, 
        DENSE_RANK() OVER ( 
            PARTITION BY s.user_id  
            ORDER BY s.daily_screen_time_hours DESC 
        ) AS rank_num, 
        COUNT(*) OVER (PARTITION BY s.user_id) AS total_records 
    FROM TB_Smartphone_Usage s 
) 
SELECT  
    user_id, 
    (MAX(CASE WHEN rank_num = 1 THEN daily_screen_time_hours END) -  
     MAX(CASE WHEN rank_num = 2 THEN daily_screen_time_hours END)) AS daily_screen_time_hours 
FROM RankedScreenTime 
WHERE total_records >= 2 AND rank_num IN (1, 2) 
GROUP BY user_id;
--QEYD: Hazırkı cədvəldə hər istifadəçinin total_records sayı 1 olduğu üçün 
-- yuxarıdakı sorğu boş nəticə qaytarır (total_records >= 2 şərtinə görə).
SELECT user_id, COUNT(*) AS qeyd_sayi 
FROM TB_Smartphone_Usage 
GROUP BY user_id;

--16)Task 16
--Qoyuluş: TB_Customers və TB_Customer_updated -dəki dataya baxmaq. 
--TB_Customers bu tabledəki bütün məlumatları yeniləmək lazımdır. 
--TB_Customer_updated- tablesində yeni məlumatlar var. 
--Elə etmək lazımdır ki, TB_Customers tabledə də məlumatlar müvafiq table ilə müqayisə olunaraq yenilənsin. 
--Eyni datalar varsa update olunsun. Yeni məlumatlar varsa, əlavə olunsun. 
--Yenilənmə TB_Customers bu table-da olmalıdır.
SELECT * FROM TB_Customers;

CREATE TABLE TB_Customer_updated (
    user_id VARCHAR2(20),
    NAME VARCHAR2(50),
    SURNAME VARCHAR2(50),
    job VARCHAR2(50),
    marital VARCHAR2(20),
    education VARCHAR2(50),
    country VARCHAR2(50),
    gender VARCHAR2(10)
);

SELECT * FROM TB_Customer_updated;

SELECT COUNT(*) FROM TB_Customers;

MERGE INTO TB_Customers c
USING TB_Customer_updated u
ON (c.user_id = u.user_id)
WHEN MATCHED THEN
    UPDATE SET  
        c.NAME      = u.NAME, 
        c.SURNAME   = u.SURNAME, 
        c.job       = u.job, 
        c.marital   = u.marital, 
        c.education = u.education, 
        c.country   = u.country,
        c.gender    = u.gender
WHEN NOT MATCHED THEN
    INSERT (user_id, NAME, SURNAME, job, marital, education, country, gender) 
    VALUES (u.user_id, u.NAME, u.SURNAME, u.job, u.marital, u.education, u.country, u.gender);

COMMIT;











