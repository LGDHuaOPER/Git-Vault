---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247484155&idx=1&sn=edc315be1af5d5a29f00a54b3b9ead05&chksm=f39a7bacc4edf2ba547923ee245be49a5803ce69fcc6d91ae619b5d9efe7c1f18b214173eb55"
title: "第十七课：MyBatis-Plus面试题深度解析"
account: "从CRUD到架构师"
published_at: "2026-10-02 08:06:00"
saved_at: "2026-12-05 16:06:51"
sync_id: "art_2de38eb648be48a7b214c6db1e90de3b"
parse_status: "ok"
---

# 第十七课：MyBatis-Plus面试题深度解析

**面试宝典**

# 第十七课：MyBatis-Plus面试题深度解析

2026-10-02 · 约18分钟 · 系列第十七课

### 🎯 学习目标 1. 源码级理解BaseMapper通用CRUD的SQL注入器（SqlInjector）原理 2. 掌握Wrapper条件构造器体系与Lambda元字段名解析机制（SerializedLambda） 3. 深入自动填充MetaObjectHandler与逻辑删除@TableLogic的拦截原理 4. 彻底搞懂分页插件PaginationInnerInterceptor源码、乐观锁机制与TypeHandler扩展

## Q1 ★★★★★ BaseMapper通用CRUD是怎么实现的？（高频核心题）

这是MyBatis-Plus面试中**出现频率最高**的问题。面试官想考察你理解的到底是"MP帮你生成了代码"还是"MP在启动时往MyBatis容器里注入了SQL"。答案是后者——BaseMapper的通用CRUD完全依赖 `SqlInjector` 在启动时动态注入 `MappedStatement` 。

### 核心回答

MyBatis-Plus在MyBatis启动阶段，通过 `AbstractSqlInjector` 扫描所有继承 `BaseMapper` 的Mapper接口，为每个接口方法（如 `insert` 、 `deleteById` 、 `updateById` 、 `selectById` 等）动态生成 `MappedStatement` 并注册到 `Configuration` 中。这与手写XML的效果完全一样——只不过XML是人工编写的，而MP是用 `SqlMethod` 枚举模板自动生成的。

### 注入器体系与执行流程

┌────────────────────────────────────────────────────────────────┐

│                MyBatis-Plus 启动阶段 SQL 注入流程                │

├────────────────────────────────────────────────────────────────┤

│                                                                │

│  Spring Boot 启动                                              │

│       │                                                        │

│       ▼                                                        │

│  MybatisPlusAutoConfiguration                                  │

│       │                                                        │

│       ├─ 创建 GlobalConfig + SqlInjector (DefaultSqlInjector)  │

│       │                                                        │

│       ▼                                                        │

│  MybatisSqlSessionFactoryBean.getObject()                      │

│       │                                                        │

│       ├─ afterPropertiesSet()                                  │

│       │    │                                                   │

│       │    ├─ 1. 解析常规MyBatis配置 (XML/注解)                 │

│       │    │                                                   │

│       │    ├─ 2. ★ SqlInjector.inject(configuration)           │

│       │    │    │                                              │

│       │    │    ├─ 遍历所有 Mapper Class                       │

│       │    │    │    ├─ 检查是否继承 BaseMapper                 │

│       │    │    │    │                                        │

│       │    │    │    ├─ 获取实体类 TableInfo                   │

│       │    │    │    │    (解析 @TableName/@TableId/@TableField)│

│       │    │    │    │                                        │

│       │    │    │    ├─ ★ AbstractSqlInjector.injectAllUser()  │

│       │    │    │    │    遍历 AbstractMethod 列表:            │

│       │    │    │    │    ├─ Insert.inject() → MappedStatement │

│       │    │    │    │    ├─ DeleteById.inject()               │

│       │    │    │    │    ├─ UpdateById.inject()               │

│       │    │    │    │    ├─ SelectById.inject()               │

│       │    │    │    │    ├─ SelectList.inject()               │

│       │    │    │    │    └─ ... (共17+个方法)                  │

│       │    │    │    │                                        │

│       │    │    │    └─ 注册到 Configuration.mappedStatements   │

│       │    │    │       key = "Mapper全限定名.方法名"            │

│       │    │    │                                              │

│       │    └─ 返回 SqlSessionFactory                           │

│       │                                                        │

│       ▼                                                        │

│  运行时: userMapper.selectById(1)                              │

│       │                                                        │

│       ├─ MapperProxy.invoke()                                  │

│       ├─ MapperMethod.execute()                                │

│       ├─ SqlSession.selectOne("com.xx.UserMapper.selectById")  │

│       ├─ Configuration获取MappedStatement (启动时注入的)         │

│       └─ Executor执行SQL → 返回结果                             │

│                                                                │

└────────────────────────────────────────────────────────────────┘

### 源码关键：AbstractSqlInjector

public abstract classAbstractSqlInjectorimplementsISqlInjector {

@Override

public voidinspectInject(MapperBuilderAssistant builderAssistant, Class<?> mapperClass) {

Class<?> modelClass = extractModelClass(mapperClass);

// 1. 解析实体类，提取表信息（表名、主键、字段映射）

TableInfo tableInfo = TableInfoHelper.initTableInfo(

builderAssistant, modelClass);

// 2. ★ 核心方法：遍历所有AbstractMethod，逐个注入SQL

List<AbstractMethod> methodList = getMethodList(mapperClass, tableInfo);

// 调用每个AbstractMethod的inject方法

methodList.forEach(m -> m.inject(builderAssistant, mapperClass, modelClass, tableInfo));

}

// DefaultSqlInjector实现：返回17个内置方法

@Override

publicList<AbstractMethod> getMethodList(Class<?> mapperClass, TableInfo tableInfo) {

returnStream.of(

newInsert(tableInfo),

newDelete(tableInfo),

newDeleteById(tableInfo),

newUpdate(tableInfo),

newUpdateById(tableInfo),

newSelectById(tableInfo),

newSelectList(tableInfo),

newSelectCount(tableInfo),

// ... 共17个方法

).collect(Collectors.toList());

}

}

