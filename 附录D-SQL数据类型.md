## 数据类型应用如下目的：

# Contents  
- [D.1串数据类型](#D.1串数据类型)  
- [Preface](#preface)  
- [Design idea and innovation point](#design-idea-and-innovation-point)  
  - [Background](#background) 
  - [Design inspirations](#design-inspirations) 
  - [Innovation point](#innovation-point)  
  - [Developmental vision](#developmental-vision) 

1数据类型允许限制可存储在列中的数据

2数据类型允许在内部更有效的存储数据

3数据类型允许变换排序顺序

# D.1串数据类型

串数据类型最常用，存储串 比如：名字，地址，电话号码，邮政编码。 有两种基本串类型：定长串和变长串  **定长串**接受长度固定的字符串，在创建表时指定。**变长串**存储任意长度的文本。  但因为DBMS处理定长列比变长列快得多，所以一般用定长列，而且DBMS不允许对变长列进行索引。 

| 数据类型   |      说明      |  
|----------|------:|
| CHAR | 1~225个字符的定长串|
| NCHAR | CHAR的特殊形式，用来支持多字节或Unicode字符 |
| NVARCHAR |  TEXT的特殊形式，用来支持多字节或Unicode字符 |
| TEXT(也称为LONG，MEMO或VARCHAR)| 变长文本|

当数值不是数值时，也就是存储的时邮政编码等时，这要用串数据类型列<br> 
# D.2数值数据类型
 
| 数据类型   |      说明      |  
|----------|------:|
| CHAR | 1~225个字符的定长串|
| NCHAR | CHAR的特殊形式，用来支持多字节或Unicode字符 |
| NVARCHAR |  TEXT的特殊形式，用来支持多字节或Unicode字符 |
| TEXT(也称为LONG，MEMO或VARCHAR)| 变长文本|

😄 😢  
