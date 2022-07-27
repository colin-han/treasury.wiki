# 背景
大多数软件产品都有数据备份和恢复的需求，对于复杂软件，往往其中会有类似项目的概念，而备份恢复功能往往需要基于项目进行。在很多软件产品中，还会有项目模板的概念，能够将一个项目复制为多个项目。这时，往往需要在产品设计时期，对数据结构进行良好的规划，通过多主键或GUID主键的方式规划数据存储。

如果项目前期没有类似的规划，面临这样的需求时，往往需要对数据库进行较大的改造。这个库就是想解决这个问题：**在不修改已有数据存储结构的情况下，基于一套数据结构描述语言，实现对多种存储方式的数据进行备份、恢复以及clone的能力**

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
* MongoDB数据库中包含一个集合`article-catalog`，其中包含一个`section`的子集，这个子集可以从文档中通过[[JSONPath|https://support.smartbear.com/alertsite/docs/monitors/api/endpoint/jsonpath.html]] `$..section`获得。
* `article`对`reference`有一个一对多的关系，外键字段为`article_id`。
* `reference`对`article-catalog`中的子集`section`有一个依赖，外键字段为`section_id`.

# 使用模型进行数据备份和恢复
## 备份
```java
void backup() {
    Treasury.backup(
            new TestModel(),
            Arrays.asList(new EntitiesRef("main-database", "article", Collections.singletonList("1"))),
            new LocalStorage(Paths.get("./backup/article-1.zip"))
    );
}
```
TreasuryEngine可以通过一个或一组根节点，基于模型中定义的引用关系，将所有相关的实体备份到zip文件中。在这个例子中，我们会将`id`为`1`的`article`、该文的所有`reference`、以及引用中提及的`section`和其所属`article-catalog`一起保存到`./backup/article-1.zip`文件中。

## 还原为一个新实体
```java
void restoreAsNewEntities() {
    Treasury.restore(
            new TestModel(),
            new LocalStorage(Paths.get("./backup/article-1.zip"))
    );
}
```
此例中会读取之前备份的`article-1.zip`文件，在当前数据库中新建一套备份的实体。新实体可能会有不同的id值，但各实体之间的引用关系维持不变。

## 还原并覆盖一个已有实体
```java
void restoreToOverwriteEntities() {
    Treasury.restore(
            new TestModel(),
            new LocalStorage(Paths.get("./backup/article-1.zip"))
            new EntityMap()
                    .add("main-database", "article", "1", "1001")
    );
}
```
此例会读取备份文件，并将备份文件中的`id`为`1`的`article`的内容还原到当前数据库中并覆盖`id`为`1001`的记录。`article 1001`原有的引用将会被清除。如果想覆盖原有记录，请参考 [[(SUID) Scoped Unique Identifier]]

# 数据源
Treasury的设计都是基于抽象的数据概念，并不和特定的数据库或数据存储格式相绑定。因此，从设计之初，就考虑了支持多种关系型数据库、非关系型数据库、文件存储、云存储等数据来源。目前实现并得到验证的有：
* [[Postgres|data-source_postgres]]
* [[Mongo DB|data-source_mongodb]]
* [[文件存储|data-source_file-storage]]

基于抽象的数据概念，你可以派生自己的`Model`和`ModelBuilder`实现对其它数据源的支持。参见：[[自定义数据源|data-source_custom]]

# 关系
目前的设计中包含了[[hasMany|relation_has-many]]、[[dependsOn|relation_depends-on]]和[[referencesTo|relation_references-to]]三种关系的定义，并且在已有数据源上实现了相应的功能。此三种关系都是基于字段值到主键的引用，可以覆盖大多数应用场景。有些时候，需要支持更复杂的引用关系，请参考：[[自定义关系|relation_custom]]

# 钩子
除了以上的数据源和关系的自定义能力，在Treasury引擎的执行各个阶段，还预留了对应的钩子函数，通过这些钩子函数，实现对过程更精确的控制。请参考[[主要概念|core_concept]]、[[执行过程|core_stages]]和[[hooks|core_hooks]].