// AbstractMethod.inject()：生成MappedStatement

public abstract classAbstractMethodimplementsConstants {

public voidinject(MapperBuilderAssistant builderAssistant,

Class<?> mapperClass, Class<?> modelClass, TableInfo tableInfo) {

// 1. 生成SQL模板（使用SqlMethod枚举定义的模板）

String sql = sqlMethod.getSql();

// 2. 生成SQL ID：Mapper全限定名 + "." + 方法名

String statementId = mapperClass.getName() + "." + method;

// 3. ★ 调用addMappedStatement注册到Configuration

SqlSource sqlSource = languageDriver.createSqlSource(configuration, sql, modelClass);

MapperBuilderAssistant assistant = builderAssistant;

assistant.addMappedStatement(statementId, sqlSource, sqlCommandType, ...);

}

}

// SqlMethod枚举：定义每个方法的SQL模板

public enumSqlMethod {

INSERT("insert", "插入一条记录",

"INSERT INTO %s %s VALUES %s"),

DELETE_BY_ID("deleteById", "根据ID删除",

"DELETE FROM %s WHERE %s=#{%s}"),

UPDATE_BY_ID("updateById", "根据ID更新",

"UPDATE %s %s WHERE %s=#{%s}"),

SELECT_BY_ID("selectById", "根据ID查询",

"SELECT %s FROM %s WHERE %s=#{%s}");

private finalString method;

private finalString desc;

private finalString sql;

}

### 与手写XML的区别

| 对比维度 | 手写XML | BaseMapper自动注入 |
| --- | --- | --- |
| ** SQL编写 ** | 开发者手写每条SQL | SqlMethod枚举模板自动填充 |
| ** MappedStatement ** | XMLMapperBuilder解析XML生成 | AbstractMethod.inject()生成 |
| ** 注册时机 ** | SqlSessionFactory构建时 | SqlSessionFactory构建后（afterPropertiesSet） |
| ** 存储位置 ** | Configuration.mappedStatements | 同一个Configuration.mappedStatements |
| ** 运行时 ** | 完全一样：MapperProxy → Executor | 完全一样 |

💡**面试加分点：**强调"BaseMapper不是魔法"——它在启动时往MyBatis的 `Configuration.mappedStatements` 中注册了和手写XML一模一样的 `MappedStatement` 对象。运行时调用 `selectById()` 和调用手写的 `<select id="selectById">` 走的是**完全相同的执行链路**。MP只是在"编译期/启动期"帮你写了SQL，运行期没有额外开销。

## Q2 ★★★★★ 条件构造器Wrapper体系原理？（高频核心题）

Wrapper是MyBatis-Plus最常用的特性之一。面试官常问： `QueryWrapper` 、 `LambdaQueryWrapper` 、 `UpdateWrapper` 有什么区别？Lambda是怎么解析字段名的？链式调用怎么实现的？

### 核心回答

Wrapper体系以 `AbstractWrapper` 为基类，通过**链式调用**拼接SQL条件。 `QueryWrapper` 用于查询， `UpdateWrapper` 用于更新。 `LambdaQueryWrapper` 通过 `SFunction` （序列化Lambda）解析字段名，实现了编译期字段名检查，避免了字符串硬编码。所有条件值都通过 `#{ew.paramNameValuePairs.xxx}` 参数化传入，天然防SQL注入。

### Wrapper继承体系

AbstractWrapper<T, String, R>  (基类: 条件拼接核心)

│

│  字段: MergeSegments expression (SQL条件段)

│  字段: Map paramNameValuePairs (参数值Map)

│  方法: eq/ne/gt/lt/like/in/between... (返回this, 链式)

│

├─ QueryWrapper<T>

│    ├─ 实现 Query接口: select(String...)

│    ├─ 用于构建 SELECT 语句的WHERE条件

│    └─ 用法: new QueryWrapper().eq("name","张三")

│

├─ UpdateWrapper<T>

│    ├─ 实现 Update接口: set(String, Object)

│    ├─ 用于构建 UPDATE 语句的SET和WHERE

│    └─ 用法: new UpdateWrapper().set("age",18).eq("id",1)

│

└─ LambdaWrapper (抽象)

│

├─ LambdaQueryWrapper<T>

│    ├─ 字段: SFunction<T,?> entity (Lambda引用)

│    ├─ 通过 SerializedLambda 解析字段名

│    └─ 用法: lambdaQuery().eq(User::getName,"张三")

│

└─ LambdaUpdateWrapper<T>

└─ 用法: lambdaUpdate().set(User::getAge,18).eq(User::getId,1)

### 链式调用原理：return this

