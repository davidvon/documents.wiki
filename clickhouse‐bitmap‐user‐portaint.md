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


# 性别标签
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

产品功能-指标创建时至少2个以上标签因子的组合，严格避免单指标类标签，原因：单指标标签存储成本很高，因子少就存储bit量相对偏大。
![image](https://github.com/davidvon/documents/assets/3729111/9bd7ccf9-1922-4bb4-91e3-9fa5d398f59f)


https://maimai.cn/article/detail?fid=1666603389&efid=FJ9ko6oJOUycWo_q5WdZDg

