# 背景
大多数软件产品都有数据备份和恢复的需求，对于复杂软件，往往其中会有类似项目的概念，而备份恢复功能往往需要基于项目进行。在很多软件产品中，还会有项目模板的概念，能够将一个项目复制为多个项目。这时，往往需要在产品设计时期，对数据结构进行良好的规划，通过多主键或GUID主键的方式规划数据存储。

如果项目前期没有类似的规划，面临这样的需求时，往往需要对数据库进行较大的改造。这个库就是想解决这个问题：**在不修改已有数据存储结构的情况下，基于一套数据结构描述语言，实现数据备份、恢复以及clone的能力**

# 数据结构描述语言
```java
public class TestModel extends BaseModelBuilder {
    @Override
    protected List<SchemaBuilder> getSchemas() {
        return Arrays.asList(
                new PGSchema("main-database", Arrays.asList(
                        new PGTable("article")
                                .hasMany("reference").through("article_id")
                        ,
                        new PGTable("reference")
                                .dependsOn("main-documents", "article-catalog", "section").through("section_id")
                )),
                new MGSchema("main-documents", Arrays.asList(
                        new MGCollection("article-catalog", Arrays.asList(
                                new MGSubCollection("section", "$..section")
                        ))
                ))
        );
    }
}
```
数据库模型描述，使用Java语言实现。通过描述数据库实体以及实体之间的关系。从而被TreasureEngine使用了解数据的组织结构，实现数据提取、备份以及数据引用关系的维护。简单解释一下上面的例子：
* 我们定义了一个Postgres数据库，一个MongoDB数据库
* Postgres数据库包含两个表`article`和`reference`。
* MongoDB数据库中包含一个集合`article-catalog`，其中包含一个`section`的子集，这个子集可以从文档中通过[JSONPath](https://support.smartbear.com/alertsite/docs/monitors/api/endpoint/jsonpath.html) `$..section`获得。
* `article`对`reference`有一个一对多的关系，外键字段为`article_id`。
* `reference`对`article-catalog`中的子集`section`有一个依赖，外键字段为`section_id`.