public abstract classAbstractWrapper<T, SFunction, R> extendsWrapper<T> {

// SQL条件段：管理WHERE条件的拼接

protectedMergeSegments expression;

// 参数值Map：存储条件值，运行时用 #{ew.paramNameValuePairs.MPGENVALxxx} 引用

protectedMap<String, Object> paramNameValuePairs;

// ★ 每个条件方法都返回this，实现链式调用

publicReq(SFunction column, Object val) {

return addCondition(true, column, SqlKeyword.EQ, val);

}

publicRlike(SFunction column, Object val) {

return like(true, column, val);

}

// 实际拼接方法

protectedRaddCondition(boolean condition, SFunction column,

SqlKeyword keyword, Object val) {

if (condition) {

// 1. 解析列名（Lambda模式下从SFunction提取）

String columnName = columnToString(column);

// 2. 生成参数占位符名：MPGENVAL + 自增序号

String paramName = Constants.MYBATIS_PLUS + getNextParamName();

// 3. 将值存入paramNameValuePairs

paramNameValuePairs.put(paramName, val);

// 4. 拼接条件段：column = #{ew.paramNameValuePairs.MPGENVAL1}

expression.add(() -> columnName + keyword.getSqlSegment()

+ "#{ew.paramNameValuePairs." + paramName + "}");

}

// ★ 返回this，实现链式调用

return typedThis;

}

}

### Lambda解析字段名原理：SerializedLambda

 `LambdaQueryWrapper` 使用 `User::getName` 方法引用，MP通过Java序列化机制将Lambda转换为 `SerializedLambda` 对象，从中提取 `implMethodName` （如 `getName` ），再通过 `LambdaUtils` 解析出字段名 `name` 。

// 1. SFunction：可序列化的Function接口

@FunctionalInterface

public interfaceSFunction<T, R> extendsFunction<T, R>, Serializable {

}

// 2. LambdaUtils.resolve()：解析SFunction为SerializedLambda

public final classLambdaUtils {

public staticSerializedLambdaresolve(SFunction<?, ?> func) {

// ★ 通过writeReplace获取SerializedLambda

try {

SerializedLambda lambda = (SerializedLambda)

func.writeReplace();  // 序列化Lambda获取元数据

return lambda;

} catch (NotSerializableException e) {

throw newMybatisPlusException("Lambda需要Serializable接口");

}

}

}

// 3. columnToString()：从Lambda提取字段名

protectedStringcolumnToString(SFunction column) {

SerializedLambda lambda = LambdaUtils.resolve(column);

// 获取方法名，如 "getName"

String fieldName = PropertyNamer.methodToProperty(lambda.getImplMethodName());

// "getName" → "name"，"getUserName" → "userName"

return fieldName;

}

### 使用示例对比

// ===== 1. QueryWrapper（字符串列名） =====

QueryWrapper<User> wrapper = newQueryWrapper<>();

wrapper.eq("name", "张三")

.ge("age", 18)

.like("email", "@gmail.com")

.orderByDesc("create_time");

// SQL: WHERE name = ? AND age >= ? AND email LIKE ? ORDER BY create_time DESC

// ===== 2. LambdaQueryWrapper（方法引用，编译期检查） =====

LambdaQueryWrapper<User> lambda = newLambdaQueryWrapper<>();

lambda.eq(User::getName, "张三")

.ge(User::getAge, 18)

.like(User::getEmail, "@gmail.com")

.orderByDesc(User::getCreateTime);

// ★ 如果User类删了getEmail方法，编译期就报错！

// ===== 3. UpdateWrapper =====

UpdateWrapper<User> update = newUpdateWrapper<>();

update.set("name", "李四")

.set("age", 20)

.eq("id", 1);

// SQL: UPDATE user SET name = ?, age = ? WHERE id = ?

// ===== 4. 链式查询（LambdaUpdateWrapper） =====

userMapper.update(null,

newLambdaUpdateWrapper<User>()

.set(User::getStatus, 0)

.eq(User::getAge, 18)

);

### SQL注入防护机制

⚠️**安全机制：**Wrapper的所有条件值都存储在 `paramNameValuePairs` 中，SQL中以 `#{ew.paramNameValuePairs.MPGENVAL1}` 占位。这和MyBatis的 `#{}` 预编译机制完全一致——参数通过 `PreparedStatement.setXxx()` 设置，**天然防SQL注入**。但注意： `apply()` 和 `last()` 方法直接拼接SQL字符串，使用时需手动防注入。

💡**面试加分点：**提到 `SFunction` 继承了 `Serializable` 接口——这是Lambda能解析字段名的关键。普通 `Function` 不可序列化，无法获取 `SerializedLambda` 。MP自定义 `SFunction` 接口强制Lambda实现 `writeReplace()` ，返回 `SerializedLambda` 对象，从中提取 `implMethodName` （如 `getName` ），再用 `PropertyNamer` 转为属性名 `name` 。这是**函数式编程 + 序列化机制**的经典应用。

## Q3 ★★★★ 自动填充与逻辑删除原理？

自动填充和逻辑删除是MyBatis-Plus最实用的两个特性。面试官期望你能从拦截器层面说清楚它们的实现原理。

### 自动填充：MetaObjectHandler

自动填充用于在INSERT/UPDATE时自动设置 `create_time` 、 `update_time` 、 `create_by` 等公共字段。通过 `@TableField(fill = FieldFill.INSERT)` 标注哪些字段需要填充，然后实现 `MetaObjectHandler` 接口定义填充逻辑。

// 1. 实体类标注填充策略

@Data

@TableName("user")

public classUser {

@TableId(type = IdType.AUTO)

privateLong id;

privateString name;

// ★ INSERT时自动填充

@TableField(fill = FieldFill.INSERT)

privateLocalDateTime createTime;

// ★ INSERT和UPDATE时都自动填充

@TableField(fill = FieldFill.INSERT_UPDATE)

privateLocalDateTime updateTime;

@TableField(fill = FieldFill.INSERT)

privateString createBy;

}

// 2. 实现MetaObjectHandler

@Component

