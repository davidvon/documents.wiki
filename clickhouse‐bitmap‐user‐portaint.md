![image](https://github.com/davidvon/documents/assets/3729111/fc26d304-6530-4c8d-b2c7-d9e1cfbc77f5)
![image](https://github.com/davidvon/documents/assets/3729111/262b49ee-0f2e-4df2-af5d-122fc3d3b320)


`create table tag_users
 ( 
    tag_code String,
    tag_value String ,
    users AggregateFunction(groupBitmap,UInt32)
)engine=AggregatingMergeTree()
 partition by (tag_code) 
 order by (tag_value);


# 学历标签
INSERT INTO tag_users
SELECT
   'sex' AS tag_code,
   base_gendermerge AS tag_value,
   groupBitmapState(id) 
FROM
   user
WHERE
   base_gendermerge = 'F'
GROUP BY base_gendermerge
`