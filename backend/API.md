# my-gis 后端 API 文档

> 版本：1.0.0-SNAPSHOT · 生成自源码 Javadoc（`node scripts/build-api-docs-backend.mjs`）

本文只列 **public 类型与 public 方法签名**，用于第三方系统集成与 AI 检索；实现细节以源码为准。

## 目录

- [my-gis](#my-gis) — GIS 能力层核心：图形解析、矢量读写、空间方言与算子
- [my-gis-ogr](#my-gis-ogr) — GDAL/OGR 文件数据集扩展（FileGDB / SHP / GeoJSON）

## my-gis

GIS 能力层核心：图形解析、矢量读写、空间方言与算子｜源文件 365 个

依赖坐标：

```xml
<dependency>
    <groupId>com.crhcss.gis</groupId>
    <artifactId>my-gis</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
```

### `com.crhcss.gis.autoconfigure`

#### `GisSettingsBinder`（class）

把 Spring Environment 绑成 GisSettings / GP 参数。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `GisSettings` | `bind(Environment environment)` |  |
| `int` | `areaSrid(Environment environment)` |  |
| `int` | `maxInMemoryFeatures(Environment environment)` |  |

#### `GisSpatialAutoConfiguration`（class）

GIS 能力层的自动装配入口。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `ISQLSyntaxFactory` | `sqlSyntaxFactory(Environment environment)` | SQL 方言工厂；SDE schema 由配置项提供，缺省 SDE；Oracle 分页模式 11g/12c，缺省 12c |
| `ISpatialConditionBuilder` | `spatialConditionBuilder()` | 属性条件构建（表单配置 + 固定过滤表达式 → 参数化条件） |
| `IGraphicImportEngine` | `graphicImportEngine(Environment environment)` | 图形导入解析（SHP zip / GeoJSON / 坐标文本 / CAD DXF → 统一 GeoJSON）： |

### `com.crhcss.gis.conversion`

#### `ConversionOutcome`（record）

策略执行结果；字段改名信息在计划里，由转换器合成最终的 ConversionResult。

#### `ConversionPlan`（record）

转换器完成公共准备后交给策略执行的计划：输入已打开、字段已按目标规则修正。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `boolean` | `isCancelRequested()` |  |

#### `FeatureDataConverter`（class）

要素类转换（ArcGIS: FeatureDataConverter）：任意两个已注册数据源之间互转。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `GPMessages` | `validate(FeatureClassName input, FeatureClassName output)` | 只读校验，不建工作区；输出工作区尚不存在时跳过重名与字段检查 |

#### `FieldMapping`（record）

输出字段与输入字段的对应：目标属性字段按位置对应输入字段名（校验修正只改名不增删、不换序）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `FieldMapping` | `shared(IFeatureClass source, IFeatureClass target)` | 追加到已有表：只写两边都有的属性列，几何列用目标表自己的列名。 |
| `Fields` | `attributesOf(IFeatureClass source)` |  |
| `boolean` | `isAttribute(Field field)` |  |
| `GeometryDef` | `geometryDef()` |  |
| `void` | `fill(IFeature feature, IFeatureBuffer buffer)` | 输入缺少的字段（或过滤器子字段未取的）写空 |

#### `SameDatabaseConversionStrategy`（class）

同库 CREATE TABLE AS SELECT：源与目标落在同一数据源且方言可写时，避免逐要素进出 JVM。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `int` | `getPriority()` |  |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `boolean` | `canConvert(ConversionPlan plan)` |  |
| `ConversionOutcome` | `convert(ConversionPlan plan)` |  |

#### `StreamingConversionStrategy`（class）

兜底策略：查询游标 → 插入游标逐要素复制，任意两个已注册数据源之间都可用。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `boolean` | `canConvert(ConversionPlan plan)` |  |
| `ConversionOutcome` | `convert(ConversionPlan plan)` | 单个要素的值或几何不被目标接受时记为无效对象并继续，其他异常中断整个转换。 |

### `com.crhcss.gis.datasource.codec`

#### `Detected`（enum）

探测到的格式

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Detected` | `detect(String fileName, byte[] head)` | 探测格式。 |
| `Detected` | `byExtension(String fileName)` | 按扩展名判断（不看内容）。 |
| `boolean` | `isZip(byte[] head)` | zip 魔数 50 4B 03 04 |
| `boolean` | `isShapefile(byte[] head)` | shp 头：大端 int 9994 |
| `boolean` | `isGeoPackage(byte[] head)` | GeoPackage：SQLite 头 + 偏移 68 处的 "GPKG"（普通 SQLite 库不会有这两者同时成立） |
| `boolean` | `isGeoJson(byte[] head)` | GeoJSON：首个非空白字符是 &#123; 或 [ |

#### `Family`（enum）

几何家族（决定 SHP 的 shapeType）

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `List<VectorFeature>` | `fromCollection(JsonNode collection)` | 从 GeoJSON FeatureCollection 拆出要素列表。 |
| `Family` | `familyOf(String type)` | 几何家族判定。 |
| `Family` | `requireSingleFamily(List<VectorFeature> features)` | 全量要素的几何家族：所有要素必须同族（空几何不参与判定）。 |

#### `FormatDetector`（class）

矢量数据格式探测：先看魔数，再用扩展名兜底。

#### `VectorFeature`（class）

一条待写要素：GeoJSON 几何 + 属性。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `ObjectNode` | `getGeometry()` | GeoJSON 几何对象；null 表示空几何（写 SHP 时落 NULL shape，DBF 仍占一行） |
| `Object>` | `getAttributes()` | 属性（保持插入顺序，字段顺序即写出顺序） |
| `boolean` | `isNullGeometry()` |  |

#### `VectorFeatures`（class）

要素集合的公共处理：GeoJSON FeatureCollection ↔ VectorFeature 列表、几何类型归一。

### `com.crhcss.gis.datasource.geojson`

#### `GeoJsonWorkspace`（class）

GeoJSON 工作区：目录下每个 .geojson / .json 文件是一个要素类。

#### `GeoJsonWorkspaceFactory`（class）

GeoJSON 工作区工厂（纯 Java）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `String` | `getWorkspaceDescription()` |  |
| `boolean` | `canCreate(VectorFormat format)` |  |

#### `GeoJsonWorkspaceFactoryProvider`（class）

GeoJSON 数据源提供者。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `IWorkspaceFactory` | `createFactory(GisContext context)` |  |

### `com.crhcss.gis.datasource.geojson.codec`

#### `GeoJsonSupport`（class）

GeoJSON 读取与校验：结构归一为 FeatureCollection，校验几何结构并按坐标系转换坐标

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Parsed` | `read(byte[] bytes, ObjectMapper mapper)` | 解析并归一 GeoJSON 文档 |
| `String` | `decodeText(byte[] bytes)` | 文本解码：UTF-8 优先，失败回退 GBK |
| `boolean` | `coordinatesOutOfLonLat(ObjectNode collection)` | 是否存在疑似投影坐标（超出经纬度范围） |
| `double[]` | `bbox(ObjectNode collection)` | 计算要素范围 |

#### `Parsed`（class）

GeoJSON 解析结果

### `com.crhcss.gis.datasource.memory`

#### `MemoryWorkspace`（class）

内存要素工作区。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `WorkspaceType` | `getType()` |  |
| `IPropertySet` | `getConnectionProperties()` |  |
| `List<String>` | `getFeatureClassNames()` |  |
| `IFeatureClass` | `openFeatureClass(String className)` |  |
| `IFeatureClass` | `createFeatureClass(String className, Fields fields)` |  |
| `void` | `deleteFeatureClass(String className)` | 删除内存要素类（AO 中属 IDataset.Delete；内存中间结果需要即时释放，故先在此提供） |
| `void` | `startEditing()` |  |
| `void` | `stopEditing(boolean saveEdits)` |  |
| `boolean` | `isBeingEdited()` |  |

#### `MemoryWorkspaceFactory`（class）

内存工作区工厂（ArcGIS: InMemoryWorkspaceFactory）：按名称在本运行时内共享，用作分析中间结果与转换中转。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `WorkspaceType` | `getWorkspaceType()` |  |
| `String` | `getWorkspaceDescription()` |  |
| `boolean` | `isWorkspace(IPropertySet connection)` |  |
| `IWorkspace` | `open(IPropertySet connection)` |  |
| `IWorkspace` | `create(IPropertySet connection)` |  |
| `void` | `delete(String name)` | 释放整个内存工作区（中间结果用完即删，避免常驻内存） |

#### `MemoryWorkspaceFactoryProvider`（class）

内存数据源提供者。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `IWorkspaceFactory` | `createFactory(GisContext context)` |  |

### `com.crhcss.gis.datasource.oraclesde`

#### `OracleSdeCatalog`（class）

Oracle + ArcSDE ST_Geometry 空间表目录。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `List<String>` | `listTables(IWorkspaceSql sql, String schema)` |  |
| `SqlTableMetadata` | `describe(IWorkspaceSql sql, TableName table, ISpatialReferenceFactory references)` |  |

#### `OracleSdeDialect`（class）

Oracle ArcSDE ST_Geometry 方言（只读）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `OracleSdeDialect` | `derivePaging(Integer databaseMajorVersion)` |  |
| `String` | `quote(String identifier)` |  |
| `String` | `shapeToClient(String columnRef)` |  |
| `String` | `shapeToWkt(String columnRef)` | SDE.ST_AsText 库内直出 WKT；SDE 无 ST_AsGeoJSON，GeoJSON 保持 422（与算子预览同口径） |
| `IGeometry` | `readShape(Object raw, ISpatialReference reference, IGeometryFactory factory)` |  |
| `String` | `shapeFromClient(int nativeSrid)` | 占位参数绑定 WKB（byte[]）；ST_Geometry 的 BLOB 重载按 WKB 解析 |
| `Object` | `shapeArgument(IGeometry shape, IGeometryFactory factory)` |  |
| `String` | `intersectsCall(String featureClassExpr, String selectingExpr, SpatialIndexSide side)` |  |
| `void` | `appendRelate(SqlBuilder sql, String columnRef, String probe, Object probeArg, String pattern)` |  |
| `void` | `appendPaging(SqlBuilder sql, int offset, int limit)` |  |
| `List<String>` | `boundsAggregates(String columnRef)` |  |
| `boolean` | `isWritable()` |  |
| `int` | `getMaxNameLength()` |  |
| `int` | `nativeSridOf(ISpatialReference reference)` | 只读方言不会建表，这里的值仅用于日志 |
| `List<String>` | `createTableStatements(TableName table, Fields fields, int nativeSrid)` |  |
| `String` | `insertShapeExpression(SqlTableMetadata metadata)` |  |

#### `OracleSdeWorkspaceFactoryProvider`（class）

Oracle ArcSDE ST_Geometry 数据源提供者；SDE 函数所在 schema 由设置项 #SDE_SCHEMA_KEY 指定。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |

### `com.crhcss.gis.datasource.postgis`

#### `PostgisCatalog`（class）

PostGIS 空间表目录：几何列取 geometry_columns，字段取 information_schema.columns，主键取 pg_index。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `List<String>` | `listTables(IWorkspaceSql sql, String schema)` |  |
| `SqlTableMetadata` | `describe(IWorkspaceSql sql, TableName table, ISpatialReferenceFactory references)` |  |

#### `PostgisDialect`（class）

PostGIS 方言：几何以 WKB 进出库，空间谓词用 ST_*，相离以外的关系先用 && 走 GiST 索引缩小候选集。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `quote(String identifier)` |  |
| `String` | `shapeToClient(String columnRef)` |  |
| `String` | `shapeToWkt(String columnRef)` | 库内直出文本几何：WKT 用 ST_AsText，GeoJSON 用 ST_AsGeoJSON（7 位小数，与算子预览同口径） |
| `String` | `shapeToGeoJson(String columnRef)` |  |
| `IGeometry` | `readShape(Object raw, ISpatialReference reference, IGeometryFactory factory)` |  |
| `String` | `shapeFromClient(int nativeSrid)` |  |
| `Object` | `shapeArgument(IGeometry shape, IGeometryFactory factory)` |  |
| `String` | `intersectsCall(String featureClassExpr, String selectingExpr, SpatialIndexSide side)` |  |
| `void` | `appendRelate(SqlBuilder sql, String columnRef, String probe, Object probeArg, String pattern)` |  |
| `void` | `appendPaging(SqlBuilder sql, int offset, int limit)` |  |
| `List<String>` | `boundsAggregates(String columnRef)` |  |
| `boolean` | `isWritable()` |  |
| `int` | `getMaxNameLength()` |  |
| `int` | `nativeSridOf(ISpatialReference reference)` |  |
| `List<String>` | `createTableStatements(TableName table, Fields fields, int nativeSrid)` | 线、面列声明为多部件类型，单部件与多部件要素都能写入 |
| `String` | `insertShapeExpression(SqlTableMetadata metadata)` |  |

#### `PostgisWorkspaceFactoryProvider`（class）

PostGIS 数据源提供者。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |

### `com.crhcss.gis.datasource.shapefile`

#### `ShapefileWorkspace`（class）

Shapefile 工作区：目录下每个 .shp 是一个要素类。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `FieldCheckResult` | `validate(Fields input)` |  |

#### `ShapefileWorkspaceFactory`（class）

Shapefile 工作区工厂（ArcGIS: ShapefileWorkspaceFactory），纯 Java、不依赖 GDAL。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `String` | `getWorkspaceDescription()` |  |
| `boolean` | `canCreate(VectorFormat format)` |  |

#### `ShapefileWorkspaceFactoryProvider`（class）

Shapefile 数据源提供者。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `IWorkspaceFactory` | `createFactory(GisContext context)` |  |

### `com.crhcss.gis.datasource.shapefile.codec`

#### `DbfField`（record）

dbf 字段描述

#### `DbfReader`（class）

DBF 属性表解析：字段描述 + 记录值，编码支持 .cpg 声明、UTF-8 探测与 GBK 回退

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Object>>` | `read(byte[] dbf, Charset charset)` | 读取全部记录（含已删除行，保持与 shp 记录行号对齐） |
| `List<DbfField>` | `readFields(byte[] dbf, Charset charset)` | 只读字段结构（零记录的表也能拿到完整字段定义） |
| `Charset` | `resolveCharset(byte[] dbf, byte[] cpg, String requested)` | 解析属性表编码：显式指定 > .cpg 声明 > GBK/UTF-8 严格探测 |

#### `DbfWriter`（class）

DBF 属性表写入（dBase III，UTF-8 + .cpg）。

#### `Field`（class）

单个字段定义

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getSourceName()` | 原始字段名（源数据里的名字，可能是中文） |
| `String` | `getDbfName()` | 写入 DBF 的字段名（ASCII，≤10 字节） |
| `char` | `getType()` | DBF 类型字符：C/N/D/L |
| `int` | `getLength()` |  |
| `int` | `getDecimals()` |  |

#### `Output`（class）

写出结果

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Path` | `getShp()` |  |
| `Path` | `getShx()` |  |
| `Path` | `getDbf()` |  |
| `Path` | `getPrj()` |  |
| `Path` | `getCpg()` |  |
| `int` | `getFeatureCount()` |  |
| `int` | `getShapeType()` | SHP shapeType（1 点 / 3 线 / 5 面 / 8 多点） |
| `String>` | `getFieldNameMapping()` | 原字段名 → DBF 字段名（两者不同时前端需要提示） |
| `List<String>` | `getWarnings()` |  |
| `List<Path>` | `files()` | 全部产出文件（按 zip 内顺序） |
| `Path` | `zip(Path zipFile)` | 打包成 zip（Shapefile 是多个文件，导出必须打包） |
| `Output` | `write(Path dir, String baseName, List<VectorFeature> features, Integer srid)` | 写出 Shapefile 全部文件到目录。 |

#### `Result`（class）

写出结果

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `List<Field>` | `getFields()` |  |
| `int` | `getRecordCount()` |  |
| `long` | `getBytes()` |  |
| `List<String>` | `getWarnings()` | 告警码（如 DBF_FIELD_TRUNCATED） |
| `String>` | `getNameMapping()` | 原字段名 → 导出字段名；两者不同时才需要提示用户 |
| `Result` | `write(Path file, List<VectorFeature> features)` | 写 DBF 文件。 |
| `Result` | `write(Path file, List<VectorFeature> features, List<Field> fields)` | 按调用方给定的字段结构写 DBF（零记录也保留字段定义，供要素类建表用）。 |
| `byte[]` | `cpgBytes()` | .cpg 内容：显式声明 UTF-8，ArcGIS 依此解码中文 |
| `String` | `asciiName(String source, int index, Set<String> used)` | 字段名 ASCII 化：保留 ASCII 字母/数字/下划线，其余丢弃；丢光用 F； |

#### `ShapefileBundle`（class）

zip 内一份 shp 及其配套文件（任意层级）

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getName()` |  |
| `void` | `setName(String name)` |  |
| `byte[]` | `getShp()` |  |
| `void` | `setShp(byte[] shp)` |  |
| `byte[]` | `getShx()` |  |
| `void` | `setShx(byte[] shx)` |  |
| `byte[]` | `getDbf()` |  |
| `void` | `setDbf(byte[] dbf)` |  |
| `byte[]` | `getPrj()` |  |
| `void` | `setPrj(byte[] prj)` |  |
| `byte[]` | `getCpg()` |  |
| `void` | `setCpg(byte[] cpg)` |  |

#### `ShapeGeometryBuilder`（class）

SHP 记录 → GeoJSON 几何：面按环方向组装外环与洞，线按段合并为单/多线

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `ObjectNode` | `build(ShpReader.ShpRecord record, ObjectMapper mapper, List<String> warnings)` | 构建单条记录的几何 |
| `double` | `signedArea(double[][] ring)` | 环有向面积（正值逆时针） |
| `boolean` | `contains(double[][] ring, double[] point)` | 射线法判断点是否在环内 |

#### `ShpContent`（class）

shp 文件内容

#### `ShpReader`（class）

SHP 主文件解析：顺序读取记录，输出点串/环坐标（不含坐标系换算）

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `ShpContent` | `read(byte[] shp)` | 解析 shp 字节 |

#### `ShpRecord`（class）

单条记录：点串或分段（环）坐标

#### `ShpWriter`（class）

Shapefile 写入（纯 Java，不依赖 GDAL）。

#### `ZipScanner`（class）

zip 包扫描：任意层级定位 shp 与配套文件，忽略垃圾目录，拦截路径穿越与压缩炸弹

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `List<ShapefileBundle>` | `scan(Path zipFile, String entryFilter)` | 扫描 zip 中的全部 shp 组 |
| `String` | `normalizeName(String raw)` | 归一化条目路径并拦截穿越 |

### `com.crhcss.gis.datasource.sql`

#### `AbstractSqlWorkspaceFactoryProvider`（class）

数据库数据源提供者骨架：纯 SQL 实现，没有本地依赖，探测恒可用；连接是否可用在打开工作区时才知道。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `IWorkspaceFactory` | `createFactory(GisContext context)` |  |

#### `ISqlCatalog`（interface）

空间表目录：每种数据库一个实现，从系统视图读出表清单与表结构。

#### `ISqlDialect`（interface）

空间 SQL 方言：几何进出库的写法、空间谓词、分页与建表，每种数据库一个实现。

#### `JdbcArgsBinder`（class）

JDBC 参数绑定适配器：宿主实现 IWorkspaceSql 时统一用它绑定 List 参数。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `void` | `bind(PreparedStatement statement, List<?> args)` | 按参数列表顺序从 1 开始绑定；null 参数按 setObject(index, null) 处理。 |
| `void` | `bind(PreparedStatement statement, List<?> args, Boolean oracle)` | 同一份重载，但由宿主直接给出是否 Oracle，省去每批一次的元数据探测。 |
| `void` | `bindOne(PreparedStatement statement, int parameterIndex, Object value)` | 绑定单个参数；Oracle 判断按当前连接的产品名实时完成。 |
| `boolean` | `isOracle(PreparedStatement statement)` | 判断当前连接是否 Oracle（产品名包含 oracle，大小写不敏感）。 |

#### `SqlBuilder`（class）

参数化 SQL 拼装：文本与按位置绑定的参数同步追加，占位符顺序与参数顺序天然一致。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `SqlBuilder` | `append(String fragment)` |  |
| `SqlBuilder` | `appendParameter(String fragment, Object arg)` | 追加含一个占位符的片段及其参数（参数可为 null） |
| `SqlBuilder` | `appendArgs(List<Object> values)` |  |
| `SqlBuilder` | `wrapRownumPaging(int offset, int limit)` | Oracle 11g 分页：以当前语句为内核做 ROWNUM 三层包裹，替代 12c 的 OFFSET/FETCH。 |
| `String` | `wrapRownum(String inner, int offset, int limit)` | ROWNUM 分页包裹的统一实现，两条 Oracle 链路共用： |
| `String` | `sql()` |  |
| `List<Object>` | `args()` |  |
| `String` | `toString()` |  |

#### `SqlFeatureClass`（class）

数据库要素类：过滤、计数、排序、分页都下推成 SQL，几何经 WKB / WKT 进出库。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `SqlTableMetadata` | `getMetadata()` | 库内地理处理（下推）需要表的原生信息 |
| `String` | `getName()` |  |
| `IWorkspace` | `getWorkspace()` |  |
| `Fields` | `getFields()` |  |
| `GeometryType` | `getShapeType()` |  |
| `String` | `getShapeFieldName()` |  |
| `String` | `getOIDFieldName()` |  |
| `ISpatialReference` | `getSpatialReference()` |  |
| `IEnvelope` | `getExtent()` |  |
| `long` | `featureCount(IQueryFilter filter)` |  |
| `IFeatureCursor` | `search(IQueryFilter filter)` |  |
| `IFeatureBuffer` | `createFeatureBuffer()` |  |
| `IFeatureInsertCursor` | `insert()` |  |
| `IFeatureUpdateCursor` | `update()` | 更新已打开的空间表。建表前缀只约束算子结果，不约束对已有图层的编辑。 |

#### `SqlTableMetadata`（record）

空间表结构：字段（含几何与可选 OID）加上只在 SQL 里用得到的原生信息。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `int` | `shapeIndex()` |  |
| `int` | `oidIndex()` |  |
| `Field` | `shapeField()` |  |
| `GeometryDef` | `geometryDef()` |  |

#### `SqlTypes`（class）

各数据库目录共用的类型对照：数值精度 → 整型 / 浮点，几何类型名 → 几何类型，库内坐标系 → 空间参考。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `FieldType` | `numeric(Integer precision, Integer scale)` | 定点数：无小数位且位数放得下的归整型，其余按双精度 |
| `boolean` | `isIntegral(FieldType type)` |  |
| `GeometryType` | `geometryType(String typeName)` | 兼容 MULTIPOLYGON、ST_POLYGON、POINTM 等写法；无法归类的按几何包 |
| `Integer` | `intOrNull(Object value)` |  |
| `String` | `textOrNull(Object value)` |  |

#### `SqlValues`（class）

JDBC 取值规整：先把驱动特有类型（LOB、时间戳、布尔）转成通用 Java 值，再交 FieldValues 按字段类型规整。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Object` | `column(Map<String, Object> row, String label)` | 结果行取值，列名大小写不敏感（PostgreSQL 小写、Oracle 大写） |
| `Object` | `read(Field field, Object raw)` |  |
| `byte[]` | `bytes(Object raw)` | LOB 读成内存值；调用方须在连接释放前完成，或由执行器预先物化 |
| `String` | `text(Object raw)` |  |

#### `SqlWhereRenderer`（class）

过滤语法树 → 参数化 WHERE 片段；列引用由调用方按实际列名解析并加引号，取值一律进参数。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `void` | `appendAnd(SqlBuilder sql, FilterNode node, Function<String, String> columnRef)` | 追加 AND () |

#### `SqlWorkspace`（class）

数据库要素工作区：表结构每次打开时从系统视图读取，不做缓存，表结构变更即时可见。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `ISqlDialect` | `dialect()` | 方言按库主版本派生（Oracle 11g 分页差异）；显式配置时派生结果与配置方言相同 |
| `String` | `getProviderId()` |  |
| `WorkspaceType` | `getType()` |  |
| `IPropertySet` | `getConnectionProperties()` |  |
| `List<String>` | `getFeatureClassNames()` |  |
| `IFeatureClass` | `openFeatureClass(String name)` |  |
| `boolean` | `nameExists(String name)` |  |
| `IFeatureClass` | `createFeatureClass(String name, Fields fields)` |  |
| `FieldCheckResult` | `validate(Fields input)` |  |
| `SqlTableMetadata` | `describe(TableName table)` |  |
| `IWorkspaceSql` | `executor()` |  |
| `void` | `startEditing()` |  |
| `void` | `stopEditing(boolean saveEdits)` |  |
| `boolean` | `isBeingEdited()` |  |
| `void` | `ensureWritable(String featureClassName)` | 供同库转换等策略在建表前校验写入前缀 |
| `String` | `qualifyFeatureClass(String featureClassName)` |  |
| `IGeometryFactory` | `geometryFactory()` |  |

#### `SqlWorkspaceFactory`（class）

数据库工作区工厂：由「目录 + 方言」拼装，新增数据库只需提供这两件实现。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `WorkspaceType` | `getWorkspaceType()` |  |
| `String` | `getWorkspaceDescription()` |  |
| `boolean` | `isWorkspace(IPropertySet connection)` |  |
| `IWorkspace` | `open(IPropertySet connection)` |  |
| `IWorkspace` | `create(IPropertySet connection)` |  |

#### `TableName`（record）

数据库表名：要素类名可写 schema.table，省略 schema 时取工作区默认 schema。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `TableName` | `parse(String featureClassName, String defaultSchema)` |  |
| `TableName` | `withSchema(String actualSchema)` |  |
| `TableName` | `withTable(String actualTable)` |  |
| `String` | `qualified()` | 带 schema 的全名（不加引号），用作要素类名与日志 |

### `com.crhcss.gis.datasource.support`

#### `AbstractDirectoryWorkspace`（class）

目录型要素工作区骨架：同一工作区实例内同名要素类只打开一次，插入后再次打开能看到新数据。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Path` | `getDirectory()` |  |
| `String` | `getProviderId()` |  |
| `WorkspaceType` | `getType()` |  |
| `IPropertySet` | `getConnectionProperties()` |  |
| `List<String>` | `getFeatureClassNames()` |  |
| `IFeatureClass` | `openFeatureClass(String name)` |  |
| `IFeatureClass` | `createFeatureClass(String name, Fields fields)` |  |

#### `AbstractDirectoryWorkspaceFactory`（class）

目录型工作区工厂（ArcGIS: ShapefileWorkspaceFactory 的模式）：目录是工作区，目录下每个数据文件是一个要素类。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `WorkspaceType` | `getWorkspaceType()` |  |
| `boolean` | `acceptsPath(Path path)` |  |
| `boolean` | `isWorkspace(IPropertySet connection)` |  |
| `IWorkspace` | `open(IPropertySet connection)` |  |
| `IWorkspace` | `create(IPropertySet connection)` |  |

#### `AbstractTableFeatureClass`（class）

基于 FeatureTable 的要素类骨架：子类只负责整表读入与整表写回。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getName()` |  |
| `IWorkspace` | `getWorkspace()` |  |
| `Fields` | `getFields()` |  |
| `GeometryType` | `getShapeType()` |  |
| `String` | `getShapeFieldName()` |  |
| `String` | `getOIDFieldName()` |  |
| `ISpatialReference` | `getSpatialReference()` |  |
| `IEnvelope` | `getExtent()` |  |
| `long` | `featureCount(IQueryFilter filter)` |  |
| `IFeatureCursor` | `search(IQueryFilter filter)` |  |
| `IFeatureBuffer` | `createFeatureBuffer()` |  |
| `IFeatureInsertCursor` | `insert()` |  |
| `IFeatureUpdateCursor` | `update()` |  |

#### `DirectoryDatasets`（class）

目录型工作区的文件命名规则：要素类名即去扩展名的文件名，大小写不敏感。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `List<String>` | `list(Path directory, List<String> extensions)` |  |
| `Optional<Path>` | `find(Path directory, String name, List<String> extensions)` | 按扩展名顺序找第一个存在的数据文件 |
| `void` | `requireValidName(String name)` |  |
| `Path` | `pathOf(IPropertySet connection)` |  |
| `boolean` | `hasExtension(Path file, List<String> extensions)` |  |
| `String` | `baseName(Path file)` |  |

#### `FeatureQuery`（class）

内存求值查询：属性条件 → 空间关系 → 排序 → 分页 → 字段裁剪与输出投影。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `long` | `count(FeatureTable table, IQueryFilter filter)` | 分页参数不参与计数 |
| `ListFeatureCursor` | `search(FeatureTable table, IQueryFilter filter)` |  |

#### `FeatureTable`（class）

内存要素表：纯 Java 数据源（内存、GeoJSON、Shapefile）共用的行存储。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Fields` | `getFields()` |  |
| `int` | `getOidIndex()` |  |
| `int` | `getShapeIndex()` |  |
| `GeometryType` | `getShapeType()` |  |
| `ISpatialReference` | `getSpatialReference()` |  |
| `long` | `append(Object[] values)` | 追加一行并分配 OID。调用方须已完成值规整与几何校验。 |
| `void` | `replace(long oid, Object[] values)` | 按 OID 替换一行；不存在时 404。OID 槽以参数为准，避免缓冲覆盖标识 |
| `boolean` | `isLogicallyDeleted(Object[] row)` | 没有逻辑删除字段时恒为 false |
| `int` | `getLogicalDeleteIndex()` |  |
| `void` | `restoreFrom(FeatureTable snapshot)` | 用快照覆盖当前行。编辑会话放弃时调用，游标仍持有同一张表 |
| `List<Object[]>` | `snapshot()` | 当前全部行的快照；行数组本身不得被修改 |
| `FeatureTable` | `copy()` | 独立副本：缓存命中时返回副本，避免调用方改行污染缓存 |
| `int` | `size()` |  |
| `boolean` | `accepts(GeometryType shapeType)` | 几何类型兼容：点可入多点要素类，几何包要素类收任意几何 |
| `String` | `uniqueName(String base, List<String> existing)` | 生成不与已有字段重名的字段名：base、base_1、base_2… |

#### `FieldNameChecker`（class）

属性字段名规则（DBF、FileGDB 等）：字母开头、限长的 ASCII 字母数字下划线，大小写不敏感不重名。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `void` | `requireValid(Fields fields, String formatName)` | 新建要素类时严格校验，不自动改名 |
| `FieldCheckResult` | `validate(Fields input)` |  |

#### `FieldValues`（class）

字段值规整：各数据源读出的原始值（DBF 文本数字、JSON 数字）统一成字段类型对应的 Java 类型。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Object` | `coerce(Field field, Object value)` |  |

#### `InsertRules`（class）

各数据源插入游标共用的写入规则：缓冲结构校验、几何类型兼容、入库前投影到要素类坐标系（AO 语义）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `void` | `requireSameSchema(Fields expected, Fields actual)` | 外来缓冲也接受，只要字段名与顺序一致 |
| `boolean` | `accepts(GeometryType classType, GeometryType shapeType)` | 点可入多点要素类，几何包要素类收任意几何 |
| `IGeometry` | `alignShape(IGeometry shape, GeometryDef classDef)` |  |

#### `ListFeatureCursor`（class）

遍历已求值结果的游标。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `IFeature` | `nextFeature()` |  |
| `Fields` | `getFields()` |  |
| `void` | `close()` |  |

#### `QueryOutput`（record）

查询输出形态：按 subFields 裁剪字段（OID 与几何始终保留），按输出坐标系投影几何。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `QueryOutput` | `of(Fields source, ISpatialReference sourceReference, IQueryFilter filter)` |  |
| `boolean` | `includes(int sourceIndex)` | 是否选中了数据源第 sourceIndex 个字段 |
| `SimpleFeature` | `toFeature(Object[] row)` |  |

#### `SimpleFeature`（class）

基于值数组的只读要素。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Object` | `getOID()` |  |
| `IGeometry` | `getShape()` |  |
| `Fields` | `getFields()` |  |
| `Object` | `getValue(int index)` |  |
| `Object` | `getValue(String fieldName)` |  |
| `Object>` | `getAttributes()` |  |

#### `SimpleFeatureBuffer`（class）

基于值数组的要素缓冲：赋值时即按字段类型规整，非法值在 setValue 处就报错而不是落盘时。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Fields` | `getFields()` |  |
| `IGeometry` | `getShape()` |  |
| `void` | `setShape(IGeometry shape)` |  |
| `Object` | `getValue(int index)` |  |
| `void` | `setValue(int index, Object value)` |  |
| `void` | `setValue(String fieldName, Object value)` |  |

#### `TableInsertCursor`（class）

内存表插入游标：插入即入表（同进程随即可查），flush 时交给数据源整表落盘。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Object` | `insertFeature(IFeatureBuffer buffer)` |  |
| `void` | `flush()` |  |
| `void` | `close()` |  |

#### `TableUpdateCursor`（class）

内存表更新游标：改行即可见，flush 时整表落盘。删除只把 is_deleted 置 1。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `void` | `updateFeature(Object oid, IFeatureBuffer buffer)` |  |
| `void` | `deleteFeature(Object oid)` |  |
| `void` | `flush()` |  |
| `void` | `close()` |  |

### `com.crhcss.gis.geometry`

#### `GeodeticCalculator`（class）

经纬度（十进制度）下的测地面积 / 长度：按 WGS84 等面积球求解，与 PostGIS ST_Area(geography) 差异 &lt; 0.1%。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `double` | `ringArea(double[] lonLat)` | 单环球面面积（平方米）：\|Σ (λ2-λ1)(2 + sinφ1 + sinφ2)\| · R² / 2，首尾自动闭合。 |
| `double` | `segmentLength(double lon1, double lat1, double lon2, double lat2)` | 两点大圆距离（米，haversine） |

#### `GeometryEnvironment`（class）

几何环境（ArcGIS: GeometryEnvironment / IGeometryFactory3）：创建、解析、导出几何，并把 JTS 结果包装为对应几何类型。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `IGeometry` | `createFromWkt(String wkt, ISpatialReference spatialReference)` |  |
| `IGeometry` | `createFromWkb(byte[] wkb, ISpatialReference spatialReference)` |  |
| `IGeometry` | `createFromGeoJson(String geometryJson, ISpatialReference spatialReference)` |  |
| `IPoint` | `createPoint(double x, double y, ISpatialReference spatialReference)` |  |
| `IPolyline` | `createPolyline(List<double[][]> paths, ISpatialReference spatialReference)` |  |
| `IPolygon` | `createPolygon(List<double[][]> rings, ISpatialReference spatialReference)` | 内外环按嵌套关系自动判定，见 PolygonAssembler |
| `String` | `exportToWkt(IGeometry geometry)` |  |
| `byte[]` | `exportToWkb(IGeometry geometry)` |  |
| `byte[]` | `exportCanonicalWkb(IGeometry geometry)` | JTS normalize 会改原对象，必须先复制 |
| `String` | `exportToGeoJson(IGeometry geometry)` |  |

### `com.crhcss.gis.geometry.jts`

#### `JtsGeometryKernel`（class）

纯 Java 几何内核（JTS），零 native 依赖的默认实现。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Geometry` | `buffer(Geometry geometry, double distance, BufferOptions options)` |  |
| `Geometry` | `snap(Geometry geometry, Geometry reference, double tolerance)` | GeometrySnapper 做顶点捕捉。SnapIfNeededOverlayOp 只是叠加时的鲁棒策略，已由 OverlayNGRobust 覆盖 |
| `Geometry` | `offsetCurve(Geometry geometry, double distance)` |  |
| `Geometry` | `overlay(Geometry first, Geometry second, Overlay operation)` | 用 OverlayNGRobust：自动在浮点 / 捕捉 / 定精度三种噪声策略间回退，避免经典 overlay 的 TopologyException |
| `Geometry` | `unionAll(Collection<Geometry> geometries)` |  |
| `Geometry` | `makeValid(Geometry geometry)` |  |
| `boolean` | `isSimple(Geometry geometry)` |  |
| `boolean` | `relate(Geometry first, Geometry second, SpatialRelation relation)` |  |
| `boolean` | `relate(Geometry first, Geometry second, String de9imPattern)` |  |
| `String` | `relateMatrix(Geometry first, Geometry second)` |  |
| `double` | `distance(Geometry first, Geometry second)` |  |

#### `JtsGeometryKernelProvider`（class）

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `IGeometryKernel` | `createKernel()` |  |

### `com.crhcss.gis.geoprocessing`

#### `GeoProcessor`（class）

地理处理器（ArcGIS: GeoProcessor）：按优先级选择工具提供者（同库下推优先，内存兜底）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `OpResult` | `execute(SpatialOpRequest request, ITrackCancel cancel)` |  |
| `GPMessages` | `validate(SpatialOpRequest request)` |  |
| `List<SpatialOperator>` | `listTools(FeatureClassName input)` |  |
| `GPEnvironment` | `getEnvironment()` |  |

#### `GPExecutionContext`（record）

一次地理处理执行的共享依赖。

#### `IGPTool`（interface）

单个空间算子工具（ArcGIS: IGPTool）。

#### `InMemoryToolProvider`（class）

内存地理处理兜底：任意可打开的输入都能跑；优先级最低，仅在没有库内下推认领时使用。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `int` | `getPriority()` |  |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `boolean` | `canExecute(SpatialOpRequest request, GPExecutionContext context)` |  |
| `IGPTool` | `createTool(SpatialOperator operator, GPExecutionContext context)` |  |
| `List<SpatialOperator>` | `listTools(FeatureClassName input, GPExecutionContext context)` |  |

### `com.crhcss.gis.geoprocessing.pushdown`

#### `OracleSdeToolProvider`（class）

Oracle ArcSDE 库内下推工具提供者。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |

#### `PostgisToolProvider`（class）

PostGIS 库内下推工具提供者。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |

### `com.crhcss.gis.graphic`

#### `DefaultGraphicImportEngine`（class）

IGraphicImportEngine 的实现：委托 GraphicImportParser，并把能力层内部异常

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `GisGraphicImportResult` | `parse(GisGraphicImportParam param)` |  |

#### `GraphicImportParser`（class）

图形导入解析入口：格式分发、坐标系归一、要素合并与结果元信息组装。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `GisGraphicImportResult` | `parse(GisGraphicImportParam param)` | 解析上传内容 |
| `boolean` | `add(String code)` |  |

#### `GraphicParseException`（class）

图形解析异常：纯 Java 业务码，由上层（service/controller）转换为统一响应。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `int` | `getCode()` |  |
| `GraphicParseException` | `badRequest(String message)` | 参数/结构错误 |
| `GraphicParseException` | `tooLarge(String message)` | 文件过大 |
| `GraphicParseException` | `unsupported(String message)` | 格式不支持 |
| `GraphicParseException` | `crs(String message)` | 坐标系无法确定或无法转换 |

#### `TextGraphicParser`（class）

坐标文本解析：GeoJSON 内容、多段 WKT、lon,lat 坐标行，口径与前端坐标模板一致。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `GeoJsonSupport.Parsed` | `parse(byte[] content, ObjectMapper mapper)` | 解析文本字节 |

### `com.crhcss.gis.model`

#### `FilterConditionNode`（class）

过滤表达式叶子节点：单个属性条件（SpatialCondition）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `SpatialCondition` | `getCondition()` |  |
| `boolean` | `matches(Function<String, Object> valueOf)` |  |
| `Set<String>` | `columns()` |  |

#### `FilterExpressionParser`（class）

过滤表达式解析器（ArcGIS: IQueryFilter.WhereClause 的子集）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `FilterNode` | `parse(String expression)` | 解析布尔表达式的语法树。 |
| `List<SpatialCondition>` | `parseConditions(String expression)` | 解析为简单条件列表（仅纯 AND 叶子链；兼容旧调用方）。 |

#### `FilterLogicalNode`（class）

过滤表达式逻辑节点：AND / OR / NOT。

#### `FilterNode`（interface）

过滤表达式语法树节点（方言无关，ArcGIS: IQueryFilter.WhereClause 的等价承载）。

#### `FilterSql`（class）

过滤语法树 → 参数化 SQL 片段（PostGIS / Oracle 共用：都用 ? 占位）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `void` | `appendTo(StringBuilder sql, List<Object> args, FilterNode node, String tableAlias)` | 追加条件（以 AND 起头；调用方的 SQL 必须已有 WHERE 1 = 1 或空间关系）。 |
| `String` | `render(FilterNode node, String tableAlias, List<Object> args)` | 渲染表达式体（不含 WHERE / AND 关键字） |

#### `GisException`（class）

GIS 能力层业务异常（跨模块契约）：携带可直接透出给前端的业务码与中文原因。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `int` | `getCode()` |  |
| `GisException` | `badRequest(String message)` | 参数/结构错误 |
| `GisException` | `forbidden(String message)` | 无权访问（非本人资源） |
| `GisException` | `notFound(String message)` | 资源不存在 |
| `GisException` | `conflict(String message)` | 状态冲突 |
| `GisException` | `tooLarge(String message)` | 文件过大 |
| `GisException` | `unsupported(String message)` | 格式不支持 |
| `GisException` | `crs(String message)` | 坐标系无法确定或无法转换 |
| `GisException` | `unsupportedOperation(String message)` | 能力或数据形态不支持（混几何类型、GDAL 版本不足等） |
| `GisException` | `tooManyRequests(String message)` | 同一数据源上的统计许可已满 |
| `GisException` | `capabilityMissing(String message)` | 能力未启用 |

#### `ISpatialReference`（interface）

空间参考只读契约（ArcGIS: ISpatialReference）。

#### `Mode`（enum）

结果承载模式

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Mode` | `getMode()` |  |
| `OutputSink` | `setMode(Mode v)` |  |
| `String` | `getTableName()` |  |
| `OutputSink` | `setTableName(String v)` |  |
| `VectorFormat` | `getFormat()` |  |
| `OutputSink` | `setFormat(VectorFormat v)` |  |
| `String` | `getTargetPath()` |  |
| `OutputSink` | `setTargetPath(String v)` |  |
| `int` | `getTargetSrid()` |  |
| `OutputSink` | `setTargetSrid(int v)` |  |
| `boolean` | `isTable()` | 是否落表 |
| `boolean` | `isFile()` | 是否落文件 |
| `boolean` | `isPreview()` | 是否只做预览 |

#### `Op`（enum）

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `FilterLogicalNode` | `and(List<FilterNode> nodes)` |  |
| `FilterLogicalNode` | `or(List<FilterNode> nodes)` |  |
| `FilterLogicalNode` | `not(FilterNode node)` |  |
| `Op` | `getOp()` |  |
| `List<FilterNode>` | `getChildren()` |  |
| `boolean` | `matches(Function<String, Object> valueOf)` |  |
| `Set<String>` | `columns()` |  |

#### `Op`（enum）

支持的操作符（SQL 片段固定，不接受外部传入）

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `sql()` |  |
| `SpatialCondition` | `of(String column, Op op, Object value)` |  |
| `String` | `getColumn()` |  |
| `Op` | `getOp()` |  |
| `List<Object>` | `getValues()` |  |
| `String` | `placeholderSegment()` | 占位符段：等值/比较 1 个，BETWEEN 2 个，IN 按值个数展开，IS NULL 系列无参数 |
| `boolean` | `matches(Object actual)` | 内存匹配（无 SQL 引擎的引擎用，如 FileGDB / SHP / GeoJSON）。 |
| `boolean` | `likeMatches(String text, String pattern)` | SQL LIKE → 正则匹配（转义符固定 !，与 gis 侧条件构建器的取值口径一致）。 |

#### `OutputSink`（class）

算子结果承载方式（跨模块契约）。

#### `SpatialCondition`（class）

单个属性过滤条件（方言无关）。

#### `SpatialCrs`（class）

项目共用的坐标系编码与椭球参数。判定地理坐标系、缺省地图 CRS、经纬度转米都读这里。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `int` | `normalize(int srid)` | 历史 Web 墨卡托编码归一，其余原样返回。 |
| `boolean` | `isGeographic(int srid)` | 是否地理坐标系（坐标单位是度）。 |
| `SpheroidSpec` | `spheroidOf(int srid)` | 地理坐标系的椭球。未知编码 422。 |

#### `SpatialEngineType`（enum）

空间数据引擎类型（决定空间查询走哪种方言）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getCode()` |  |
| `boolean` | `isServerQueryable()` | 是否支持服务端空间查询（FileGDB 等文件型引擎为 false） |
| `SpatialEngineType` | `fromCode(String code)` | 按引擎码查找。无法识别时返回 null。 |
| `SpatialEngineType` | `fromProductName(String product)` | JDBC 产品名到引擎。无法识别时返回 null，不把未知库当成 PostGIS。 |

#### `SpatialJobStatus`（enum）

空间算子作业状态码（与 GIS_SPATIAL_JOB.STATUS_CODE 同源，跨模块契约）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `int` | `getCode()` |  |
| `String` | `getLabel()` |  |
| `String` | `labelOf(Integer code)` | 状态码 → 中文标签；未知码原样标注（历史数据兜底，不抛错） |
| `boolean` | `isFinished(Integer code)` | 作业是否已结束（成功/失败/取消/过期——取消与过期同样不可再变更） |

#### `SpatialOperand`（class）

二元算子的操作数（跨模块契约）。

#### `SpatialReferenceInfo`（class）

空间参考信息（跨模块契约），对应 ArcGIS ISpatialReference。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `int` | `getFactoryCode()` |  |
| `SpatialReferenceInfo` | `setFactoryCode(int v)` |  |
| `String` | `getName()` |  |
| `SpatialReferenceInfo` | `setName(String v)` |  |
| `boolean` | `isGeographic()` |  |
| `SpatialReferenceInfo` | `setGeographic(boolean v)` |  |
| `boolean` | `isProjected()` |  |
| `SpatialReferenceInfo` | `setProjected(boolean v)` |  |
| `boolean` | `isDefined()` |  |
| `SpatialReferenceInfo` | `setDefined(boolean v)` |  |

#### `SpheroidSpec`（record）

长半轴（米）与扁率倒数。

#### `SqlAndArgs`（class）

生成的 SQL 与参数列表（跨模块值对象）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getSql()` |  |
| `List<Object>` | `getArgs()` |  |
| `Object[]` | `args()` | 最终参数数组（无空间关系场景使用；不填 WKT） |
| `Object[]` | `argsWithWkt(String wkt)` | 填入几何 WKT 后返回最终参数数组（仅带空间关系时使用；填满所有占位 null 位） |
| `Object[]` | `argsWithGeometry(Object geometry)` | 填入几何参数后返回最终参数数组（仅带空间关系时使用；填满所有占位 null 位）。 |

#### `SqlIdentifiers`（class）

SQL 标识符白名单校验（纯函数）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `boolean` | `isSafeIdentifier(String s)` | 字母/下划线开头，允许字母数字下划线与单个点分隔（schema.table） |
| `String` | `requireSafe(String s, String label)` | 校验失败抛 400。 |
| `String` | `qualify(String schema, String table)` | schema 可空；空则不带前缀 |

#### `Type`（enum）

操作数类型

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Type` | `getType()` |  |
| `SpatialOperand` | `setType(Type v)` |  |
| `String` | `getWkt()` |  |
| `SpatialOperand` | `setWkt(String v)` |  |
| `byte[]` | `getWkb()` |  |
| `SpatialOperand` | `setWkb(byte[] v)` |  |
| `int` | `getSrid()` |  |
| `SpatialOperand` | `setSrid(int v)` |  |
| `SqlDataset` | `getLayer()` |  |
| `SpatialOperand` | `setLayer(SqlDataset v)` |  |
| `boolean` | `hasWkt()` | WKT 形态且有内容 |
| `boolean` | `hasWkb()` | WKB 形态且有内容 |
| `boolean` | `hasGeometry()` | 有可绑定的几何（WKT 或 WKB 任一即可） |
| `boolean` | `isLayer()` | 是否图层操作数 |

#### `VectorFormat`（enum）

矢量数据格式（导出/写入侧）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getCode()` | 接口/配置里使用的格式码（小写） |
| `String` | `getLabel()` | 中文/英文展示名（错误提示用） |
| `boolean` | `requiresGdal()` | 是否需要 GDAL 命令行通道（SHP / GeoJSON 由纯 Java 写入，零 native 依赖） |
| `VectorFormat` | `fromCode(String code)` | 解析格式码，兼容常见别名（shp/zip/shapefile、json/geojson、 |

### `com.crhcss.gis.model.conversion`

#### `ConversionResult`（record）

要素类转换结果。

#### `FieldCheckResult`（record）

字段校验结果。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `FieldCheckResult` | `unchanged(Fields fields)` |  |

#### `FieldError`（record）

单个字段的校验问题及修正结果（ArcGIS: IFieldError）。

#### `FieldErrorType`（enum）

字段校验问题类型（ArcGIS: esriFieldNameErrorType）。

#### `IFeatureDataConverter`（interface）

要素数据转换（ArcGIS: IFeatureDataConverter）：任意已注册工作区之间互转，格式即目标工作区的提供者。

#### `IFieldChecker`（interface）

字段校验修正（ArcGIS: IFieldChecker，ValidateWorkspace 即实现者自身）。

#### `InvalidObject`（record）

转换中被跳过的要素（ArcGIS: IInvalidObjectInfo）。

### `com.crhcss.gis.model.datasource`

#### `Crs`（class）

#### `Entry`（class）

#### `GisGraphicImportParam`（class）

图形导入解析参数：上传内容 + 格式与坐标系选项

#### `GisGraphicImportResult`（class）

图形导入解析结果：可直接落图的 GeoJSON + 数量范围与坐标系反馈

#### `IGraphicImportEngine`（interface）

图形导入解析能力（跨模块 SPI）：SHP(zip) / GeoJSON → 统一 GeoJSON（目标坐标系）。

#### `Warning`（class）

### `com.crhcss.gis.model.geodatabase`

#### `EditContract`（class）

要素编辑约定。逻辑删除不删行，查询自动跳过已删除行。

#### `EditSession`（class）

一次编辑提交：工作区支持事务时失败全部回滚，成功后才通知失效钩子。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `void` | `run(IWorkspace workspace, Runnable edits, LayerEditHook hook, String layerId)` |  |

#### `FeatureClassName`（record）

要素类名称（ArcGIS: IFeatureClassName）：工作区连接 + 要素类名，不打开数据即可描述「哪个数据集」。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `providerId()` |  |
| `String` | `toString()` |  |

#### `Field`（record）

字段定义（ArcGIS: IField）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Field` | `of(String name, FieldType type)` |  |
| `Field` | `ofString(String name, int length)` |  |
| `Field` | `ofGeometry(String name, GeometryDef geometryDef)` |  |

#### `Fields`（class）

字段集合（ArcGIS: IFields），不可变；字段名大小写不敏感且不可重复。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Fields` | `of(Field... fields)` |  |
| `int` | `getFieldCount()` |  |
| `Field` | `getField(int index)` |  |
| `int` | `findField(String name)` |  |
| `List<Field>` | `asList()` |  |
| `Field` | `getGeometryField()` |  |
| `Fields` | `with(Field field)` | 追加字段后的新集合 |

#### `FieldType`（enum）

字段类型（ArcGIS: esriFieldType 的常用子集）。

#### `GeometryDef`（record）

几何字段定义（ArcGIS: IGeometryDef）。

#### `IDataset`（interface）

数据集（ArcGIS: IDataset）。

#### `IFeature`（interface）

要素（ArcGIS: IFeature）：只读。

#### `IFeatureBuffer`（interface）

待插入要素的缓冲（ArcGIS: IFeatureBuffer）：插入后可清空重用。

#### `IFeatureClass`（interface）

要素类（ArcGIS: IFeatureClass）。

#### `IFeatureCursor`（interface）

只读要素游标（ArcGIS: IFeatureCursor.NextFeature）；必须关闭以释放文件 / 连接资源。

#### `IFeatureInsertCursor`（interface）

插入游标（ArcGIS: IFeatureCursor.InsertFeature / Flush）。

#### `IFeatureUpdateCursor`（interface）

更新游标（ArcGIS: IFeatureCursor.UpdateFeature / DeleteFeature）。

#### `IFeatureWorkspace`（interface）

要素工作区（ArcGIS: IFeatureWorkspace + IWorkspace2.NameExists）。

#### `IGeoDataset`（interface）

带空间范围的数据集（ArcGIS: IGeoDataset）。

#### `IPropertySet`（interface）

连接属性集（ArcGIS: IPropertySet）：工作区工厂据此认领并打开工作区。

#### `ISpatialConditionBuilder`（interface）

属性条件构建器（跨模块 SPI）：把「方案表单配置 + 运行时表单值」和「固定过滤表达式」

#### `ISQLSyntax`（interface）

空间 SQL 方言（ArcObjects: ISQLSyntax；本层在其上扩展统计 / 明细语句生成，跨模块契约）。

#### `ISQLSyntaxFactory`（interface）

方言解析器（跨模块 SPI）：按「图层数据来源类型 + 数据源连接信息」选出空间查询方言。

#### `IWorkspace`（interface）

工作区（ArcGIS: IWorkspace）。

#### `IWorkspaceEdit`（interface）

编辑会话（ArcGIS: IWorkspaceEdit）。未开启会话时的写入立即生效，无法回滚。

#### `IWorkspaceFactory`（interface）

工作区工厂（ArcGIS: IWorkspaceFactory）：一种数据格式一个工厂，自行认领能打开的连接。

#### `IWorkspaceFactoryRegistry`（interface）

工作区工厂注册表：业务侧打开任意数据源的统一入口。

#### `IWorkspaceSql`（interface）

SQL 执行契约（ArcObjects: IWorkspace.ExecuteSQL 的宿主实现切片；扩展参数化 DML 与结果集查询）。

#### `IWorkspaceSqlResolver`（interface）

数据库连接解析（宿主实现）：工作区连接只携带数据源标识，能力层凭标识向宿主要执行器，自身不建连接。

#### `LayerEditHook`（interface）

要素编辑提交后的失效钩子。默认空实现；运行时由统计缓存实现按图层失效。

#### `SqlDataset`（class）

算子下推要写进 SQL 的物理表。空间几何和空间关系在 ISpatialFilter 上，不放这里。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getTableSchema()` |  |
| `SqlDataset` | `setTableSchema(String tableSchema)` |  |
| `String` | `getTableName()` |  |
| `SqlDataset` | `setTableName(String tableName)` |  |
| `String` | `getGeometryField()` |  |
| `SqlDataset` | `setGeometryField(String geometryField)` |  |
| `int` | `getSrid()` |  |
| `SqlDataset` | `setSrid(int srid)` |  |
| `int` | `getGeometrySrid()` |  |
| `SqlDataset` | `setGeometrySrid(int geometrySrid)` |  |
| `int` | `getAreaSrid()` |  |
| `SqlDataset` | `setAreaSrid(int areaSrid)` |  |
| `FilterNode` | `getFilterNode()` |  |
| `SqlDataset` | `setFilterNode(FilterNode filterNode)` |  |
| `boolean` | `hasConditions()` |  |
| `List<SpatialCondition>` | `getConditions()` |  |
| `SqlDataset` | `setConditions(List<SpatialCondition> conditions)` |  |
| `String` | `qualifiedTable()` |  |

#### `WorkspaceConnection`（class）

工作区连接（ArcGIS: IWorkspaceName + IPropertySet）：不可变的属性集。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `WorkspaceConnection` | `of(Map<String, String> properties)` |  |
| `WorkspaceConnection` | `ofFile(Path path)` |  |
| `WorkspaceConnection` | `ofProvider(String providerId, Path path)` |  |
| `WorkspaceConnection` | `ofMemory(String name)` |  |
| `WorkspaceConnection` | `ofDatabase(String providerId, String dataSource, String schema)` |  |
| `WorkspaceConnection` | `with(String name, String value)` |  |
| `String` | `getProperty(String name)` |  |
| `String>` | `getProperties()` |  |
| `String` | `toString()` |  |

#### `WorkspaceType`（enum）

工作区类别（ArcGIS: esriWorkspaceType）。

### `com.crhcss.gis.model.geodatabase.filter`

#### `IQueryFilter`（interface）

属性查询过滤器（ArcGIS: IQueryFilter + IQueryFilterDefinition）。

#### `ISpatialFilter`（interface）

空间查询过滤器（ArcGIS: ISpatialFilter）。几何坐标系与要素类不同时由数据源负责对齐。

#### `QueryFilter`（class）

属性查询过滤器（ArcGIS: QueryFilter coclass），按 AO 习惯用 setter 组装。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `List<String>` | `getSubFields()` |  |
| `void` | `setSubFields(List<String> subFields)` |  |
| `FilterNode` | `getWhereClause()` |  |
| `void` | `setWhereClause(FilterNode whereClause)` |  |
| `ISpatialReference` | `getOutputSpatialReference()` |  |
| `void` | `setOutputSpatialReference(ISpatialReference outputSpatialReference)` |  |
| `List<SortField>` | `getOrderBy()` |  |
| `void` | `setOrderBy(List<SortField> orderBy)` |  |
| `int` | `getOffset()` |  |
| `void` | `setOffset(int offset)` |  |
| `int` | `getLimit()` |  |
| `void` | `setLimit(int limit)` |  |
| `Long` | `getOidMin()` |  |
| `void` | `setOidMin(Long oidMin)` |  |
| `Long` | `getOidMax()` |  |
| `void` | `setOidMax(Long oidMax)` |  |
| `boolean` | `isDistinct()` |  |
| `void` | `setDistinct(boolean distinct)` |  |

#### `SortField`（record）

排序字段。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `SortField` | `asc(String fieldName)` |  |
| `SortField` | `desc(String fieldName)` |  |

#### `SpatialFilter`（class）

空间查询过滤器（ArcGIS: SpatialFilter coclass）；缓冲查询由调用方先对几何做 buffer 再设入。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `IGeometry` | `getGeometry()` |  |
| `void` | `setGeometry(IGeometry geometry)` |  |
| `SpatialRelation` | `getSpatialRel()` |  |
| `void` | `setSpatialRel(SpatialRelation spatialRel)` |  |
| `String` | `getSpatialRelDescription()` |  |
| `void` | `setSpatialRelDescription(String spatialRelDescription)` |  |
| `SpatialIndexSide` | `getIndexSide()` |  |
| `void` | `setIndexSide(SpatialIndexSide indexSide)` |  |

#### `SpatialIndexSide`（enum）

ST_Intersects 第一个参数落在哪一侧。Oracle SDE 与 SpatiaLite 使用第一个参数上的空间索引。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `SpatialIndexSide` | `fromCode(String code)` |  |
| `String` | `first(String featureClassExpr, String selectingExpr)` | 按索引侧选择放在函数第一位的表达式 |
| `String` | `second(String featureClassExpr, String selectingExpr)` | 按索引侧选择放在函数第二位的表达式 |

### `com.crhcss.gis.model.geometry`

#### `BufferOptions`（record）

缓冲构造参数（ArcGIS: IBufferConstruction 的端点 / 拐角样式）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `boolean` | `isDefault()` |  |
| `boolean` | `usesRoundJoin()` |  |
| `String` | `postgisStyle()` | PostGIS ST_Buffer 第三参数；只由枚举名和整数拼出 |
| `BufferOptions` | `fromParams(Object endCapRaw, Object joinRaw, Object segmentsRaw)` | 三个参数都空时用默认；任一非法值 400 |

#### `EndCap`（enum）

#### `GeometryType`（enum）

几何类型（ArcGIS: esriGeometryType）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `int` | `getDimension()` | 拓扑维度：0 点、1 线、2 面；几何包按成员而定，返回 -1 |

#### `IArea`（interface）

面度量（ArcGIS: IArea）；数值为坐标系单位，测地面积见 IAreaGeodetic。

#### `IAreaGeodetic`（interface）

测地面积（平台扩展，与 IPolycurveGeodetic 同口径）。

#### `ICurve`（interface）

曲线度量（ArcGIS: ICurve）；多部件时起点取首部件、终点取末部件。

#### `IEnvelope`（interface）

轴对齐外接矩形（ArcGIS: IEnvelope）；空矩形的边界值为 NaN。

#### `IGeometry`（interface）

几何对象（ArcGIS: IGeometry / IGeometry2）；不可变，所有运算返回新对象。

#### `IGeometryCollection`（interface）

部件集合（ArcGIS: IGeometryCollection），只读；线的部件是单部件线，几何包的部件是任意几何。

#### `IGeometryFactory`（interface）

几何创建与序列化（ArcGIS: IGeometryFactory3）。

#### `IMultipoint`（interface）

多点（ArcGIS: IMultipoint）。

#### `IPoint`（interface）

二维点（ArcGIS: IPoint）；空点的坐标为 NaN。

#### `IPointCollection`（interface）

顶点集合（ArcGIS: IPointCollection），只读。

#### `IPolycurve`（interface）

多段曲线（ArcGIS: IPolycurve）：线与面共有的加密与抽稀。

#### `IPolycurveGeodetic`（interface）

测地长度（ArcGIS: IPolycurveGeodetic）。

#### `IPolygon`（interface）

面（ArcGIS: IPolygon4），可多部件、带洞。

#### `IPolyline`（interface）

线（ArcGIS: IPolyline），可多部件；部件经 IGeometryCollection 逐个获取。

#### `IProximityOperator`（interface）

邻近度量（ArcGIS: IProximityOperator）；距离为本对象坐标系单位。

#### `IRelationalOperator`（interface）

空间关系判定（ArcGIS: IRelationalOperator）；另一操作数坐标系不同时先投影。

#### `IRing`（interface）

面的环（ArcGIS: IRing），只能经 IPolygon 获取。

#### `ITopologicalOperator`（interface）

拓扑运算（ArcGIS: ITopologicalOperator）；另一操作数坐标系不同时先投影到本对象坐标系。

#### `ITransform2D`（interface）

二维仿射变换（ArcGIS: ITransform2D），返回与本对象同类型的新几何。

#### `Join`（enum）

#### `SpatialRelation`（enum）

空间关系（ArcGIS: esriSpatialRelEnum + OGC Covers / CoveredBy）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `int` | `getCode()` |  |
| `String[]` | `relatePatterns()` | 没有 ST_Covers / ST_CoveredBy 时，ST_Relate 要四条一起 OR。 |
| `SpatialRelation` | `fromCode(int code)` |  |

### `com.crhcss.gis.model.geoprocessing`

#### `CancelTracker`（class）

可跨线程取消的信号（ArcGIS: CancelTracker coclass）：作业线程轮询，请求线程取消。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `boolean` | `isContinue()` |  |
| `void` | `cancel()` |  |

#### `GPEnvironment`（record）

地理处理环境（ArcGIS: GP 环境设置 outputCoordinateSystem / extent / scratchWorkspace）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `GPEnvironment` | `defaults()` |  |

#### `GPInput`（interface）

算子的输入或操作数：一段几何（如前端绘制的范围），或一个数据集（可带过滤）。

#### `GPMessage`（record）

单条消息（ArcGIS: IGPMessage）。

#### `GPMessages`（class）

校验与执行消息集（ArcGIS: IGPMessages）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `GPMessages` | `addError(String description)` |  |
| `GPMessages` | `addWarning(String description)` |  |
| `GPMessages` | `addMessage(String description)` |  |
| `List<GPMessage>` | `getMessages()` |  |
| `GPMessageSeverity` | `getMaxSeverity()` |  |
| `boolean` | `hasErrors()` |  |
| `void` | `throwIfErrors(int code)` | 有错误时抛出，消息拼成一条供前端直接展示。 |

#### `GPMessageSeverity`（enum）

消息级别（ArcGIS: esriGPMessageSeverity），按严重程度升序。

#### `IGeoProcessor`（interface）

地理处理器（ArcGIS: IGeoProcessor）：独立于工作区，按输入输出数据集名称选择执行通道。

#### `ITrackCancel`（interface）

长作业取消信号（ArcGIS: ITrackCancel）：执行方在每个要素 / 分块之间轮询 #isContinue()。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `boolean` | `isContinue()` |  |
| `void` | `cancel()` |  |

#### `OpResult`（record）

算子执行结果（合并了 ArcGIS IGeoProcessorResult 的消息与取消状态）。

#### `SpatialOperator`（enum）

空间算子（地理处理工具名）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `int` | `getCategory()` | 1 统计型 / 2 产出型 / 3 图层级 |
| `int` | `getOperandCount()` | 0 单源 / 1 一元 / 2 二元 |
| `int` | `getWeight()` | 调度权重，数字越大越靠后，图层级最低 |
| `String` | `getLabel()` | 中文展示名（错误提示与前端下拉用） |
| `String` | `getArcgisName()` | 对应的 ArcGIS 工具名（降低 ArcGIS 用户的学习成本，前端 tooltip 可直接展示） |
| `boolean` | `isStat()` | 统计型：同步返回，不看输出数据集 |
| `boolean` | `isProduce()` | 产出型：几何结果写入输出数据集或作为预览返回 |
| `boolean` | `isLayerLevel()` | 图层级：整表批量，必须异步 |
| `boolean` | `isBinary()` | 二元算子：必须提供操作数 |
| `boolean` | `producesGeometry()` | 结果需要几何列（统计型与 SPATIAL_JOIN 之外都产出几何） |
| `SpatialOperator` | `fromCode(String code)` | 解析算子码（大小写不敏感，允许首尾空白）。 |

#### `SpatialOpRequest`（class）

一次算子请求（ArcGIS: 工具参数集），按 AO 习惯用 setter 组装。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `SpatialOperator` | `getOperator()` |  |
| `void` | `setOperator(SpatialOperator operator)` |  |
| `GPInput` | `getInput()` |  |
| `void` | `setInput(GPInput input)` |  |
| `GPInput` | `getOperand()` | 二元算子的操作数；一元算子为 null |
| `void` | `setOperand(GPInput operand)` |  |
| `Object>` | `getParams()` |  |
| `void` | `setParam(String key, Object value)` |  |
| `FeatureClassName` | `getOutput()` |  |
| `void` | `setOutput(FeatureClassName output)` |  |
| `boolean` | `isPreview()` |  |
| `int` | `getPreviewLimit()` |  |
| `void` | `setPreviewLimit(int previewLimit)` |  |

### `com.crhcss.gis.model.network`

#### `INetworkDataset`（interface）

路网数据集（ArcObjects: INetworkDataset）。只记录边表和 pgRouting 顶点表名，不装边。

#### `INetworkSolver`（interface）

网络求解器。同步方法固定拒绝，计算只在作业线程调用 #execute。

#### `INetworkSolverRegistry`（interface）

按通道选择网络求解器。没有匹配提供者时 422，不改用内存最短路径。

#### `NetworkChannel`（class）

网络通道。文件和 Oracle 没有 pgRouting 提供者，注册表统一 422。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `NetworkChannel` | `ofEngine(String engine, boolean file)` |  |
| `String` | `providerId()` |  |
| `boolean` | `isFile()` |  |

#### `NetworkDataset`（class）

INetworkDataset 的值对象。顶点表名由边表推导，不另起一套表名。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getEdgeTable()` |  |
| `String` | `getVerticesTable()` |  |

#### `NetworkLimits`（class）

网络分析的固定口径。OD 上限和同步拒绝文案集中在这里。

#### `NetworkOperation`（enum）

网络操作。不放进矢量算子枚举，避免文件和 Oracle 通道被迫实现 pgRouting。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getLabel()` |  |
| `boolean` | `isNetworkCode(String code)` |  |
| `NetworkOperation` | `fromCode(String code)` |  |

#### `NetworkOutcome`（class）

一次网络作业的产出。拓扑不返回边；路径和矩阵只给出结果表名。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `outputTable()` | 可被作业清理 drop 的 tmp_sp_ 表；拓扑结果为 null，避免清掉顶点表 |
| `String` | `message()` |  |
| `String` | `providerId()` |  |

#### `NetworkRequest`（class）

一次网络请求。图查询由求解器按字段名生成，调用方不能传入任意 SQL。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `void` | `validate()` |  |
| `String` | `idField()` |  |
| `String` | `geomField()` |  |
| `NetworkOperation` | `getOperation()` |  |
| `void` | `setOperation(NetworkOperation operation)` |  |
| `String` | `getEdgeTable()` |  |
| `void` | `setEdgeTable(String edgeTable)` |  |
| `void` | `setIdField(String idField)` |  |
| `void` | `setGeomField(String geomField)` |  |
| `String` | `getCostField()` |  |
| `void` | `setCostField(String costField)` |  |
| `Double` | `getTolerance()` |  |
| `void` | `setTolerance(Double tolerance)` |  |
| `Long` | `getStartNode()` |  |
| `void` | `setStartNode(Long startNode)` |  |
| `Long` | `getEndNode()` |  |
| `void` | `setEndNode(Long endNode)` |  |
| `Double` | `getMaxCost()` |  |
| `void` | `setMaxCost(Double maxCost)` |  |
| `List<Long>` | `getStartNodes()` |  |
| `void` | `setStartNodes(List<Long> startNodes)` |  |
| `List<Long>` | `getEndNodes()` |  |
| `void` | `setEndNodes(List<Long> endNodes)` |  |
| `String` | `getOutputName()` |  |
| `void` | `setOutputName(String outputName)` |  |
| `boolean` | `isRewriteEdgeTable()` |  |
| `void` | `setRewriteEdgeTable(boolean rewriteEdgeTable)` |  |
| `boolean` | `isPolygon()` |  |
| `void` | `setPolygon(boolean polygon)` |  |

#### `NetworkSession`（class）

网络作业能碰到的宿主资源。求解器凭数据源标识自己取连接。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `dataSourceId()` |  |

### `com.crhcss.gis.model.raster`

#### `IdwFormula`（class）

反距离权重（幂次 2）。库内 SQL 与 gdal_grid invdist 使用同一公式，本类只锁定数值。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `double` | `value(double x, double y, double[][] samples)` |  |

#### `InterpolationMethod`（enum）

插值算法。本期只做反距离权重，避免未声明的算法被静默换成另一种。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `InterpolationMethod` | `resolve(String name)` | 空白视为 IDW；其他名称 400 |

#### `IRaster`（interface）

栅格数据集（ArcObjects: IRaster）。只暴露名称、网格和波段数，不暴露像元缓冲。

#### `IRasterProcessor`（interface）

栅格处理器（ArcObjects: 栅格地理处理工具）。同步方法固定拒绝，计算只在作业线程调用 #execute。

#### `IRasterProcessorRegistry`（interface）

按通道选择栅格处理器。没有匹配的提供者时 422，不改用另一种算法。

#### `RasterChannel`（class）

栅格通道。编排层只带上引擎码，由注册表选择处理器，不在 service 里分支写 SQL。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `RasterChannel` | `ofEngine(String engine, boolean file)` | 文件图层固定走 GDAL；库图层的引擎码就是提供者标识 |
| `String` | `providerId()` |  |
| `boolean` | `isFile()` |  |

#### `RasterDataset`（class）

IRaster 的值对象。网格来自库内元数据或 gdalinfo，不是整幅读入的结果。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getName()` |  |
| `RasterGrid` | `getGrid()` |  |
| `int` | `getBandCount()` |  |

#### `RasterExpression`（class）

栅格计算表达式白名单。只允许像元 rast、四则运算和四个函数，避免把脚本交给 GDAL 或数据库。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `require(String raw)` |  |
| `String` | `toGdalCalc(String expression)` | 文件通道的像元名是 A，库内仍用 rast |

#### `RasterGrid`（class）

栅格网格元数据。只描述尺寸和地理变换，不携带像元。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `int` | `columns()` |  |
| `int` | `rows()` |  |
| `double` | `originX()` |  |
| `double` | `originY()` |  |
| `double` | `pixelWidth()` |  |
| `double` | `pixelHeight()` |  |
| `int` | `srid()` |  |

#### `RasterLimits`（class）

栅格分析的固定口径。分块大小与同步拒绝文案集中在这里，避免各通道各写一套。

#### `RasterOperation`（enum）

栅格操作。不放进 SpatialOperator：矢量工具链会被迫为每个算子补实现。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getLabel()` | 中文名，作业展示与错误提示用 |
| `boolean` | `isRasterCode(String code)` | 矢量同步/作业入口收到这些码时改走栅格作业，而不是报「未定义算子」 |
| `RasterOperation` | `fromCode(String code)` |  |

#### `RasterOutcome`（class）

一次栅格作业的产出。像元留在库或文件里，这里只带回名称和块进度。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `outputName()` |  |
| `String` | `outputPath()` |  |
| `int` | `tileTotal()` |  |
| `int` | `tileDone()` |  |
| `String` | `providerId()` |  |

#### `RasterOutputs`（class）

栅格结果名。前缀与矢量结果表一致，编排层在入队前就能拒绝写入业务表。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `requireRequested(String requested)` | 空白表示由执行端生成；非空白必须是 tmp_sp_ 标识符 |

#### `RasterProgress`（interface）

作业线程上的块进度。total 是窗口数，done 从 1 累加。

#### `RasterRequest`（class）

一次栅格请求。字段按操作校验，通道差异留在处理器里。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `void` | `validate()` |  |
| `int` | `band()` |  |
| `String` | `geometryField()` |  |
| `String` | `rasterField()` |  |
| `String` | `pointSourceOrSource()` |  |
| `RasterOperation` | `getOperation()` |  |
| `void` | `setOperation(RasterOperation operation)` |  |
| `String` | `getSourceName()` |  |
| `void` | `setSourceName(String sourceName)` |  |
| `void` | `setBand(int band)` |  |
| `List<ReclassRange>` | `getRanges()` |  |
| `void` | `setRanges(List<ReclassRange> ranges)` |  |
| `ReclassTable` | `binarizeTable()` | 大于等于阈值为 1，其余为 0。与重分类共用同一张区间表，避免两个引擎边界不一致 |
| `Double` | `getThreshold()` |  |
| `void` | `setThreshold(Double threshold)` |  |
| `String` | `getExpression()` |  |
| `void` | `setExpression(String expression)` |  |
| `InterpolationMethod` | `getInterpolation()` |  |
| `void` | `setInterpolation(InterpolationMethod interpolation)` |  |
| `void` | `setPointSource(String pointSource)` |  |
| `String` | `getValueField()` |  |
| `void` | `setValueField(String valueField)` |  |
| `void` | `setGeometryField(String geometryField)` |  |
| `void` | `setRasterField(String rasterField)` |  |
| `String` | `getOutputName()` |  |
| `void` | `setOutputName(String outputName)` |  |
| `RasterGrid` | `getGrid()` |  |
| `void` | `setGrid(RasterGrid grid)` |  |
| `int` | `getTilePixels()` |  |
| `void` | `setTilePixels(int tilePixels)` |  |

#### `RasterSession`（class）

一次栅格执行能碰到的宿主资源：库连接标识和工作目录。执行器由通道自己解析。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `dataSourceId()` |  |
| `Path` | `workDirectory()` |  |

#### `RasterTiles`（class）

按像元窗口切块。窗口边对齐、互不重叠，进度用窗口个数而不是整幅读入。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `List<RasterWindow>` | `split(int columns, int rows, int tilePixels)` |  |

#### `RasterWindow`（class）

不重叠的像元窗口，原点在栅格左上角。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `int` | `column()` |  |
| `int` | `row()` |  |
| `int` | `width()` |  |
| `int` | `height()` |  |

#### `ReclassBound`（enum）

重分类区间的开闭。只允许半开区间，避免同一端点被两段同时包含。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `ReclassBound` | `parse(String code)` | 空白按前闭后开，与已有只传 min/max/value 的请求一致 |
| `boolean` | `includesMin()` |  |
| `boolean` | `includesMax()` |  |
| `char` | `left()` |  |
| `char` | `right()` |  |
| `String` | `minOperator()` |  |
| `String` | `maxOperator()` |  |

#### `ReclassRange`（class）

一段重分类区间。上下界都必须给出，类别是一个值。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `double` | `min()` |  |
| `double` | `max()` |  |
| `double` | `value()` |  |
| `ReclassBound` | `bound()` |  |

#### `ReclassTable`（class）

同一张分类表编译成 PostGIS ST_Reclass 参数和 GDAL gdal_calc 表达式。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `ReclassTable` | `of(List<ReclassRange> ranges)` |  |
| `List<ReclassRange>` | `ranges()` |  |
| `String` | `toPostgisArg()` | [min-max):value 或 (min-max]:value，交给 ST_Reclass |
| `String` | `toGdalCalc(String pixel)` | 像元名由通道决定：文件用 A，不把分类表交给外部脚本 |

### `com.crhcss.gis.model.runtime`

#### `GisEnvironment`（interface）

GIS 能力层的业务侧唯一入口：几何、空间参考、数据源、格式转换、地理处理能力与提供者状态。

#### `ProviderStatus`（record）

能力提供者探测结果：供运维接口展示「哪个内核 / 数据源可用、为什么不可用」。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `ProviderStatus` | `available(String providerId, String message)` |  |
| `ProviderStatus` | `unavailable(String providerId, String reason)` |  |

### `com.crhcss.gis.model.srs`

#### `GeoTransformationStep`（record）

一次基准转换的施加方式：哪个转换、按正向还是反向。

#### `ICoordinateFrameTransformation`（interface）

七参数坐标框架转换（ArcGIS: ICoordinateFrameTransformation），旋转按坐标框架约定。

#### `IDatum`（interface）

大地基准（ArcGIS: IDatum）。

#### `IGeographicCoordinateSystem`（interface）

地理坐标系（ArcGIS: IGeographicCoordinateSystem），坐标单位为度。

#### `IGeoTransformation`（interface）

基准转换（ArcGIS: IGeoTransformation），定义在两个地理坐标系之间。

#### `IGeoTransformationOperationSet`（interface）

默认基准转换登记表（ArcGIS: IGeoTransformationOperationSet），IGeometry.project 据此跨基准。

#### `IProjectedCoordinateSystem`（interface）

投影坐标系（ArcGIS: IProjectedCoordinateSystem）。

#### `ISpatialReference`（interface）

空间参考（ArcGIS: ISpatialReference）；具体类型经 instanceof 区分地理 / 投影 / 未知。

#### `ISpatialReferenceFactory`（interface）

空间参考工厂（ArcGIS: ISpatialReferenceFactory3 / SpatialReferenceEnvironment）。

#### `ISpheroid`（interface）

椭球（ArcGIS: ISpheroid）。

#### `IUnknownCoordinateSystem`（interface）

未知坐标系（ArcGIS: UnknownCoordinateSystem）：可做平面运算，不可投影、不可测地度量。

#### `SevenParameters`（record）

布尔沙七参数（坐标框架约定）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `SevenParameters` | `inverse()` | 反向参数（小角度近似下取负即为逆变换） |

### `com.crhcss.gis.network`

#### `NetworkSolverRegistry`（class）

已探测可用的网络求解器。文件和 Oracle 没有提供者时 422。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `INetworkSolver` | `require(NetworkChannel channel)` |  |
| `List<INetworkSolver>` | `create(List<INetworkSolverProvider> providers, GisContext context)` |  |

#### `PostgisNetworkProvider`（class）

pgRouting 提供者。扩展是否安装放到执行时检查，避免没装路由的库让进程起不来。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `int` | `getPriority()` |  |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `INetworkSolver` | `create(GisContext context)` |  |

#### `PostgisNetworkSolver`（class）

PostGIS 上的 pgRouting 求解器。语句在库内执行，Java 不接收边或顶点坐标。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `boolean` | `supports(NetworkChannel channel)` |  |
| `INetworkDataset` | `open(NetworkSession session, String edgeTable)` |  |
| `NetworkOutcome` | `execute(NetworkRequest request, NetworkSession session)` |  |

### `com.crhcss.gis.operator`

#### `ApplySqlRequest`（class）

SQL / SQLite 下推用的算子请求。物理表是 SqlDataset，查询几何留在操作数上。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `SpatialOperator` | `getOperator()` |  |
| `ApplySqlRequest` | `setOperator(SpatialOperator operator)` |  |
| `SqlDataset` | `getSpec()` |  |
| `ApplySqlRequest` | `setSpec(SqlDataset spec)` |  |
| `String` | `getSourceWkt()` |  |
| `ApplySqlRequest` | `setSourceWkt(String sourceWkt)` |  |
| `byte[]` | `getSourceWkb()` |  |
| `ApplySqlRequest` | `setSourceWkb(byte[] sourceWkb)` |  |
| `int` | `getSourceSrid()` |  |
| `ApplySqlRequest` | `setSourceSrid(int sourceSrid)` |  |
| `int` | `getMeterSrid()` |  |
| `ApplySqlRequest` | `setMeterSrid(int meterSrid)` |  |
| `SpatialOperand` | `getOperand()` |  |
| `ApplySqlRequest` | `setOperand(SpatialOperand operand)` |  |
| `Object>` | `getParam()` |  |
| `ApplySqlRequest` | `setParam(Map<String, Object> param)` |  |
| `ApplySqlRequest` | `putParam(String key, Object value)` |  |
| `OutputSink` | `getSink()` |  |
| `ApplySqlRequest` | `setSink(OutputSink sink)` |  |
| `int` | `getLimit()` |  |
| `ApplySqlRequest` | `setLimit(int limit)` |  |
| `SpatialIndexSide` | `getIndexSide()` |  |
| `ApplySqlRequest` | `setIndexSide(SpatialIndexSide indexSide)` |  |
| `boolean` | `hasSourceGeometry()` | 有源几何（WKT 或 WKB，不按图层执行） |
| `boolean` | `hasSourceWkt()` | 有源几何 WKT（不按图层执行） |
| `boolean` | `hasSourceWkb()` | 有源几何 WKB（不按图层执行） |

#### `ApplySqlRequests`（class）

把 AO SpatialOpRequest 组装成 ApplySqlRequest，供 SQL / SQLite 下推生成语句。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `SqlDataset` | `datasetOf(SqlFeatureClass featureClass)` | 已打开的数据库要素类 → 下推用的物理表，不含查询几何。 |

#### `IApplySqlBuilder`（interface）

产出型算子在某类 SQL 引擎上的语句生成器。

#### `Item`（record）

一条聚合项：函数 + 字段

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `alias()` | 结果列别名：sum_area 形态，小写避免 Oracle/PG 大小写差异带来的取值困扰 |
| `List<Item>` | `parse(ApplySqlRequest request)` | 解析请求里的聚合项；未配置返回空列表。 |
| `String` | `selectFragment(List<Item> items, Function<String, String> columnExpr)` | 渲染为 SELECT 追加片段：, SUM(t.COL) AS sum_col。 |

#### `OpParams`（class）

算子参数的取用与校验（纯函数）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `BufferOptions` | `bufferOptions(Map<String, Object> param)` | 未传端点/拐角/分段数时为默认圆头圆角 |
| `double` | `requirePositive(ApplySqlRequest req, String key, String label)` | 必填正数（距离、容差）；缺失或 &lt;=0 抛 400 |
| `double` | `requireNumber(ApplySqlRequest req, String key, String label)` | 必填数值 |
| `int` | `requireSrid(ApplySqlRequest req, String key, String label)` | 必填坐标系 WKID（1..999999，作为 ST_Transform 字面量，必须先校验） |
| `List<String>` | `stringList(ApplySqlRequest req, String key)` | 字符串列表参数（groupBy / resultFields）；缺失返回空列表 |
| `String` | `string(ApplySqlRequest req, String key, String def)` | 字符串参数，带缺省值 |
| `int` | `intParam(ApplySqlRequest req, String key, int defaultValue, int max)` | 可选整数参数（缺失用默认值，超过上限按上限截断）。 |
| `Double` | `optionalPositive(ApplySqlRequest req, String key, String label)` | 可选正数参数；缺失返回 null（表示不限制） |

#### `OracleSdeApplySqlBuilder`（class）

Oracle + ArcSDE 产出型算子的入口。各算子的函数在 operator.oracle 包。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `SpatialEngineType` | `engineType()` |  |
| `boolean` | `supports(SpatialOperator operator)` |  |
| `String` | `unsupportedReason(SpatialOperator operator)` |  |
| `List<SqlAndArgs>` | `buildApply(ApplySqlRequest request, String resultTable, List<String> operandColumns)` |  |
| `SqlAndArgs` | `buildGroupStat(ApplySqlRequest request)` |  |
| `SqlAndArgs` | `buildPreview(ApplySqlRequest request, int limit)` | Oracle 无 ST_AsGeoJSON：预览模式显式拒绝（422）， |
| `SqlAndArgs` | `buildReadSql(SqlDataset table, int outSrid, int limit, int offset)` |  |
| `SqlAndArgs` | `buildSummary(String resultTable, String geometryField, int sourceSrid, int areaSrid)` |  |
| `SqlAndArgs` | `buildColumnsSql(String schema, String table)` |  |

#### `PostgisApplySqlBuilder`（class）

PostGIS 产出型算子的入口。各算子的函数在 operator.postgis 包，这里只保留读表、汇总和分组统计。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `SpatialEngineType` | `engineType()` |  |
| `boolean` | `supports(SpatialOperator operator)` |  |
| `String` | `unsupportedReason(SpatialOperator operator)` |  |
| `List<SqlAndArgs>` | `buildApply(ApplySqlRequest request, String resultTable, List<String> operandColumns)` |  |
| `SqlAndArgs` | `buildGroupStat(ApplySqlRequest request)` |  |
| `SqlAndArgs` | `buildPreview(ApplySqlRequest request, int limit)` |  |
| `SqlAndArgs` | `buildReadSql(SqlDataset table, int outSrid, int limit, int offset)` |  |
| `SqlAndArgs` | `buildSummary(String resultTable, String geometryField, int sourceSrid, int areaSrid)` |  |
| `SqlAndArgs` | `buildColumnsSql(String schema, String table)` |  |

#### `ResultTables`（class）

临时结果表命名与校验。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `generate()` | 生成 tmp_sp_yyyyMMddHHmmss_xxxxxx 形式的表名 |
| `String` | `resolve(String requested)` | 解析调用方指定的表名；空则自动生成。 |
| `String` | `indexName(String table)` | 结果表空间索引名（PG 标识符上限 63 字节，tmp_sp_ 名本身很短，直接加前缀） |

#### `StatAggregates`（class）

分组统计的聚合项解析与 SELECT 片段渲染（DB 与文件通道共用同一口径）。

### `com.crhcss.gis.operator.oracle`

#### `OracleOperators`（class）

新增产出型算子时在这里登记一个类，分发方法不用改。

#### `OracleSql`（class）

Oracle SDE 各算子共用的表、WHERE 和基准几何。算子自己的函数不放这里。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `areaExpression(String geometryRef, int areaSrid)` | 面积必须投影到面积坐标系才有平方米语义，否则返回 NULL。 |
| `String` | `sumArea(String areaExpression)` | 面积表达式为 NULL 时保持空值，避免 COALESCE 把「算不出」收成 0。 |

### `com.crhcss.gis.operator.postgis`

#### `PostgisOperators`（class）

新增产出型算子时在这里登记一个类，分发方法不用改。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `SqlAndArgs` | `preview(PostgisSql sql, ApplySqlRequest request, int limit)` |  |

#### `PostgisSql`（class）

PostGIS 各算子共用的表、WHERE 和基准几何。算子自己的函数不放这里。

### `com.crhcss.gis.raster`

#### `PostgisRasterProcessor`（class）

PostGIS Raster 处理器。语句在库内按窗口执行，不把栅格读进 JVM。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `boolean` | `supports(RasterChannel channel)` |  |
| `IRaster` | `open(RasterSession session, String sourceName)` |  |
| `RasterOutcome` | `execute(RasterRequest request, RasterSession session, RasterProgress progress)` |  |

#### `PostgisRasterProvider`（class）

PostGIS 栅格提供者。扩展是否安装放到执行时检查，避免没装栅格的库让整个进程起不来。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `int` | `getPriority()` |  |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `IRasterProcessor` | `create(GisContext context)` |  |

#### `RasterProcessorRegistry`（class）

已探测可用的栅格处理器。Oracle 等没有提供者时 422，不改走内存像元运算。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `IRasterProcessor` | `require(RasterChannel channel)` |  |

### `com.crhcss.gis.runtime`

#### `DefaultGisEnvironment`（class）

装配完成的 GIS 运行时，由 GisEnvironmentBuilder 创建。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `IGeometryFactory` | `getGeometryFactory()` |  |
| `SpatialReferenceEnvironment` | `getSpatialReferenceFactory()` |  |
| `IWorkspaceFactoryRegistry` | `getWorkspaceFactoryRegistry()` |  |
| `IFeatureDataConverter` | `getFeatureDataConverter()` |  |
| `IGeoProcessor` | `getGeoProcessor()` |  |
| `IRasterProcessorRegistry` | `getRasterProcessorRegistry()` |  |
| `INetworkSolverRegistry` | `getNetworkSolverRegistry()` |  |
| `List<ProviderStatus>>` | `getProviderStatuses()` |  |

#### `GisEnvironmentBuilder`（class）

GIS 运行时装配：发现提供者 → 探测 → 内核择一、数据源全量注册。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `GisEnvironmentBuilder` | `withSettings(GisSettings settings)` |  |
| `GisEnvironmentBuilder` | `withGPEnvironment(GPEnvironment gpEnvironment)` |  |
| `GisEnvironmentBuilder` | `withAreaSrid(Integer areaSrid)` | 配置面积统计投影（如 CGCS2000 带）；须在 #build() 时已有投影内核 |
| `GisEnvironmentBuilder` | `withSqlResolver(IWorkspaceSqlResolver sqlResolver)` | 数据库工作区凭连接里的数据源标识向宿主取执行器；不设置时数据库工作区打开即 503 |
| `GisEnvironmentBuilder` | `withProvider(IGisProvider provider)` |  |
| `GisEnvironmentBuilder` | `withoutServiceLoader()` | 关闭 ServiceLoader 发现，只用 #withProvider 注入的提供者（测试隔离用） |
| `GisEnvironmentBuilder` | `withClassLoader(ClassLoader classLoader)` |  |
| `DefaultGisEnvironment` | `build()` |  |

#### `GisSettings`（record）

GIS 运行时配置。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `GisSettings` | `defaults()` |  |
| `String` | `getProperty(String key)` |  |
| `GisSettings` | `withProperty(String key, String value)` |  |

#### `OracleVersion`（class）

Oracle 版本 → 分页模式判定：11g（主版本 ≤11）不支持 OFFSET/FETCH，需 ROWNUM 包裹。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Boolean` | `legacyPagingOf(String setting)` | 配置值转显式分页模式：11g → true；12c → false； |
| `boolean` | `isLegacyMajor(Integer major)` | JDBC 主版本是否需要 ROWNUM 分页；探测不到（null）按现代版本处理 |

#### `WorkspaceFactoryRegistry`（class）

工作区工厂注册表：按认领顺序（提供者优先级降序）分派连接。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `IWorkspace` | `open(IPropertySet connection)` |  |
| `IWorkspace` | `openFromFile(Path path)` |  |
| `IWorkspaceFactory` | `getFactory(String providerId)` |  |
| `List<IWorkspaceFactory>` | `getFactories()` |  |

### `com.crhcss.gis.spatial.condition`

#### `DefaultSpatialConditionBuilder`（class）

ISpatialConditionBuilder 的实现：委托 FormConditionBuilder 的静态逻辑。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `List<SpatialCondition>` | `fromFormConfig(String formConfigJson, Map<String, Object> form)` |  |
| `List<SpatialCondition>` | `parseExpression(String expression)` |  |

#### `FormConditionBuilder`（class）

表单条件构建器：方案 FORM_CONFIG + 运行时表单值 → 参数化 WHERE 条件。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `List<SpatialCondition>` | `fromFormConfig(String formConfigJson, Map<String, Object> form)` | 按方案表单配置构建条件。 |
| `List<SpatialCondition>` | `parseExpression(String expression)` | 兼容关联行的固定过滤条件（兼容旧入口；完整布尔语法请用 |
| `String` | `operatorName(int code)` | 操作符码 → 中文名（日志/文档用） |
| `String` | `describe(List<SpatialCondition> conditions)` | 供日志统计：条件概要（不含值，避免敏感信息落日志） |

### `com.crhcss.gis.spatial.dialect`

#### `DefaultSQLSyntaxFactory`（class）

方言解析：按「图层数据来源类型 + 数据源连接信息」选出空间查询方言。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `ISQLSyntax` | `resolve(Integer dataSourceType, String jdbcUrl, Integer dbTypeCode)` | 选择方言。 |
| `ISQLSyntax` | `forEngine(SpatialEngineType engine)` |  |
| `SpatialEngineType` | `detectByDataSource(String jdbcUrl, Integer dbTypeCode)` | 按连接串前缀判定引擎，没有连接串时才看类型码。 |
| `SpatialEngineType` | `detect(String jdbcUrl, Integer dbTypeCode)` | 供单测/诊断：按 URL + 类型码判定 |

#### `FileDatasetSQLSyntax`（class）

文件型数据方言（FileGDB / SHP / GeoJSON）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `SpatialEngineType` | `engineType()` |  |
| `boolean` | `supportsServerQuery()` |  |
| `String` | `datasetKind()` |  |
| `SqlAndArgs` | `buildStatSql(SqlDataset dataset, IQueryFilter filter, Double bufferMeters)` |  |

#### `OracleSdeSQLSyntax`（class）

Oracle + ArcSDE 方言：几何类型 SDE.ST_GEOMETRY，空间函数取 SDE 模式下的 ST_* 实现。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `dropTableSql(String qualifiedName)` |  |
| `SpatialEngineType` | `engineType()` |  |
| `SqlAndArgs` | `buildStatSql(SqlDataset dataset, IQueryFilter filter, Double bufferMeters)` |  |

#### `PostgisSQLSyntax`（class）

PostGIS 方言：ST_Intersects 族 / ST_Area，几何由 ST_GeomFromText(?, srid) 构造。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `SpatialEngineType` | `engineType()` |  |
| `String` | `sessionIdSql()` |  |
| `String` | `cancelSessionSql()` |  |
| `boolean` | `supportsOverlapArea()` | 统计 SQL 带 overlap_area：ST_Intersection 在库内算，几何不出库 |
| `SqlAndArgs` | `buildStatSql(SqlDataset dataset, IQueryFilter filter, Double bufferMeters)` |  |
| `String` | `relationFunction(int code)` | 空间关系码 → PostGIS 函数（第一个参数恒为表层几何）。 |
| `boolean` | `isGeographic(int srid)` |  |

### `com.crhcss.gis.spi`

#### `CrsDescriptor`（record）

投影内核与空间参考对象之间交换的坐标系描述：参数用于 WKT 输出与等价判断，definition 仅由产出它的内核解读。

#### `DatumParameters`（record）

#### `GisContext`（record）

数据源提供者创建工厂时拿到的运行时上下文：几何与空间参考环境已按配置选定内核。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `IWorkspaceSql` | `resolveSql(String dataSource)` |  |

#### `ICadImportProvider`（interface）

CAD 图形导入提供者：把 CAD 文件（DXF 等）转换为 GeoJSON FeatureCollection。

#### `IConversionStrategy`（interface）

要素类转换策略（如 ogr2ogr 直转、同库 CREATE TABLE AS）。

#### `IGeometryKernel`（interface）

几何内核：只承担拓扑构造、关系判断与距离；量算、仿射、裁剪等确定性运算由几何对象直接用 JTS 完成。

#### `IGeometryKernelProvider`（interface）

几何内核提供者（ServiceLoader / Spring 双通道发现）。

#### `IGisProvider`（interface）

可插拔能力提供者的公共约定：同类提供者按 #getPriority() 降序择优，且必须 #probe 通过。

#### `IGPToolProvider`（interface）

地理处理工具提供者：库内下推或内存实现。

#### `INetworkSolverProvider`（interface）

网络求解器提供者。一种数据源一个实现，由 java.util.ServiceLoader 发现。

#### `IProjectionKernel`（interface）

投影内核：只负责坐标系解析与同基准/内核自带基准的坐标换算；七参数编排由 SpatialReferenceEnvironment 负责。

#### `IProjectionKernelProvider`（interface）

投影内核提供者（ServiceLoader / Spring 双通道发现）。

#### `IRasterProcessorProvider`（interface）

栅格处理器提供者。一种数据源一个实现，由 java.util.ServiceLoader 发现。

#### `IWorkspaceFactoryProvider`（interface）

数据源提供者：一种数据格式一个提供者（ServiceLoader / Spring 双通道发现）。

#### `Kind`（enum）

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `CrsDescriptor` | `geographicOrSelf()` |  |
| `boolean` | `equivalentTo(CrsDescriptor other)` | 均有 EPSG 编码时按编码比较，否则按参数比较（不比较名称与内核定义串） |

#### `ProjectionParameters`（record）

### `com.crhcss.gis.srs`

#### `EsriWktReader`（class）

WKT（ESRI .prj 或 OGC WKT1）文本解析：取顶层 EPSG 编码，或把参数翻译成 proj4 串交给纯 Java 内核。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `int` | `authorityCode(String wkt)` | 顶层（PROJCS / GEOGCS 自身）的 EPSG 编码；内层 GEOGCS 的编码不代表整个坐标系，缺省返回 0 |
| `String` | `name(String wkt)` |  |
| `boolean` | `isWebMercator(String wkt)` |  |
| `String` | `toProj4(String wkt)` |  |

#### `EsriWktWriter`（class）

CrsDescriptor → ESRI WKT（.prj 写法，末尾附 EPSG AUTHORITY 便于 QGIS / GDAL 识别）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `write(CrsDescriptor crs)` |  |
| `String` | `projectionName(CrsDescriptor crs)` |  |

#### `KnownDatum`（enum）

工程常用的四套地理基准：proj4 定义只有椭球参数没有基准名，需要按椭球反查 ESRI 命名与基准地理坐标系编码。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Optional<KnownDatum>` | `matchSpheroid(double semiMajor, double inverseFlattening)` |  |
| `Optional<KnownDatum>` | `matchGcsCode(int code)` |  |
| `Optional<KnownDatum>` | `matchDatumName(String datumName)` |  |
| `int` | `getGcsCode()` |  |
| `String` | `getGcsName()` |  |
| `String` | `getDatumName()` |  |
| `String` | `getSpheroidName()` |  |
| `double` | `getSemiMajor()` |  |
| `double` | `getInverseFlattening()` |  |
| `boolean` | `isGaussKruger()` |  |

#### `LocalMetric`（class）

经纬度转米的唯一算法：以几何中心经度（取整度）为中央经线的横轴墨卡托。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `int` | `centralMeridian(double longitude)` | 中央经线取整度，使要素偏离不超过 0.5°。 |
| `String` | `wkt(String geographicWkt, int meridian)` | 与内存投影同一份 WKT。geographicWkt 是源 GEOGCS。 |
| `String` | `postgisBuffer(String geometrySql, int sourceSrid, String styleSuffix)` | 缓冲后投回源坐标系。几何表达式只出现一次。 |
| `String` | `postgisSnap(String baseSql, String operandSql, int sourceSrid)` | 捕捉容差按米。两条几何投到基线的同一中央经线。 |
| `String` | `postgisOffset(String lineSql, int sourceSrid)` | 偏移距离按米，结果投回源坐标系。 |
| `String` | `postgisSimplify(String geometrySql, int sourceSrid)` | 简化容差按米，结果投回源坐标系。 |
| `String` | `postgisDistance(String leftSql, String rightSql, int sourceSrid)` | 两条几何投到左侧的同一中央经线后测距，单位是米。 |

#### `Proj4Definitions`（class）

proj4 参数串 → CrsDescriptor：proj4j 与 OGR（ExportToProj4）两个内核共用这一套参数归一逻辑。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `geographicDefinition(String proj4)` | 去掉投影参数得到同基准的经纬度定义 |

#### `SpatialReferenceEnvironment`（class）

空间参考环境（ArcGIS: SpatialReferenceEnvironment）：创建坐标系对象，并编排「投影内核 + 七参数」完成坐标投影。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `ISpatialReference` | `createSpatialReference(int factoryCode)` |  |
| `ISpatialReference` | `createFromWkt(String wkt)` |  |
| `ISpatialReference` | `createFromProj4(String proj4)` |  |
| `IUnknownCoordinateSystem` | `createUnknown()` |  |
| `IGeoTransformationOperationSet` | `getDefaultGeoTransformations()` |  |

### `com.crhcss.gis.srs.proj4j`

#### `Proj4jProjectionKernel`（class）

纯 Java 投影内核（proj4j + proj4j-epsg），零 native 依赖的默认实现。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `CrsDescriptor` | `resolve(int code)` |  |
| `CrsDescriptor` | `resolveWkt(String wkt)` |  |
| `CrsDescriptor` | `resolveProj4(String proj4)` |  |
| `void` | `transform(CrsDescriptor from, CrsDescriptor to, double[] coordinates)` |  |

#### `Proj4jProjectionKernelProvider`（class）

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `IProjectionKernel` | `createKernel()` |  |

### `com.crhcss.gis.util`

#### `ConversionUtils`（class）

把几何写成 WKT、GeoJSON、Shapefile 或 FileGDB，或从文本读回。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `toWkt(IGeometry geometry)` |  |
| `String` | `toGeoJson(IGeometry geometry)` |  |
| `IGeometry` | `fromWkt(String wkt)` | 坐标系未知。文本里的 SRID= 前缀或 EWKB 仍会取编码 |
| `IGeometry` | `fromWkt(String wkt, int wkid)` |  |
| `IGeometry` | `fromGeoJson(String geoJson)` |  |
| `IGeometry` | `fromGeoJson(String geoJson, int wkid)` |  |
| `String` | `toShapefile(IGeometry geometry, String directory, String layerName)` |  |
| `String` | `toFileGdb(IGeometry geometry, String gdbPath, String layerName)` | 写入 FileGDB 图层。需要 classpath 上的 FileGDB 提供者与本机 ogr2ogr，否则 415 或 503。 |

#### `GeometryUtils`（class）

单几何与多几何的关系、叠加和度量入口，免去调用方强转运算接口。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `boolean` | `intersects(IGeometry left, IGeometry right)` |  |
| `boolean` | `contains(IGeometry left, IGeometry right)` |  |
| `boolean` | `within(IGeometry left, IGeometry right)` |  |
| `boolean` | `disjoint(IGeometry left, IGeometry right)` |  |
| `boolean` | `crosses(IGeometry left, IGeometry right)` |  |
| `boolean` | `overlaps(IGeometry left, IGeometry right)` |  |
| `boolean` | `touches(IGeometry left, IGeometry right)` |  |
| `boolean` | `spatialEquals(IGeometry left, IGeometry right)` |  |
| `boolean` | `covers(IGeometry left, IGeometry right)` |  |
| `boolean` | `coveredBy(IGeometry left, IGeometry right)` |  |
| `IGeometry` | `buffer(IGeometry geometry, double distanceInCrsUnits)` |  |
| `IGeometry` | `buffer(IGeometry geometry, double distanceInCrsUnits, BufferOptions options)` |  |
| `IGeometry` | `intersect(IGeometry left, IGeometry right)` |  |
| `IGeometry` | `union(IGeometry left, IGeometry right)` |  |
| `IGeometry` | `difference(IGeometry left, IGeometry right)` |  |
| `IGeometry` | `symmetricDifference(IGeometry left, IGeometry right)` |  |
| `IGeometry` | `union(Iterable<? extends IGeometry> geometries)` | 只有一个几何时返回该对象；空集合 400 |
| `List<IGeometry>` | `selectIntersects(IGeometry subject, Iterable<? extends IGeometry> candidates)` | 保持候选原顺序，只保留与 subject 相交的几何 |
| `IGeometry` | `clip(IGeometry geometry, IEnvelope clipper)` |  |
| `IGeometry` | `convexHull(IGeometry geometry)` |  |
| `IGeometry` | `boundary(IGeometry geometry)` |  |
| `IGeometry` | `simplify(IGeometry geometry)` |  |
| `double` | `areaInCrsUnits(IGeometry geometry)` | 坐标系单位的平方，仅面 |
| `double` | `areaSquareMeters(IGeometry geometry)` | 椭球面面积，平方米，仅面 |
| `IPoint` | `centroid(IGeometry geometry)` | 质心，仅面，可能落在面外 |
| `IPoint` | `labelPoint(IGeometry geometry)` | 面内点，仅面，保证落在面内 |
| `IPoint` | `center(IGeometry geometry)` | 外接矩形中心，点、线、面都可用 |
| `IEnvelope` | `extent(IGeometry geometry)` | 四至。空几何的边界为 NaN |
| `double` | `lengthInCrsUnits(IGeometry geometry)` | 线、面、环的平面长度或周长，坐标系单位 |
| `double` | `lengthMeters(IGeometry geometry)` | 椭球面长度，米，仅线 |
| `double` | `distanceInCrsUnits(IGeometry left, IGeometry right)` | 左操作数坐标系下的距离，不是米 |
| `IGeometry` | `project(IGeometry geometry, int targetWkid)` |  |
| `IGeometry` | `project(IGeometry geometry, String target)` | target 为 WKID 文本、EPSG: 编码或 +proj= 参数串，不是 WKT |
| `IGeometry` | `project(IGeometry geometry, ISpatialReference target)` |  |

#### `SpatialReferenceUtils`（class）

用 WKID 或 proj4 参数串创建空间参考。不接收坐标系 WKT。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `ISpatialReference` | `fromWkid(int wkid)` |  |
| `ISpatialReference` | `fromText(String spatialReference)` | 空间参考字符串：4490、EPSG:4490，或 +proj= 参数串。 |
| `ISpatialReference` | `geographicOf(int wkid)` | 地理坐标系返回自身；投影坐标系返回其地理基准 |
| `ISpatialReference` | `geographicOf(String spatialReference)` |  |
| `void` | `registerFrame(String name, int fromWkid, int toWkid, String parameters)` | 登记七参数。parameters 为 dx,dy,dz,rx,ry,rz,scalePpm：平移米，旋转角秒，尺度 ppm。 |

## my-gis-ogr

GDAL/OGR 文件数据集扩展（FileGDB / SHP / GeoJSON）｜源文件 65 个

依赖坐标：

```xml
<dependency>
    <groupId>com.crhcss.gis</groupId>
    <artifactId>my-gis-ogr</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
```

### `com.crhcss.gis.ogr.channel`

#### `OgrLock`（class）

GDAL 执行锁：进程级配置/JNI 用全局锁；按数据集路径互斥，不同文件可并行。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `ReentrantLock` | `forDataset(String path)` | 同一规范化路径返回同一把锁；空路径回落全局锁 |
| `void` | `runWithDataset(String path, Runnable action)` |  |
| `T` | `callWithDataset(String path, Supplier<T> action)` |  |

### `com.crhcss.gis.ogr.datasource`

#### `AbstractOgrWorkspaceFactoryProvider`（class）

OGR 数据源提供者：每个驱动一个子类，只为满足 java.util.ServiceLoader 的无参构造；

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `IWorkspaceFactory` | `createFactory(GisContext context)` |  |

#### `Dxf`（class）

#### `FieldInfo`（record）

#### `FileGdb`（class）

#### `Gml`（class）

#### `Gpkg`（class）

#### `IOgrChannel`（interface）

GDAL 访问通道：命令行（ogrinfo / ogr2ogr）或进程内 JNI，对数据源只做「读结构、整层导出、整层导入」三件事。

#### `Kml`（class）

#### `Ogr2OgrConversionStrategy`（class）

OGR 数据集之间用一次 ogr2ogr 直接转写，免去流式复制时源、目标各自整层经 CSV 进出 Java。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `int` | `getPriority()` |  |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `boolean` | `canConvert(ConversionPlan plan)` |  |
| `ConversionOutcome` | `convert(ConversionPlan plan)` |  |

#### `OgrCadImportProvider`（class）

基于 GDAL 命令行的 CAD（DXF）导入提供者：临时落盘后 ogr2ogr -f GeoJSON 一次转换。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `int` | `getPriority()` |  |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `boolean` | `accepts(String fileName)` |  |
| `byte[]` | `toGeoJson(byte[] content, String fileName, Path workDir)` |  |

#### `OgrCommandChannel`（class）

命令行通道：conda / pip 安装的 GDAL 不带 gdalalljni，但带完整的 ogrinfo / ogr2ogr。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `DriverSupport` | `probeDriver(OgrDriver driver)` |  |
| `List<OgrLayerInfo>` | `describe(Path dataset)` |  |
| `void` | `exportCsv(Path dataset, String layerName, Path csv)` |  |
| `void` | `importCsv(Path csv, String geometryColumn, LayerTarget target)` |  |
| `void` | `translate(Path sourceDataset, String select, LayerTarget target)` | GPKG 等默认按 SQLite 方言执行 -sql，那样不会隐含几何列，所以固定 OGR SQL。 |

#### `OgrDriver`（enum）

经 GDAL/OGR 接入、纯 Java 不覆盖的格式：一个驱动一个工作区工厂（ArcGIS: 一格式一 WorkspaceFactory）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `String` | `getGdalName()` |  |
| `String` | `getExtension()` |  |
| `boolean` | `isDirectory()` |  |
| `boolean` | `isWritable()` |  |
| `boolean` | `isUpdatable()` |  |
| `int` | `getMaxFieldNameLength()` |  |
| `int` | `getRequiredWkid()` |  |
| `WorkspaceType` | `getWorkspaceType()` | 能单独增删图层的容器（GPKG、FileGDB）在 ArcGIS 中即本地数据库工作区 |
| `boolean` | `supportsGeometryName()` | 驱动是否支持图层创建选项 GEOMETRY_NAME |
| `boolean` | `matches(Path path)` |  |

#### `OgrLayerInfo`（record）

OGR 图层结构的原始描述（GDAL 命名），由 OgrSchemaMapping 翻译成字段模型。

#### `OgrWorkspaceFactory`（class）

OGR 工作区工厂：一个驱动一个实例，连接路径即数据集（.gdb 目录或单个文件）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `WorkspaceType` | `getWorkspaceType()` |  |
| `String` | `getWorkspaceDescription()` |  |
| `boolean` | `acceptsPath(Path path)` | 扩展名匹配即可，不要求文件已存在。新建仍须在连接里写上本工厂的提供者。 |
| `boolean` | `canCreate(VectorFormat format)` |  |
| `boolean` | `requiresGdal()` |  |
| `boolean` | `isWorkspace(IPropertySet connection)` | 只认领已存在、扩展名匹配的数据集；新建须在连接中显式指定提供者 |
| `IWorkspace` | `open(IPropertySet connection)` |  |
| `IWorkspace` | `create(IPropertySet connection)` | 不落盘：GDAL 在写入首个图层时才创建数据集，空数据集对多数驱动不是合法文件 |

#### `OgrWorkspaceFactoryProviders`（class）

各 OGR 驱动的提供者，登记在 META-INF/services（嵌套类以 $ 引用）。

### `com.crhcss.gis.ogr.geoprocessing`

#### `OgrSqliteToolProvider`（class）

文件型图层（GPKG / FileGDB / SHP / GeoJSON 等）的 SQLite 方言下推：导入临时 GPKG 后跑 SqliteOpSql。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `int` | `getPriority()` |  |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `boolean` | `canExecute(SpatialOpRequest request, GPExecutionContext context)` |  |
| `IGPTool` | `createTool(SpatialOperator operator, GPExecutionContext context)` |  |
| `List<SpatialOperator>` | `listTools(FeatureClassName input, GPExecutionContext context)` |  |

### `com.crhcss.gis.ogr.kernel`

#### `OgrGeometryKernel`（class）

OGR（GEOS）几何内核：经 WKB 与 JTS 互转后调用 native 运算。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `org.locationtech.jts.geom.Geometry` | `offsetCurve(org.locationtech.jts.geom.Geometry geometry, double distance)` |  |
| `org.locationtech.jts.geom.Geometry` | `unionAll(Collection<org.locationtech.jts.geom.Geometry> geometries)` | 逐个累并：GDAL 3.6 的 Java 绑定未暴露 UnaryUnion |
| `org.locationtech.jts.geom.Geometry` | `makeValid(org.locationtech.jts.geom.Geometry geometry)` |  |
| `boolean` | `isSimple(org.locationtech.jts.geom.Geometry geometry)` |  |
| `String` | `relateMatrix(org.locationtech.jts.geom.Geometry first, org.locationtech.jts.geom.Geometry second)` | OGR 绑定不暴露矩阵，与模式判定一样交给 JTS |
| `double` | `distance(org.locationtech.jts.geom.Geometry first, org.locationtech.jts.geom.Geometry second)` |  |

#### `OgrGeometryKernelProvider`（class）

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `int` | `getPriority()` |  |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `IGeometryKernel` | `createKernel()` |  |

#### `OgrProjectionKernel`（class）

OGR（PROJ）投影内核：EPSG 覆盖与 WKT 方言兼容性优于 proj4j；内核定义串为 OGC WKT。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `CrsDescriptor` | `resolve(int code)` |  |
| `CrsDescriptor` | `resolveWkt(String wkt)` |  |
| `CrsDescriptor` | `resolveProj4(String proj4)` |  |
| `void` | `transform(CrsDescriptor from, CrsDescriptor to, double[] coordinates)` |  |

#### `OgrProjectionKernelProvider`（class）

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `int` | `getPriority()` |  |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `IProjectionKernel` | `createKernel()` |  |

### `com.crhcss.gis.ogr.meta`

#### `OgrLayerMeta`（class）

文件型数据源的图层元信息解析与缓存（ogrinfo -json）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `List<String>` | `listLayers(String path)` | 列出数据源内全部图层名（Workspace 门面的 listFeatureClasses 用）。 |
| `OgrLayerRef` | `resolveCli(String filePath)` | 解析图层元信息（路径 / 图层名 / 坐标系 / 字段清单），供文件通道拼 SQL 复用。 |
| `int` | `extractSrid(JsonNode geomField)` | 从 ogrinfo 的 geometryFields 节点取 EPSG 码。 |
| `void` | `clearCache()` | 清空元信息缓存（单测与文件替换后刷新用） |

#### `OgrLayerRef`（class）

图层元信息快照（ogrinfo -json 的一次解析结果）。

#### `OgrPath`（class）

文件型数据源连接路径解析（纯函数）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String[]` | `split(String filePath)` | 拆分 路径#要素类。 |
| `String[]` | `splitChecked(String filePath)` | 非空校验 + 拆分（两条通道共用同一份错误文案） |

### `com.crhcss.gis.ogr.operator`

#### `GpkgWorkspace`（class）

文件通道的 GPKG 临时工作区（AutoCloseable，退出即整体删除）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `GpkgWorkspace` | `create(Path workDir)` | 建工作区。 |
| `Path` | `gpkg()` |  |
| `Path` | `dir()` |  |
| `void` | `importSource(String path, String layer)` | 把源数据集导入工作区，图层名固定为 src。 |
| `void` | `importAs(String path, String layer, String nln)` | 把数据集导入工作区并命名为指定图层（已有 GPKG 时追加 -update）。 |
| `void` | `runSql(String sql, String resultLayer, int resultSrid)` | 执行 SQL 并把结果写成工作区里的新图层。 |
| `JsonNode` | `query(String sql)` | 执行 SQL 并把结果读成 GeoJSON（属性统计用，几何可空） |
| `void` | `exportLayer(String layer, VectorFormat format, Path target)` | 把结果图层导出到目标格式。 |
| `String` | `resultLayerName()` | 结果图层名：加 tmp_sp_ 前缀便于识别残留，后缀用时间戳避免同名冲突 |
| `void` | `close()` |  |

#### `SqliteOpSql`（class）

文件通道（GPKG 工作区 + GDAL SQLite 方言）的算子入口。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `boolean` | `supports(SpatialOperator operator)` | 文件通道的算子白名单。 |
| `String` | `unsupportedReason(SpatialOperator operator)` | 不支持原因 |
| `boolean` | `requiresProjectedCrs(SpatialOperator operator)` | 是否要求投影坐标系（距离或容差按米解释的算子） |
| `String` | `applySql(ApplySqlRequest request, List<String> fields, int layerSrid)` | 产出型 SQL：SELECT ,  AS geom FROM src t WHERE 。 |
| `String` | `previewSql(ApplySqlRequest request, List<String> fields, int layerSrid, int limit)` | 预览 SQL：与产出同一条 SELECT，只追加 LIMIT。 |
| `String` | `geometryExpression(ApplySqlRequest request, int layerSrid)` | 结果几何表达式（不含 AS） |
| `String` | `where(ApplySqlRequest request, int layerSrid)` | WHERE 条件：属性条件 + 几何非空 + 二元算子的相交预筛。 |
| `String` | `countStatSql(ApplySqlRequest request, int layerSrid)` | 相交计数 / 面积合计 SQL（STAT_COUNT / STAT_AREA）。 |
| `String` | `groupStatSql(ApplySqlRequest request, int layerSrid)` | 分组统计 SQL（属性条件生效，空间关系按源图层过滤器决定） |
| `int` | `requireSrid(ApplySqlRequest request, String key, String label)` | 必填 WKID（作为 ST_Transform 字面量，必须先校验成整数） |
| `List<String>` | `attributeFields(OgrLayerRef ref)` | 属性字段清单：剔除几何列。GPKG 工作区几何列恒为 geom， |

### `com.crhcss.gis.ogr.raster`

#### `GdalRasterProcessor`（class）

文件栅格走 GDAL 命令。重分类和计算用 gdal_calc，插值用 gdal_grid，按窗口调用。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `boolean` | `supports(RasterChannel channel)` |  |
| `IRaster` | `open(RasterSession session, String sourceName)` |  |
| `RasterOutcome` | `execute(RasterRequest request, RasterSession session, RasterProgress progress)` |  |

#### `GdalRasterProvider`（class）

文件栅格提供者。GDAL 不在本机时探测为不可用，注册表不会选中它。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `getProviderId()` |  |
| `int` | `getPriority()` |  |
| `ProviderStatus` | `probe(GisSettings settings)` |  |
| `IRasterProcessor` | `create(GisContext context)` |  |

#### `OgrCliRasterRunner`（class）

用已有的 GDAL 命令行通道执行栅格工具。超时与作业语句超时同级，避免一条命令占死作业线程。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `run(List<String> command)` |  |

#### `RasterCommandRunner`（interface）

栅格命令执行。命令不存在或退出码非 0 时由实现抛 422，不在这里吞掉。

### `com.crhcss.gis.ogr.runtime`

#### `OgrCli`（class）

GDAL 命令行（ogr2ogr / ogrinfo）探测与执行器。

#### `OgrDrivers`（class）

GDAL 驱动探测（ogrinfo --formats）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `boolean` | `hasOracle()` | Oracle 源驱动是否可用（OCI 或 SDE 任一存在）。 |
| `boolean` | `containsDriver(String formats, String driver)` | 驱动清单是否包含指定驱动（按行首名称匹配，兼容 Name -vector- (rw) 与带引号格式） |

#### `OgrLibrary`（class）

GDAL/OGR native 能力探测（单例，惰性初始化，结果缓存）。

#### `OgrSettings`（class）

OGR 插件在 GisSettings#properties() 中的配置键，及其向 GDAL 探测器的下发。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `void` | `apply(GisSettings settings)` |  |

#### `OgrWorkDirectory`（class）

OGR 文件通道的临时目录入口：FileGDB / SHP / GeoJSON 整层读写、命令行 SQL 文件都落在

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `Path` | `fileWorkDir()` | 文件通道交换目录（不存在则创建）。 |

#### `RunResult`（class）

命令执行结果

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `int` | `getExitCode()` |  |
| `String` | `getStdout()` |  |
| `String` | `getStderr()` |  |
| `boolean` | `isOk()` |  |
| `String` | `firstError()` | 首个非空错误行（日志/异常用，避免整段 GDAL 驱动列表刷屏） |
| `void` | `configure(String gdalHome, String binPath)` | 配置 GDAL 路径并重置探测结果。 |
| `boolean` | `isAvailable()` |  |
| `String` | `unavailableReason()` |  |
| `String` | `version()` |  |
| `void` | `reset()` | 重置探测状态（单测用） |
| `RunResult` | `run(String name, List<String> args, long timeoutMs)` | 执行 GDAL 命令（无标准输入）。 |
| `RunResult` | `runWithInput(String name, List<String> args, String input, long timeoutMs)` | 执行 GDAL 命令并写入标准输入（gdaltransform 等按行读坐标的工具用）。 |

#### `State`（class）

探测结果

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `boolean` | `isAvailable()` |  |
| `String` | `getReason()` |  |
| `String` | `getVersion()` | GDAL 版本串（如 GDAL 3.12.1, released 2025/12/12） |
| `File` | `getBinDir()` |  |

#### `State`（class）

探测结果

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `boolean` | `isAvailable()` |  |
| `String` | `getReason()` | 不可用原因（可用时为 null） |
| `String` | `getNativeVersion()` | native 库版本串（不可用时为 null） |
| `void` | `configure(String nativePath)` | 记录 native 库路径并重置探测结果（不加载，加载推迟到首次探测）。 |
| `boolean` | `isAvailable()` | 是否可用于服务端文件型空间计算（JNI 通道） |
| `boolean` | `isReady()` | OGR 能力是否就绪：JNI 绑定或 GDAL 命令行任一可用即可为文件型图层提供服务端计算。 |
| `String` | `notReadyReason()` | 两条通道都不可用时的合并原因（就绪时返回 null） |
| `String` | `unavailableReason()` | 不可用原因（可用时返回 null） |
| `String` | `nativeVersion()` | native 库版本（不可用时返回 null） |
| `void` | `reset()` | 重置探测状态（单测用） |

### `com.crhcss.gis.ogr.sql`

#### `OgrSql`（class）

把 SpatialCondition 与空间关系编译成 GDAL SQLite 方言的 SQL（纯函数）。

| 返回 | 方法 | 说明 |
| --- | --- | --- |
| `String` | `quoteIdent(String ident)` | 标识符转义：图层"名 → "图层""名" |
| `String` | `literal(Object value)` | 值字面量：数值裸值，其余单引号包裹并翻倍内部单引号 |
| `String` | `where(List<SpatialCondition> conditions)` | WHERE 子句（不含 WHERE 关键字，以 WHERE 开头；无条件返回空串）。 |
| `String` | `where(List<SpatialCondition> conditions, String tableAlias)` | WHERE 子句（条件列带表别名前缀）。 |
| `String` | `where(FilterNode node, Function<String, String> columnName)` | 过滤语法树 → WHERE 子句（不含别名；无条件返回空串）。 |
| `String` | `where(FilterNode node, Function<String, String> columnName, String tableAlias)` | 过滤语法树 → WHERE 子句（列名带表别名前缀） |
| `String` | `predicate(FilterNode node, Function<String, String> columnName, String tableAlias)` | 过滤语法树 → 条件体（不含 WHERE 关键字，供调用方与空间谓词合并）。 |
| `String` | `spatialPredicate(int rel, String wkt, int geometrySrid, int layerSrid)` | 空间关系谓词：ST_Intersects(geometry, probe) 等。 |
| `String` | `areaExpression(int areaSrid, int layerSrid)` | 面积表达式。 |
| `String` | `areaExpression(int areaSrid, int layerSrid, String geomColumn)` | 面积表达式（指定几何列名，见 #spatialPredicate(int, String, int, int, String)） |
| `String` | `statSql(String layer, String where, String areaExpr)` | 统计 SQL：命中条数 + 面积合计 |