public classMyMetaObjectHandlerimplementsMetaObjectHandler {

// ★ INSERT时触发

@Override

public voidinsertFill(MetaObject metaObject) {

LocalDateTime now = LocalDateTime.now();

// strictInsertFill: 严格模式，字段不存在不报错

this.strictInsertFill(metaObject, "createTime", LocalDateTime.class, now);

this.strictInsertFill(metaObject, "updateTime", LocalDateTime.class, now);

this.strictInsertFill(metaObject, "createBy", String.class, SecurityUtils.getCurrentUser());

}

// ★ UPDATE时触发

@Override

public voidupdateFill(MetaObject metaObject) {

this.strictUpdateFill(metaObject, "updateTime", LocalDateTime.class, LocalDateTime.now());

}

}

/*

* 原理：MP的Insert/Update AbstractMethod在构建SQL时，

* 会检查TableInfo中标注了fill属性的Field。

* 如果字段需要填充，在执行前通过MetaObjectHandler

* 将值设置到实体对象的对应属性中，

* 然后SQL正常使用该属性值。

*

* MetaObject是MyBatis的反射工具类，

* 可安全地get/set对象属性（支持嵌套路径）

*/

### 逻辑删除：@TableLogic

逻辑删除（软删除）是在删除操作时不真正执行 `DELETE` ，而是执行 `UPDATE` 设置删除标记字段（如 `deleted=1` ）。查询时自动拼接 `deleted=0` 条件过滤已删除记录。

// 1. 实体类标注逻辑删除字段

@Data

@TableName("user")

public classUser {

@TableId(type = IdType.AUTO)

privateLong id;

privateString name;

// ★ 逻辑删除字段

@TableLogic

privateInteger deleted;

// value = "0" 表示未删除（默认值）

// delval = "1" 表示已删除（删除时设置的值）

}

// 2. 全局配置（application.yml）

// mybatis-plus:

//   global-config:

//     db-config:

//       logic-delete-field: deleted   # 全局逻辑删除字段名

//       logic-delete-value: 1          # 已删除值

//       logic-not-delete-value: 0      # 未删除值

// 3. 调用deleteById → 实际执行UPDATE

userMapper.deleteById(1);

// 实际SQL: UPDATE user SET deleted = 1 WHERE id = 1 AND deleted = 0

// 4. 查询时自动过滤已删除记录

userMapper.selectList(null);

// 实际SQL: SELECT * FROM user WHERE deleted = 0

userMapper.selectById(1);

// 实际SQL: SELECT * FROM user WHERE id = 1 AND deleted = 0

### 逻辑删除拦截原理

┌────────────────────────────────────────────────────────────────┐

│               逻辑删除拦截原理                                   │

├────────────────────────────────────────────────────────────────┤

│                                                                │

│  调用 deleteById(1)                                             │

│       │                                                        │

│       ▼                                                        │

│  SqlInjector 注入 DeleteById 的 SQL 模板                        │

│       │                                                        │

│       ├─ ★ 检测到 @TableLogic 注解                              │

│       │                                                        │

│       ├─ 将原始SQL模板从 DELETE 改写为 UPDATE:                    │

│       │    原始: DELETE FROM %s WHERE %s=#{%s}                  │

│       │    改写: UPDATE %s SET deleted=1 WHERE %s=#{%s}         │

│       │         AND deleted=0                                  │

│       │                                                        │

│       ▼                                                        │

│  注入到 Configuration (MappedStatement)                         │

│       │                                                        │

│       ▼                                                        │

│  运行时执行: UPDATE user SET deleted=1 WHERE id=1 AND deleted=0 │

│                                                                │

│  ──────────────────────────────────────────────────────        │

│                                                                │

│  调用 selectList/selectById 等查询方法                          │

│       │                                                        │

│       ▼                                                        │

│  SqlInjector 注入 Select 模板时                                 │

│       │                                                        │

│       ├─ ★ 检测到 @TableLogic 注解                              │

│       │                                                        │

│       ├─ 自动在 WHERE 后拼接: AND deleted=0                     │

│       │    原始: SELECT * FROM %s WHERE %s=#{%s}                │

│       │    改写: SELECT * FROM %s WHERE %s=#{%s} AND deleted=0  │

│       │                                                        │

│       ├─ SELECT * FROM user (无条件查询)                        │

│       │    改写: SELECT * FROM user WHERE deleted=0             │

│       │                                                        │

│       ▼                                                        │

│  运行时执行: SELECT * FROM user WHERE deleted=0                 │

│                                                                │

└────────────────────────────────────────────────────────────────┘

💡**面试加分点：**逻辑删除的SQL改写发生在**启动期**而非运行期—— `TableInfoHelper.initTableInfo()` 解析 `@TableLogic` 后， `DeleteById` 等 `AbstractMethod` 在 `inject()` 时就生成了改写后的SQL模板。这意味着运行时 `deleteById()` 和普通 `update` 一样快，没有额外拦截开销。另外， `Wrapper` 的条件也会自动拼接 `deleted=0` ，无需开发者手动添加。

## Q4 ★★★★★ 分页插件PaginationInnerInterceptor源码？（高频核心题）

分页是后端开发最常见的需求之一。MyBatis-Plus 3.x的分页插件 `PaginationInnerInterceptor` 是如何工作的？面试官期望你能从源码层面讲清楚 `beforeQuery` 流程、Count SQL优化和方言适配。

### 核心回答

MyBatis-Plus 3.x采用 `InnerInterceptor` 链式插件体系， `PaginationInnerInterceptor` 通过 `beforeQuery()` 在SQL执行前拦截，先执行COUNT查询获取总数，再根据数据库方言（MySQL的LIMIT、Oracle的ROWNUM）改写原始SQL添加分页参数。

