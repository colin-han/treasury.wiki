# 主要概念

## 模型
[[model.png]]
Treasury围绕一个面向备份还原的数据模型定义运行，模型主要由`Model`、`Schema`、`Library`和`SubLibrary`组成。`Library`和`SubLibrary`之间由`Relation`连接。另外还有`Entity`和`SubEntity`分别代表了`Library`和`SubLibrary`中存在的单个实体。而`EntityData`接口是操作实体内部数据的入口。

下面详细介绍这个几个核心模型。

* `Model`：一个模型既是一次备份还原需要关心的所有实体的总集，运行时所有的行为都在这套模型的描述指导下完成。
* `Schema`: 类似数据库的概念（名字也使用了Postgres中的概念），它可以是一个逻辑概念，用来分组数据源，实现曾铭，一个`Schema`在运行时往往对应一个到数据源的连接，事务等功能是由Schema管理的。
* `Library`: 一个数据集，对应关系数据库中的表，一个Library中包含多个实体。而实体是数据备份还原的最小单元。对于文档型数据库，一个Library可能会包含多个SubLibrary。
* `SubLibrary`: 目前仅限于文档型数据库支持，实现对文档型数据库内部数据更细粒度的维护。SubLibrary中包含多个SubEntity，SubEntity不能作为备份恢复的单元，但是可以被Relation引用。
* `Relation`: Library以及SubLibrary之间的关系，用来描述如何查找实体，以及在实体主键发生变化的时候，更新引用方的外键属性。
* `Entity`: 用来描述一个Library中的实体。为性能考虑，Entity对象仅仅管理实体的主外键信息，并不包含实体的全部信息。因此，关系在被`attach`时，需要向Library声明自己要使用的外键，以便后续能够从Entity上获得必要的引用信息。
* `SubEntity`: 用来描述一个SubLibrary中的实体。实现类似于Entity，有自己的主键。但是不能脱离Entity独立备份和恢复。

模型的整体设计面相与运行时，`Model`、`Schema`、`Library`、`SubLibrary`、`Relation`之间皆是双向引用，方便运行时使用和查找。

## DSL
DSL用来定义一套模型，DSL被设计来帮助业务开发人员更方便直观的定义模型，并且能够为运行时提供组装良好的Model。同时，DSL层希望能够充分利用开发人员最熟悉的方式用最精炼的语法格式良好的定义Model。因此，DSL没有使用自定义语言实现，而是在Java语言基本语法的基础上，充分利用链式语法、Builder范式以及Lambda表达式实现。

DSL层主要包含如下的类型：
* `ModelBuilder`: 用来生成一个模型。
* `SchemaBuilder`: 用来生成一个Schema。
* `LibraryBuilder`: 用来生成一个Library。
* `SubLibraryBuilder`: 用来生成一个SubLibrary。

在Library和SubLibrary上，定义了`hasMany`、`dependsOn`、`referenceTo`等链式方法，用来描述Library、SubLibrary之间的关系。

## 运行时
运行时即驱动整个过程运行的主要部件，运行时的概念相对比较多，下面一一列举：
* `Treasury`: 接口层，对外提供`backup`、`restore`、`clear`等接口，是业务的主入口
* `Context`: 运行上下文，其中包含了此次运行所需要的大多数设置、数据、事务、缓存等，context对象被确保能够被运行时的所有对象访问到。系统中分别有`BackupContext`、`RestoreContext`、`ClearContext`等具体类，分别对应各自业务需求。
* `Option`: 运行设置，对应具体业务，分别有`BackupOption`、`RestoreOption`、`ClearOption`等具体类。
* `Result`: 运行结果，其中包含日志，id映射等信息。对应具体业务，分别有`BackupResult`、`RestoreResult`、`ClearResult`等
* `Engine`: 业务的具体实现类，封装了这个业务的主要执行流程。包含：`BackupEngine`、`RestoreEngine`、`ClearEngine`等
* `Transaction`: 事务管理对象，封装了事务管理相关逻辑，并提供`registerRollbackAction`和`registerSuccessAction`实现对没有事务支持的数据源的事务管理。
* `Provider`: 提供者，提供系统运行所必须的功能组件。例如：
  * `StorageProvider`: 用来存储备份结果或还原源
  * `TransactionProvider`: 用来为特定的数据源提供事务支持 // TO BE RESEARCH
* `Hook`: 钩子，用来对具体执行细节进行定制的接口。针对不同的业务，系统分别定义了`BackupHook`、`RestoreHook`、`ClearHook`。
* `Logger`: 日志组件，记录运行日志
* `Monitor`: 监控组件，记录运行状态

