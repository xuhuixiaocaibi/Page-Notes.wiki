（1）数据库的创建： CREATE  DATABASE  数据库名
  （2）数据库表的创建：CREATE TABLE  基本表名字
                                              （  列名，类型
                                                    .....
                                                    完整性约束，
                                                    .....
                                                         ）
  基本表结构的修改
（1）增加新的属性
ALTER  TABLE    表名    ADD    新增属性   新属性类型
（2）删掉新的属性
ALTER  TABLE    表明     DROP  属性名  [CASCADE |  RESTRICT ]  //此处 CASCADE方式表示：在基本表中删除某个属性时候，所有引用到该属性的视图和约束也要一起被删除。 而 RESTRICT方式表示在没有视图或约束引用该属性时，才能在基本表中删除该属性，否则拒绝删除操作 
（3）撤销基本表
DROP   TABLE   基本表名 [CASCADE |  RESTRICT ]    
//这里的[CASCADE |  RESTRICT ] 与上面语义一样。