### MyBatis-Plus 3.x 插件体系

┌────────────────────────────────────────────────────────────────┐

│            MyBatis-Plus 3.x InnerInterceptor 插件链              │

├────────────────────────────────────────────────────────────────┤

│                                                                │

│  MybatisPlusInterceptor (核心拦截器)                            │

│  implements Interceptor (MyBatis原生插件接口)                   │

│       │                                                        │

│       ├─ intercept() → 在Executor.query前执行                   │

│       │    │                                                   │

│       │    ├─ 遍历 InnerInterceptor 链                          │

│       │    │                                                   │

│       │    ├─ 1. PaginationInnerInterceptor.beforeQuery()      │

│       │    │    (分页：COUNT + 改写SQL)                         │

│       │    │                                                   │

│       │    ├─ 2. OptimisticLockerInnerInterceptor              │

│       │    │    .beforeUpdate() (乐观锁)                       │

│       │    │                                                   │

│       │    ├─ 3. BlockAttackInnerInterceptor                   │

│       │    │    .beforeQuery() (防全表更新/删除)                │

│       │    │                                                   │

│       │    ├─ 4. DataPermissionInterceptor                     │

│       │    │    .beforeQuery() (数据权限)                      │

│       │    │                                                   │

│       │    ├─ ... 可继续添加自定义InnerInterceptor              │

│       │    │                                                   │

│       │    └─ 最后执行原始 Executor.query()                     │

│       │                                                        │

│       ▼                                                        │

│  Configuration 配置:                                           │

│  MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();│

│  interceptor.addInnerInterceptor(new PaginationInnerInterceptor(dbType));│

│  interceptor.addInnerInterceptor(new OptimisticLockerInnerInterceptor());│

│                                                                │

└────────────────────────────────────────────────────────────────┘

### 分页插件执行流程

用户代码: page = new Page(1, 10);

userMapper.selectPage(page, wrapper);

│

▼

┌──────────────────────────────────────────────────┐

│ MapperProxy.invoke()                              │

│  → selectPage() 调用 SqlSession.selectList()     │

└──────────────────────┬───────────────────────────┘

▼

┌──────────────────────────────────────────────────┐

│ MybatisPlusInterceptor.intercept()                │

│  → 检测方法参数中是否有 IPage 对象                 │

│  → 有 → 进入分页逻辑                              │

└──────────────────────┬───────────────────────────┘

▼

┌──────────────────────────────────────────────────┐

│ PaginationInnerInterceptor.beforeQuery()          │

│                                                   │

│  ① 从参数中提取 IPage 对象                        │

│     page = (IPage) args[?]                        │

│                                                   │

│  ② 构建 COUNT SQL                                │

│     原始SQL: SELECT * FROM user WHERE age > 18    │

│             ORDER BY create_time DESC             │

│     ★ 智能去除 ORDER BY (Count优化)               │

│     CountSQL: SELECT COUNT(*) FROM user           │

│               WHERE age > 18                      │

│                                                   │

│  ③ 执行 COUNT 查询                                │

│     → 调用 executor.query(countSql)               │

│     → 设置 page.setTotal(总数)                    │

│                                                   │

│  ④ 判断是否需要查数据                             │

│     if (total <= 0 || 当前页 > 总页数)           │

│       → 不执行查询，返回空列表                     │

│                                                   │

│  ⑤ ★ 改写原始SQL，添加分页                        │

│     MySQL: SELECT * FROM user WHERE age > 18      │

│            ORDER BY create_time DESC LIMIT 0, 10  │

│     Oracle: SELECT * FROM (                       │

│               SELECT t.*, ROWNUM rn FROM (...)    │

│               WHERE ROWNUM <= 10                  │

│             ) WHERE rn > 0                       │

│                                                   │

│  ⑥ 执行改写后的分页SQL                            │

│     → 设置 page.setRecords(结果列表)              │

└──────────────────────────────────────────────────┘

### 源码关键：PaginationInnerInterceptor

public classPaginationInnerInterceptorimplementsInnerInterceptor {

privateIDialect dialect;  // 数据库方言

@Override

public voidbeforeQuery(Executor executor, MappedStatement ms,

Object parameter, RowBounds rowBounds,

ResultHandler resultHandler, BoundSql boundSql) throwsSQLException {

// ① 从参数中查找 IPage 对象

IPage<?> page = ParameterUtils.findPage(parameter).orElse(null);

if (page == null) {

return;  // 不是分页查询，放行

}

// ② 如果需要查总数

if (page.searchCount()) {

// ★ 构建Count SQL

String originalSql = boundSql.getSql();

String countSql = SimpleParser.optimizedCountSql(originalSql);

// ★ 智能去除 ORDER BY（Count不需要排序）

// 执行Count查询

List<Object> result = executor.query(ms, parameter, rowBounds,

resultHandler, null, newBoundSql(configuration, countSql, ...));

Long total = (Long) result.get(0);

page.setTotal(total);

// 总数为0或超出页数，不查数据

if (total <= 0 || page.getCurrent() > page.getPages()) {

return;

}

}

// ③ ★ 改写SQL：根据方言添加分页语句

String originalSql = boundSql.getSql();

Long first = page.getSize() * (page.getCurrent() - 1);  // offset

Long limit = page.getSize();  // pageSize

// dialect.consumesetModelSql() 返回方言对应的分页SQL

// MySQL: originalSql + " LIMIT " + first + "," + limit

// Oracle: 嵌套ROWNUM子查询

String pageSql = dialect.consumesetModelSql(originalSql, first, limit);

// ④ ★ 用反射替换BoundSql中的SQL

PluginUtils.mpBoundSql(boundSql).sql(pageSql);

// ⑤ 放行，执行改写后的SQL

}

}

// 方言适配：IDialect接口

public interfaceIDialect {

DialectModelbuildPaginationSql(String originalSql, long offset, long limit);

}

// MySQL方言

public classMySqlDialectimplementsIDialect {

@Override

publicDialectModelbuildPaginationSql(String sql, long offset, long limit) {

// SELECT ... LIMIT offset, limit

String pageSql = sql + " LIMIT " + offset + "," + limit;

return newDialectModel(pageSql);

}

}

// Oracle方言

public classOracleDialectimplementsIDialect {

@Override

publicDialectModelbuildPaginationSql(String sql, long offset, long limit) {

// 嵌套ROWNUM子查询

String pageSql = "SELECT * FROM (SELECT t.*, ROWNUM rn FROM ("

+ sql + ") t WHERE ROWNUM <= " + (offset + limit)

+ ") WHERE rn > " + offset;

return newDialectModel(pageSql);

}

}

### Count SQL优化：智能去除ORDER BY

// 原始SQL（带排序）

String originalSql = "SELECT * FROM user WHERE age > 18 ORDER BY create_time DESC";

// ★ 未优化：直接套COUNT

// SELECT COUNT(*) FROM (SELECT * FROM user WHERE age > 18 ORDER BY create_time DESC) t

// 问题：子查询包含ORDER BY，数据库需要额外排序，浪费性能

// ★ MP优化：智能去除ORDER BY

// SELECT COUNT(*) FROM (SELECT * FROM user WHERE age > 18) t

// 或者更优：

// SELECT COUNT(*) FROM user WHERE age > 18

// SimpleParser.optimizedCountSql()核心逻辑：

// 1. 正则匹配 ORDER BY 子句的位置

// 2. 如果ORDER BY不在子查询内部 → 直接截断

// 3. 如果原SQL是简单单表查询 → 直接替换为 SELECT COUNT(*)

// 4. 如果是多表JOIN → 保留子查询结构，只去除ORDER BY

💡**面试加分点：**强调 `InnerInterceptor` 与MyBatis原生 `Interceptor` 的关系—— `MybatisPlusInterceptor` 本身是一个MyBatis原生 `Interceptor` ，它内部维护了一个 `List<InnerInterceptor>` 链。原生 `intercept()` 方法会依次调用每个 `InnerInterceptor` 的 `beforeQuery` / `beforeUpdate` / `beforePrepare` 方法。这种设计让MP的插件体系比原生MyBatis更细粒度——开发者只需实现 `InnerInterceptor` 接口，不需要关心JDK动态代理的细节。

## Q5 ★★★★ MyBatis-Plus vs MyBatis：什么时候用哪个？

这是架构选型面试题。面试官想考察你对两者优劣的判断力和混合使用的能力。

### 核心回答

MyBatis-Plus是MyBatis的增强工具，"只做增强不做改变"。对于CRUD为主的业务系统，MP的BaseMapper+Wrapper能节省大量模板代码；对于复杂报表SQL、多表联查、存储过程调用等场景，原生MyBatis的XML更灵活可控。两者可以**在同一个项目中共存**——MP的Mapper继承BaseMapper的同时，仍可使用XML自定义SQL。

### 选型对比

| 对比维度 | MyBatis-Plus | 原生MyBatis |
| --- | --- | --- |
| ** CRUD开发效率 ** | 极高（零SQL） | 低（每条SQL手写） |
| ** 复杂SQL灵活性 ** | 一般（Wrapper有上限） | 极高（XML完全自由） |
| ** 多表联查 ** | 支持但不够优雅 | XML ResultMap最强 |
| ** 动态SQL ** | Wrapper链式拼接 | XML标签 if/where/foreach |
| ** 分页 ** | 内置插件一行搞定 | 需PageHelper或手写 |
| ** 代码生成 ** | 内置代码生成器 | 需MyBatis Generator |
| ** 学习成本 ** | 中等（需学MP特有API） | 低（SQL即文档） |
| ** SQL可控性 ** | 弱（SQL由框架生成） | 强（每条SQL可见） |
| ** 性能开销 ** | 启动期注入，运行期零开销 | 无额外开销 |

### 性能差异分析

/*

* 性能差异分析：

*

* 1. SQL生成开销：仅在启动期

*    - MP的SqlInjector在Spring容器初始化时完成所有SQL注入

*    - 运行时调用selectById()和手写XML走完全相同的执行链路

*    - 性能差异 = 0（运行期无额外反射/生成开销）

*

* 2. Wrapper条件拼接开销：极小

*    - 链式调用本质是往List和Map中添加元素

*    - 每次eq/like调用约几纳秒

*    - 对比SQL执行耗时（通常毫秒级），完全可忽略

*

* 3. 分页插件开销：一次额外COUNT查询

*    - beforeQuery()额外执行一次COUNT SQL

*    - 如果不需要总数：page.setSearchCount(false)可跳过

*    - COUNT查询走数据库索引，通常几毫秒

*

* 4. Lambda解析开销：首次解析有微小开销

*    - SerializedLambda解析涉及反射

*    - MP用LambdaMeta缓存解析结果，后续调用直接读缓存

*    - 实际影响：首次调用约0.1ms，后续0ms

*

* 结论：MP vs 原生MyBatis运行期性能差异可忽略不计

*       选型应以开发效率和SQL可维护性为准

*/

### 混合使用最佳实践

// 1. Mapper继承BaseMapper（获得通用CRUD）

@Mapper

public interfaceUserMapperextendsBaseMapper<User> {

// 2. 复杂查询仍用XML自定义SQL

List<UserVO> selectUserWithOrders(@Param("query") UserQueryDTO query);

// 3. 简单条件查询用Wrapper（无需XML）

// userMapper.selectList(new LambdaQueryWrapper<>().eq(User::getName, "张三"))

}

<!-- UserMapper.xml: 复杂多表联查 -->

<select id="selectUserWithOrders" resultType="UserVO">

SELECT

u.id, u.name, u.email,

o.order_no, o.amount, o.create_time

FROM user u

LEFT JOIN orders o ON u.id = o.user_id

WHERE u.deleted = 0

<if test="query.name != null and query.name != ''">

AND u.name LIKE CONCAT('%', #{query.name}, '%')

</if>

<if test="query.startDate != null">

AND o.create_time >= #{query.startDate}

</if>

ORDER BY o.create_time DESC

</select>

/*

* 最佳实践总结：

* - 简单单表CRUD → BaseMapper + Wrapper（零XML）

* - 中等复杂查询 → LambdaQueryWrapper（多条件组合）

* - 复杂多表联查 → XML + ResultMap

* - 报表统计SQL → XML（SQL即文档，便于DBA优化）

* - 两者共存：继承BaseMapper + XML自定义方法

*/

💡**面试加分点：**提到"MP不改变MyBatis"——MP的 `BaseMapper` 方法和XML自定义方法存储在同一个 `Configuration.mappedStatements` 中，运行时走完全相同的 `MapperProxy → MapperMethod → Executor` 链路。这意味着你可以在一个 `UserMapper` 中既使用 `selectById()` （MP注入），又使用 `selectUserWithOrders()` （XML定义），两者互不冲突。

## Q6 ★★★★ 乐观锁与自定义TypeHandler原理？

乐观锁是并发控制的常见方案，自定义TypeHandler处理JSON等复杂字段类型是实际开发中的高频需求。

### 乐观锁：@Version + OptimisticLockerInnerInterceptor

MyBatis-Plus通过 `@Version` 注解标记版本字段，配合 `OptimisticLockerInnerInterceptor` 插件，在UPDATE时自动将 `version` 加1并作为WHERE条件。

// 1. 实体类标注@Version

@Data

@TableName("product")

public classProduct {

@TableId(type = IdType.AUTO)

privateLong id;

privateString name;

privateInteger stock;

// ★ 乐观锁版本号字段

@Version

privateInteger version;

}

// 2. 注册乐观锁插件

@Configuration

public classMybatisPlusConfig {

@Bean

publicMybatisPlusInterceptormybatisPlusInterceptor() {

MybatisPlusInterceptor interceptor = newMybatisPlusInterceptor();

// ★ 添加乐观锁插件

interceptor.addInnerInterceptor(newOptimisticLockerInnerInterceptor());

// 添加分页插件

interceptor.addInnerInterceptor(newPaginationInnerInterceptor(DbType.MYSQL));

return interceptor;

}

}

// 3. 使用：先查询再更新

Product product = productMapper.selectById(1);

// product.version = 0

product.setStock(product.getStock() - 1);

int rows = productMapper.updateById(product);

/*

* ★ 实际执行的SQL:

* UPDATE product SET stock = ?, version = 1

* WHERE id = ? AND version = 0

*

* 如果其他线程已经把version改成了1，

* WHERE version = 0 不匹配 → rows = 0 → 更新失败

* → 业务层重试或抛异常

*/

### OptimisticLockerInnerInterceptor源码

public classOptimisticLockerInnerInterceptorimplementsInnerInterceptor {

@Override

public booleanbeforeUpdate(Executor executor, MappedStatement ms,

Object parameter) throwsSQLException {

// ① 只拦截UPDATE操作

if (ms.getSqlCommandType() != SqlCommandType.UPDATE) {

return true;

}

// ② 从参数中获取实体对象

Object entity = ParameterUtils.getEntity(parameter);

if (entity == null) {

return true;

}

// ③ 获取TableInfo，查找@Version字段

TableInfo tableInfo = TableInfoHelper.getTableInfo(entity.getClass());

Field versionField = tableInfo.getVersionField();

if (versionField == null) {

return true;  // 没有@Version字段，放行

}

// ④ 获取当前version值

Object originalVersion = versionField.get(entity);

if (originalVersion == null) {

return true;  // version为null，不处理

}

// ⑤ ★ 更新实体中的version值（+1）

Object newVersion = incrementVersion(originalVersion);

versionField.set(entity, newVersion);

// ⑥ ★ 在SQL的WHERE条件中追加 version = 原始值

BoundSql boundSql = ms.getBoundSql(parameter);

String sql = boundSql.getSql();

// 原始SQL: UPDATE product SET stock=?, version=1 WHERE id=?

// ★ 追加后: UPDATE product SET stock=?, version=1 WHERE id=? AND version=0

String newSql = SqlParserUtils.appendOptimisticCondition(sql,

tableInfo.getVersionColumnName(), originalVersion);

PluginUtils.mpBoundSql(boundSql).sql(newSql);

return true;

}

// 版本号递增：支持Integer/Long/Timestamp

privateObjectincrementVersion(Object original) {

if (original instanceofInteger) {

return (Integer) original + 1;

} else if (original instanceofLong) {

return (Long) original + 1L;

} else if (original instanceofDate) {

return newDate();

}

throw newMybatisPlusException("不支持的version类型");

}

}

### 自定义TypeHandler处理JSON字段

当数据库字段为JSON类型（如MySQL的JSON列），需要自定义TypeHandler实现Java对象与JSON字符串的互转。

// 1. 实体类：用 @TableField(typeHandler) 指定TypeHandler

@Data

@TableName(value = "product", autoResultMap = true)

public classProduct {

@TableId(type = IdType.AUTO)

privateLong id;

privateString name;

// ★ JSON字段，指定自定义TypeHandler

@TableField(typeHandler = JacksonTypeHandler.class)

privateList<String> tags;

// ★ 另一个JSON字段

@TableField(typeHandler = JacksonTypeHandler.class)

privateProductConfig config;

}

// 2. 自定义TypeHandler（MP已内置JacksonTypeHandler，这里展示原理）

@MappedTypes({Object.class})

@MappedJdbcTypes(JdbcType.VARCHAR)

public classJacksonTypeHandlerextendsAbstractJsonTypeHandler<Object> {

private staticObjectMapper OBJECT_MAPPER;

// ★ 写入数据库：Java对象 → JSON字符串

@Override

protectedStringtoJson(Object obj) {

try {

return OBJECT_MAPPER.writeValueAsString(obj);

} catch (JsonProcessingException e) {

throw newRuntimeException(e);

}

}

// ★ 从数据库读取：JSON字符串 → Java对象

@Override

protectedObjectparse(String json) {

try {

return OBJECT_MAPPER.readValue(json, Object.class);

} catch (IOException e) {

throw newRuntimeException(e);

}

}

}

// 3. 使用：透明操作JSON字段

Product product = newProduct();

product.setName("手机");

product.setTags(Arrays.asList("电子产品", "通讯"));

product.setConfig(newProductConfig("red", 5));

productMapper.insert(product);

// SQL: INSERT INTO product (name, tags, config) VALUES ('手机', '["电子产品","通讯"]', '{"color":"red","weight":5}')

Product result = productMapper.selectById(product.getId());

// result.tags 自动反序列化为 List<String>

// result.config 自动反序列化为 ProductConfig 对象

⚠️**注意：**使用 `@TableField(typeHandler = ...)` 时， `@TableName` 必须设置 `autoResultMap = true` 。否则MP在查询时使用默认的ResultMap，不会应用自定义TypeHandler，JSON字段会以原始字符串返回。

💡**面试加分点：**乐观锁的 `beforeUpdate` 在 `Executor.update()` 之前执行——它做了两件事：①把实体对象的version字段值+1（影响SET子句）；②在SQL的WHERE后追加 `AND version = 原始值` （条件判断）。如果并发更新，只有一个线程的 `WHERE version = 0` 能匹配成功，其他线程 `updateById` 返回0，业务层据此重试。注意 `@Version` 字段必须通过 `selectById` 先查出来再更新，不能直接 `new` 一个对象设置version值——因为拦截器是从实体对象的version字段读取"原始版本号"的。

## 本课小结

| 面试题 | 核心要点 | 难度 |
| --- | --- | --- |
| ** Q1 BaseMapper通用CRUD原理 ** | SqlInjector启动时注入MappedStatement，AbstractMethod.inject()生成SQL模板，与手写XML等价 | ★★★★★ |
| ** Q2 Wrapper条件构造器 ** | 链式调用return this，Lambda通过SerializedLambda解析字段名，参数化防注入 | ★★★★★ |
| ** Q3 自动填充与逻辑删除 ** | MetaObjectHandler填充公共字段，@TableLogic启动期改写DELETE为UPDATE+查询拼接deleted=0 | ★★★★ |
| ** Q4 分页插件源码 ** | InnerInterceptor链，beforeQuery先COUNT再改写SQL，Count优化去除ORDER BY，方言适配LIMIT/ROWNUM | ★★★★★ |
| ** Q5 MP vs MyBatis ** | CRUD用MP提效，复杂SQL用XML，运行期性能差异为零，可混合使用 | ★★★★ |
| ** Q6 乐观锁与TypeHandler ** | @Version + OptimisticLockerInnerInterceptor改写WHERE，JacksonTypeHandler处理JSON字段 | ★★★★ |

下期课：**《第十八课：Linux高频面试题深度解析》**——文件权限chmod/chown、进程管理ps/top/kill、网络配置ifconfig/netstat、Shell脚本编程、Vim常用操作，面试运维必考。

**获取完整资料包**

在公众号回复「**MyBatisPlus**」，获取以下资料：
1. MyBatis-Plus面试题精选20道（含答案解析）
2. BaseMapper注入流程源码笔记
3. Wrapper条件构造器速查卡
4. MP分页插件原理图解PDF

面试宝典 · 技术交流群

面试被问到MyBatis-Plus原理却答不上来？BaseMapper的SQL是怎么自动生成的？Wrapper的Lambda到底怎么解析字段名？
加入面试交流群，和群友一起拆解MP源码，讨论高频面试题，互相分享面经！
群内每日推送面试题打卡，每周源码共读，带你从"会用"到"精通"。

**点击下方菜单「联系我」 → 扫码添加 → 备注「进群」**

### 下周预告：第十八课 · Linux高频面试题深度解析

关注「从CRUD到架构师」，面试不再慌
文件权限chmod/chown · 进程管理ps/top/kill · 网络配置ifconfig/netstat · Shell脚本 · Vim操作

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247484155&idx=1&sn=edc315be1af5d5a29f00a54b3b9ead05&chksm=f39a7bacc4edf2ba547923ee245be49a5803ce69fcc6d91ae619b5d9efe7c1f18b214173eb55
