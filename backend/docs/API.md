# my-gis 后端 API 文档

> 版本 `1.0.0-SNAPSHOT`（tag `be-v1.0.0-SNAPSHOT`）｜坐标 `com.crhcss.gis:my-gis` / `com.crhcss.gis:my-gis-ogr`

第三方引用 `my-gis` 时的 Java API。本文只写代码里实际存在的类型、方法、单位和异常；方法以 `com.crhcss.gis.model` 下的接口为准，实现类在 `com.crhcss.gis`，包外不可见。

**相关文档**：[USAGE.md](USAGE.md)（获取 jar、Maven 坐标、配置项、常见坑）。

本文随 jar 包发布：`backend/API.md`（与本文同一份，发布时整目录复制）。

## 1. 依赖

### 1.1 下载 jar 包

jar 随发布仓提供，不经 Maven 私服。公开仓 `main` 分支的 `backend/<version>/` 目录下直接有 jar 与 pom，无需账号密码：

```bash
git clone --depth 1 --branch main https://gitee.com/crhcss/my-pub-rep.git
cp my-pub-rep/backend/1.0.0-SNAPSHOT/*.jar libs/
```

GitHub 同源：`https://github.com/crhcss/my-layout`（`backend/` 目录结构相同）。

也可以直接把 jar 放进工程 `libs/`，或用 `<systemPath>` 引入。若宿主自有 Maven 私服，把这两个 jar 与 `pom.xml` 上传即可，坐标见 1.2。


### 1.2 依赖坐标

```xml
<dependency>
    <groupId>com.crhcss.gis</groupId>
    <artifactId>my-gis</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
```

FileGDB、GeoPackage、KML、GML、DXF 再加：

```xml
<dependency>
    <groupId>com.crhcss.gis</groupId>
    <artifactId>my-gis-ogr</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
```

几何内核是 JTS，投影内核是 proj4j。`my-gis` 自带 Shapefile、GeoJSON、内存工作区，以及 PostGIS、Oracle SDE 的 SQL 方言，不依赖 Spring，也不创建 JDBC 连接。`my-gis-ogr` 由 `ServiceLoader` 注册，并需要本机 `ogr2ogr`。FileGDB 使用 GDAL 的 OpenFileGDB 驱动，且写入要求 GDAL ≥ 3.6。

Spring Boot 宿主使用 `my-gis` 里的 `GisSpatialAutoConfiguration`，配置键见第 14 节。

## 2. 入口

```java
GisEnvironment gis = new GisEnvironmentBuilder().build();
IGeometryFactory geometries = gis.getGeometryFactory();
ISpatialReferenceFactory spatialReferences = gis.getSpatialReferenceFactory();
IWorkspaceFactoryRegistry workspaces = gis.getWorkspaceFactoryRegistry();
IFeatureDataConverter converter = gis.getFeatureDataConverter();
IGeoProcessor processor = gis.getGeoProcessor();
```

`build()` 的返回类型是 `DefaultGisEnvironment`，接口是 `GisEnvironment`。

`GisEnvironmentBuilder` 的配置方法：

| 方法 | 作用 |
|------|------|
| `withSettings(GisSettings)` | 内核标识、Shapefile 编码、插件配置。默认 `GisSettings.defaults()` |
| `withGPEnvironment(GPEnvironment)` | 产出坐标系、面积坐标系、处理范围、中转工作区、内存要素上限。默认上限 `100000` |
| `withAreaSrid(Integer)` | 统计面积使用的投影 EPSG。`null` 或 `≤0` 表示椭球测地面积 |
| `withSqlResolver(IWorkspaceSqlResolver)` | 数据库工作区凭数据源标识向宿主取 `IWorkspaceSql`。不设置时打开数据库工作区抛 503 |
| `withProvider(IGisProvider)` | 显式注入提供者，同标识覆盖 `ServiceLoader` |
| `withoutServiceLoader()` | 只使用显式注入的提供者 |
| `withClassLoader(ClassLoader)` | 指定 `ServiceLoader` 使用的类加载器 |

GDAL 路径不是构建器方法，放在 `GisSettings` 的插件配置里，键为 `ogr.gdal-home`：

```java
GisSettings settings = GisSettings.defaults().withProperty("ogr.gdal-home", "D:/gdal");
GisEnvironment gis = new GisEnvironmentBuilder().withSettings(settings).build();
```

`getProviderStatuses()` 返回 `Map<String, List<ProviderStatus>>`。键是能力类别：`geometry-kernel`、`projection-kernel`、`workspace`、`conversion`、`geoprocessing`。`ProviderStatus` 的字段是 `providerId`、`available`、`message`。某一文件格式 `available=false` 时，该格式打不开，纯 Java 几何与投影仍可用。

### 数据源怎么接到这个环境

`GisEnvironment` 不保存主机、库名、账号或文件路径。同一个环境可以打开下面所有数据源。`build()` 只装配内核和探测通过的工厂；具体数据集在 `getWorkspaceFactoryRegistry().open` 时用 `WorkspaceConnection` 指定。调用方不选择 SQL 方言：`ISQLSyntax` 与 `IApplySqlBuilder` 由打开的工作区在内部使用。第 15 节的三个工具类使用另一份默认运行时，读不到这里的 `GisSettings` 和 `IWorkspaceSqlResolver`。

环境侧只准备三件事：

1. 工厂在 classpath 上，且 `getProviderStatuses()` 的 `workspace` 里该 `providerId` 为 `available=true`。不可用的工厂不会注册，`open` 或 `getFactory` 抛 415。
2. 插件配置放进 `GisSettings`：GDAL 路径、SDE 函数属主、Shapefile 编码。
3. PostGIS 与 Oracle SDE 调用 `withSqlResolver`。连接里只有数据源标识，没有 JDBC URL。宿主按标识返回 `IWorkspaceSql`。未设置时打开这两种工作区抛 503。

| 数据源 | 提供者标识 | 还要准备 | 打开 |
|--------|------------|----------|------|
| Shapefile | `shapefile` | 无。编码可选 | 目录，或一个 `.shp`（工作区取其父目录） |
| FileGDB | `filegdb` | `my-gis-ogr`，本机 `ogr2ogr` 含 OpenFileGDB，并配置 GDAL 路径 | `.gdb` 目录 |
| PostGIS | `postgis` | `IWorkspaceSqlResolver` | `ofDatabase("postgis", dataSource, schema)` |
| Oracle SDE | `oracle-sde` | 同上，另加 SDE 函数属主 | `ofDatabase("oracle-sde", dataSource, schema)` |

「SDE」和「Oracle」是同一个提供者 `oracle-sde`，方言是 ArcSDE 的 ST_Geometry。没有单独的 `sde` 标识，也没有不带 SDE 的 Oracle 工作区。

`dataSource` 的含义由宿主的 `IWorkspaceSqlResolver` 决定：调用方自行实现解析，把 JDBC 地址、用户名、密码留在自己的连接池里。只引用 `my-gis` 时不自带解析器，未提供 `IWorkspaceSqlResolver` 时打开数据库工作区抛 503。

Shapefile 不需要 GDAL。属性编码用 `GisSettings` 的第三个参数，默认 `auto`：先读 `.cpg`，再按 GBK 严格解码，失败再用 UTF-8。显式值交给 `Charset.forName`。

```java
GisSettings settings = new GisSettings(null, null, "GBK", Map.of());
GisEnvironment gis = new GisEnvironmentBuilder().withSettings(settings).build();
IFeatureWorkspace shp = (IFeatureWorkspace) gis.getWorkspaceFactoryRegistry()
        .open(WorkspaceConnection.ofProvider("shapefile", Path.of("D:/data/parcels.shp")));
IFeatureClass parcels = shp.openFeatureClass("parcels");
```

要素类名是文件名去掉扩展名。只给路径、目录里还没有 `.shp` 时没有工厂认领，抛 415。显式指定 `shapefile` 时，目录存在即可，用来新建。

FileGDB 的路径必须以 `.gdb` 结尾，并且是目录。GDAL 未探测到时 `filegdb` 的 `available=false`，打开抛 415；路径不存在抛 404。

```java
GisSettings settings = GisSettings.defaults()
        .withProperty("ogr.gdal-home", "D:/ProgramData/anaconda3/envs/gis311");
GisEnvironment gis = new GisEnvironmentBuilder().withSettings(settings).build();
IFeatureWorkspace gdb = (IFeatureWorkspace) gis.getWorkspaceFactoryRegistry()
        .open(WorkspaceConnection.ofProvider("filegdb", Path.of("D:/data/parcels.gdb")));
```

`ogr.gdal-bin-path` 是 `ogr2ogr` 所在目录，优先于 `ogr.gdal-home`。两者都不配时再查 `PATH`。conda 环境根可以当作 `ogr.gdal-home`。

PostGIS 与 Oracle SDE 共用同一个解析器。`schema` 传 null 表示连接的当前 schema：PostGIS 执行 `current_schema()`，Oracle 执行 `SELECT USER FROM DUAL`。要素类名也可以写成 `schema.table`。PostGIS 只列出 `geometry_columns` 里的表。

```java
IWorkspaceSqlResolver databases = dataSource -> sqlById.get(dataSource);
GisSettings settings = GisSettings.defaults()
        .withProperty("oracle-sde.sde-schema", "SDE")
        .withProperty("sql.write-table-prefix", "tmp_sp_");
GisEnvironment gis = new GisEnvironmentBuilder()
        .withSettings(settings)
        .withSqlResolver(databases)
        .build();
IWorkspaceFactoryRegistry workspaces = gis.getWorkspaceFactoryRegistry();
IFeatureWorkspace postgis = (IFeatureWorkspace) workspaces.open(
        WorkspaceConnection.ofDatabase("postgis", "platform", "public"));
IFeatureWorkspace sde = (IFeatureWorkspace) workspaces.open(
        WorkspaceConnection.ofDatabase("oracle-sde", "18", "GIS"));
```

`oracle-sde.sde-schema` 是 ST_Geometry 函数所在属主，默认 `SDE`，会转成大写后拼进 SQL。Oracle SDE 经能力层建表或插入抛 422。`oracle-sde.oracle-paging` 指定 Oracle 分页模式（`11g` / `12c` / 主版本号数字），未配时按执行器 `databaseMajorVersion()` 自动探测，探测不到按 12c；11g 走 ROWNUM 包裹，12c+ 走 `OFFSET/FETCH`。PostGIS 写入的表名必须带 `sql.write-table-prefix`，默认 `tmp_sp_`。Spring 键见第 14 节。

几何对象不可变，运算一律返回新对象。运行时对象同时实现第 4 节的运算接口，但 `IGeometry` 的声明类型不继承它们，调用前按接口强转。

## 3. 两条路径，不要混用

| 需求 | 调用 | 距离与面积的单位 |
|------|------|------------------|
| 内存里算一个几何 | `ITopologicalOperator`、`IRelationalOperator`、`IProximityOperator`、`IArea`、`ICurve` | 坐标系单位。地理坐标系（度）上 `buffer` 直接 422 |
| 要米或平方米 | `IAreaGeodetic.getAreaGeodetic()`、`IPolycurveGeodetic.getLengthGeodetic()`，或第 12 节图层算子 | 测地面积/长度是平方米、米。算子 `distance`、`tolerance` 是米 |
| 整表或两个图层 | `IGeoProcessor.execute` | 算子内部把地理坐标投到局部横轴墨卡托再按米计算，结果投回源坐标系 |

图层算子 `BUFFER` 的 `distance` 是米，可以作用在地理坐标系上。单几何 `buffer(distance)` 的 `distance` 是坐标系单位，地理坐标系必须先 `project` 到投影坐标系。

## 4. 几何类型

`GeometryType`：`POINT`、`MULTIPOINT`、`POLYLINE`、`RING`、`POLYGON`、`ENVELOPE`、`GEOMETRY_BAG`。`getDimension()` 为 0 / 1 / 2，几何包为 -1。

| 声明类型 | 额外接口 | 说明 |
|----------|----------|------|
| `IPoint` | — | `getX()`、`getY()`；空点坐标为 NaN |
| `IMultipoint` | `IPointCollection` | 多点 |
| `IPolyline` | `IPolycurve`、`IPolycurveGeodetic`、`IGeometryCollection` | 可多部件 |
| `IPolygon` | `IPolycurve`、`IArea`、`IAreaGeodetic` | 可多部件、带洞 |
| `IRing` | `ICurve`、`IPointCollection` | 只能从面取出，不能单独构造 |
| `IEnvelope` | — | 轴对齐矩形，空矩形边界为 NaN |
| 几何包 | `IGeometryCollection` | 工厂不直接构造 |

上述对象在运行时都实现 `ITopologicalOperator`、`IRelationalOperator`、`IProximityOperator`、`ITransform2D`。

`IGeometry`：`getGeometryType()`、`getDimension()`、`getSpatialReference()`、`getEnvelope()`、`isEmpty()`、`project`、`projectEx`。

`IPointCollection`：`getPointCount()`、`getPoint(index)`，下标从 0，越界 400。

`IGeometryCollection`：`getGeometryCount()`、`getGeometry(index)`，越界 400。线的部件是单部件线。

`IPolygon`：`getExteriorRingCount()`、`getExteriorRings()`、`getInteriorRings(exteriorRing)`。传入的外环必须是本对象返回的环，否则 400。

`IEnvelope`：`getXMin/YMin/XMax/YMax()`、`getWidth()`、`getHeight()`、`getCenter()`、`union(IEnvelope)`、`intersect(IEnvelope)`（不相交得到空矩形）、`expand(dx, dy, asRatio)`。`asRatio=true` 时 dx、dy 是相对中心的缩放倍数，`false` 时是每侧外扩的坐标单位。对方坐标系不同时先投影到本对象。

## 5. 构造与序列化

`IGeometryFactory`：

| 方法 | 行为 |
|------|------|
| `createFromWkt(wkt, spatialReference)` | OGC 几何 WKT。`spatialReference` 为 null 时，仅当文本带 `SRID=` 前缀才取编码，否则坐标系未知 |
| `createFromWkb(wkb, spatialReference)` | 小端 ISO WKB。null 时只从 EWKB 的 SRID 取编码 |
| `createFromGeoJson(geoJson, spatialReference)` | GeoJSON 几何对象，不读 Feature 的 properties |
| `createPoint(x, y, spatialReference)` | 点 |
| `createEnvelope(xMin, yMin, xMax, yMax, spatialReference)` | 矩形 |
| `createPolyline(paths, spatialReference)` | 参数类型 `List<double[][]>`。每个 `double[][]` 是一条路径，每个顶点是 `{x, y}` |
| `createPolygon(rings, spatialReference)` | 参数类型同样是 `List<double[][]>`。嵌套环自动识别为洞，环方向不作要求 |
| `exportToWkt` / `exportToWkb` / `exportToGeoJson` | 导出。WKB 不写 SRID |

几何 WKT 与坐标系 WKT 不是同一种文本。坐标系的导入导出见第 8 节，写出的是 ESRI `.prj` 方言。

## 6. 几何计算

### 6.1 平面度量（坐标系单位）

`ICurve`（线、面、环）：

| 方法 | 含义 |
|------|------|
| `getLength()` | 平面长度。面返回周长，含内环 |
| `getFromPoint()` / `getToPoint()` | 多部件时起点取首部件、终点取末部件 |
| `isClosed()` | 所有部件首尾重合 |
| `queryPointAlong(distance, asRatio)` | 沿线定位。`asRatio=true` 时 distance 取 0–1 |

`IPolycurve`（线、面）：`densify(maxSegmentLength)` 使相邻顶点间距不超过给定坐标单位；`generalize(maxAllowableOffset)` 为 Douglas-Peucker 抽稀，容差是坐标单位。

`IArea`（仅面）：`getArea()` 为坐标系单位的平方；`getCentroid()` 可能落在面外；`getLabelPoint()` 保证落在面内。

### 6.2 测地度量（米、平方米）

| 方法 | 声明在 | 返回 |
|------|--------|------|
| `IPolyline.getLengthGeodetic()` | 仅 `IPolyline`（它继承 `IPolycurveGeodetic`） | 椭球面长度，米 |
| `IAreaGeodetic.getAreaGeodetic()` | 仅面 | 椭球面面积，平方米 |

面没有测地长度。`((ICurve) polygon).getLength()` 是平面周长，含内环，单位是坐标系单位。把面强转成 `IPolycurveGeodetic` 会在运行时失败。

投影坐标系先反算到其地理坐标系再算。坐标系未知抛 422。

```java
ISpatialReference cgcs2000 = spatialReferences.createSpatialReference(4490);
IPolygon parcel = (IPolygon) geometries.createFromWkt(polygonWkt, cgcs2000);
double areaSquareMeters = ((IAreaGeodetic) parcel).getAreaGeodetic();
double areaInDegreesSquared = ((IArea) parcel).getArea();
IPolyline road = (IPolyline) geometries.createFromWkt(lineWkt, cgcs2000);
double lengthMeters = road.getLengthGeodetic();
```

`getArea()` 在 4490 上是度的平方。要周长的米数时，先 `project` 到投影坐标系，再对结果调用 `getLength()`。

### 6.3 拓扑运算

`ITopologicalOperator`。另一操作数坐标系不同且双方均已知时，先投影到本对象坐标系再运算。`intersect` 的结果维度取二者较低者。

| 方法 | 含义 | 异常 |
|------|------|------|
| `buffer(distance)` | 缓冲，距离为坐标系单位；端点与拐角为圆角，四分之一圆 8 段 | 地理坐标系 422 |
| `buffer(distance, options)` | 同上，样式见 `BufferOptions` | 参数不完整 400；地理坐标系 422 |
| `boundary()` | 边界 | |
| `clip(envelope)` | 矩形裁切 | |
| `convexHull()` | 凸包 | |
| `cut(cutter)` | 用线切开；未穿过时返回只含自身的单元素列表 | |
| `difference(other)` | 差集 | |
| `intersect(other)` | 交集 | |
| `symmetricDifference(other)` | 对称差 | |
| `union(other)` | 并集 | |
| `constructUnion(geometries)` | 多个几何并集 | |
| `isSimple()` | 是否简单几何 | |
| `simplify()` | 修复为简单几何 | |

负距离只对面有效。`BufferOptions` 是 record：`EndCap` 取 `ROUND`、`FLAT`、`SQUARE`；`Join` 取 `ROUND`、`MITRE`、`BEVEL`；`quadrantSegments` 必须大于 0。三者任一缺失抛 400。常量 `BufferOptions.DEFAULT` 为圆角、圆角连接、8 段。

```java
ISpatialReference projected = spatialReferences.createSpatialReference(4527);
IGeometry shape = parcel.project(projected);
IGeometry buffered = ((ITopologicalOperator) shape).buffer(50);
IGeometry overlap = ((ITopologicalOperator) shape).intersect(other.project(projected));
```

`4527` 是 CGCS2000 三度带 39 带，单位米，所以上面的 `50` 是 50 米。若仍留在 4490 上调用 `buffer(50)`，抛 422，不会按 50 米理解。

### 6.4 空间关系

`IRelationalOperator`。判定相交用 `intersects(other)`。`satisfies(other, relation)` 是十种关系的统一入口，过滤器数字码和专用方法都落到它，避免同一关系两套实现。`spatialEquals` 是空间相等，不是 `Object.equals`。对方坐标系不同时先投影到本对象。

| 方法 | 为 true 的条件 |
|------|----------------|
| `intersects(other)` | 相交，等价于 `satisfies(other, INTERSECTS)` |
| `contains(other)` | 包含 |
| `crosses(other)` | 交叉 |
| `disjoint(other)` | 相离 |
| `overlaps(other)` | 重叠 |
| `touches(other)` | 相接 |
| `within(other)` | 被包含 |
| `spatialEquals(other)` | 空间相等 |
| `covers(other)` | 覆盖 |
| `coveredBy(other)` | 被覆盖 |
| `satisfies(other, relation)` | 符合给定 `SpatialRelation` |
| `relation(other, matrix)` | 符合 DE-9IM 九字模式，例如 `"T*F**F***"` |

`SpatialRelation` 与历史数字码：

| 枚举 | code |
|------|------|
| `INTERSECTS` | 1 |
| `CONTAINS` | 2 |
| `WITHIN` | 3 |
| `DISJOINT` | 4 |
| `TOUCHES` | 5 |
| `CROSSES` | 6 |
| `OVERLAPS` | 7 |
| `EQUALS` | 8 |
| `COVERS` | 9 |
| `COVERED_BY` | 10 |

`SpatialRelation.fromCode(int)` 只接受 1–10，其它值 400。

### 6.5 邻近与仿射

`IProximityOperator`：`returnDistance(other)` 返回本对象坐标系下的距离，不是米；`returnNearestPoint(other)` 返回本对象上离对方最近的点，类型为 `IPoint`。

`ITransform2D`，位移量是坐标单位，返回与本对象同类型的新几何：

| 方法 | 含义 |
|------|------|
| `move(dx, dy)` | 平移 |
| `rotate(origin, radians)` | 绕 origin 逆时针旋转，角度是弧度 |
| `scale(origin, scaleX, scaleY)` | 以 origin 为基准缩放 |

## 7. 空间查询

查询要素类时用 `SpatialFilter`（继承 `QueryFilter`），不要把关系判断写进 SQL。

`QueryFilter`：`setSubFields` 空列表表示全部字段；`setWhereClause(FilterNode)` 为 null 表示不过滤；`setOutputSpatialReference` 为 null 表示保持要素类坐标系；`setOrderBy`；`setOffset`、`setLimit` 均不能为负，`limit=0` 表示不限；`setOidMin`、`setOidMax` 为对象标识闭区间，null 表示该侧不限。

`SpatialFilter`：`setGeometry`、`setSpatialRel`（null 时按 `INTERSECTS`）、`setSpatialRelDescription`、`setIndexSide`。描述串非空时按 DE-9IM 判定，忽略 `spatialRel`。`setIndexSide(SELECTING)` 只对两列几何的 `ST_Intersects` 有效，把对方几何列放在第一参数；默认 `FEATURE_CLASS` 保持要素类几何列在前。缓冲查询由调用方先做缓冲，再把结果设为过滤几何。几何与要素类坐标系不同时，由数据源对齐。

属性条件用 `FilterExpressionParser.parse(String)` 得到 `FilterNode`，空串返回 null，无法解析抛 400。支持 `AND`/`&&`、`OR`/`||`、`NOT`、括号、`=`、`<>`/`!=`、`>`、`>=`、`<`、`<=`、`LIKE`、`IN (...)`、`BETWEEN a AND b`、`IS [NOT] NULL`。列名必须是安全标识符。`parseConditions` 只接受纯 AND，遇到 OR 或 NOT 抛 400。

```java
filter.setWhereClause(FilterExpressionParser.parse("dlmc = '耕地' AND year >= 2020"));
```

## 8. 坐标系与投影

### 8.1 创建

`ISpatialReferenceFactory`：

| 方法 | 行为 |
|------|------|
| `createSpatialReference(code)` | 按 EPSG 编码创建。无法识别抛 422。`900913`、`102100`、`102113` 归一为 `3857` |
| `createFromWkt(wkt)` | 解析 ESRI `.prj`，也接受带 `AUTHORITY` 的 OGC WKT1。无法识别抛 422 |
| `createUnknown()` | 未知坐标系 |
| `createCoordinateFrameTransformation(name, from, to, parameters)` | 两个地理坐标系之间的七参数 |
| `getDefaultGeoTransformations()` | 默认基准转换登记表，`project` 跨基准时查找 |

没有单独的 OGC 坐标系 WKT 读写类。`exportToWkt()` 写出 ESRI 方言，有编码时末尾附 `AUTHORITY`，可直接作为 `.prj`。投影方法无法用该方言表达时抛 422。

`ISpatialReference`：`getFactoryCode()` 自定义坐标系为 0；`getName()`；`isSameAs` 比较编码，双方都无编码时比较定义；`isGeographic()`、`isProjected()`、`isUnknown()`。

`IGeographicCoordinateSystem` 的坐标单位是度，`getDatum()` 返回 `IDatum`。`IDatum.getSpheroid()` 返回 `ISpheroid`：`getSemiMajorAxis()` 单位米，`getInverseFlattening()` 正球体为 0。

`IProjectedCoordinateSystem`：`getGeographicCoordinateSystem()`、`getProjectionName()`、`getMetersPerUnit()`、`getCentralMeridian()`、`getFalseEasting()`、`getFalseNorthing()`、`getScaleFactor()`。

内置可反查命名的地理基准：`4326` WGS84、`4490` CGCS2000、`4214` 北京 54、`4610` 西安 80。其它编码能否创建取决于投影内核，失败即 422，不要假定存在。

### 8.2 单几何投影

```java
IGeometry projected = geometry.project(target);
IGeometry shifted = geometry.projectEx(target, transformation, true);
```

`project` 等价于 `projectEx(target, null, true)`。`target` 为 null 抛 400。与当前坐标系 `isSameAs` 时返回自身。

坐标系必须由本环境的工厂创建，未知坐标系或外部实现的坐标系抛 422。同一地理基准由投影内核换算。基准不同且未传入转换时，查找 `getDefaultGeoTransformations()`；登记表初始为空，未登记则仍交给投影内核，不会自动套用七参数。

`projectEx` 的 `transformation` 只接受 `ICoordinateFrameTransformation`，其它实现抛 422。`forward=false` 使用 `SevenParameters.inverse()`。转换的起点必须与源地理坐标系 `isSameAs`，否则 400。

```java
IGeographicCoordinateSystem wgs84 =
        (IGeographicCoordinateSystem) spatialReferences.createSpatialReference(4326);
IGeographicCoordinateSystem cgcs =
        (IGeographicCoordinateSystem) spatialReferences.createSpatialReference(4490);
SevenParameters parameters = new SevenParameters(dx, dy, dz, rx, ry, rz, scalePpm);
ICoordinateFrameTransformation shift = spatialReferences.createCoordinateFrameTransformation(
        "WGS84_TO_CGCS2000", wgs84, cgcs, parameters);
spatialReferences.getDefaultGeoTransformations().set(shift);
```

`SevenParameters` 的平移单位是米，旋转单位是角秒，`scalePpm` 是 ppm。`IGeoTransformationOperationSet.set` 对同一对地理坐标系后登记者覆盖。`find(from, to)` 若只登记了反向，返回的 `GeoTransformationStep.forward()` 为 false；未登记返回 null。

### 8.3 图层重投影

算子 `REPROJECT` 对整表调用每个几何的 `project`，目标经参数 `targetSpatialReference` 传入，类型为 `ISpatialReference`。跨基准的行为与 8.2 相同。

## 9. 工作区

打开数据一律走 `IWorkspaceFactoryRegistry`，用 `WorkspaceConnection` 描述连接。环境怎么配、各数据源怎么打开，见第 2 节「数据源怎么接到这个环境」。指定 `provider` 时交给该工厂；只给路径时由第一个 `isWorkspace` 为 true 的工厂认领。没有工厂认领抛 415。宿主绑定图层文件用 `factoryForPath`（看 `acceptsPath`，文件可以尚未存在），导出用 `factoryWriting`（看 `canCreate`）。不要在编排层按扩展名写死提供者。KML / GML / DXF 与 GPKG / FileGDB 一样由 OGR 工厂声明。

| 提供者标识 | 来源 | 连接 |
|------------|------|------|
| `shapefile` | `my-gis`，常量 `ShapefileWorkspaceFactory.PROVIDER_ID` | 含 `.shp` 的目录，或直接指向一个 `.shp`（工作区取其父目录） |
| `geojson` | `my-gis`，常量 `GeoJsonWorkspaceFactory.PROVIDER_ID` | 含 `.geojson` 或 `.json` 的目录，或直接指向文件 |
| `memory` | `my-gis` | `WorkspaceConnection.ofMemory(name)` |
| `postgis` | `my-gis`，常量 `PostgisWorkspaceFactoryProvider.PROVIDER_ID` | `WorkspaceConnection.ofDatabase("postgis", dataSource, schema)` |
| `oracle-sde` | `my-gis`，常量 `OracleSdeWorkspaceFactoryProvider.PROVIDER_ID` | 同上，提供者标识用 `oracle-sde` |
| `filegdb` | `my-gis-ogr` | `WorkspaceConnection.ofProvider("filegdb", gdb目录)`，扩展名 `.gdb` |
| `gpkg` | `my-gis-ogr` | 同上，扩展名 `.gpkg` |
| `kml` | `my-gis-ogr` | 扩展名 `.kml`。新建数据集强制 4326，写入的要素会投影过去 |
| `gml` | `my-gis-ogr` | 扩展名 `.gml`，只读 |
| `dxf` | `my-gis-ogr` | 扩展名 `.dxf`，只读 |

```java
IFeatureWorkspace workspace = (IFeatureWorkspace) workspaces.openFromFile(Path.of("D:/data"));
IFeatureClass parcels = workspace.openFeatureClass("parcels");
```

`getFactory(providerId)` 未注册时抛 415。`open` 的目录不存在抛 404。OGR 格式未探测到 GDAL 时，该提供者 `available=false`，不会出现在注册表里。

`IFeatureWorkspace`：`getFeatureClassNames()`、`openFeatureClass(name)`（不存在 404）、`createFeatureClass(name, fields)`（已存在 409）、`nameExists(name)`。`fields` 必须恰好有一个 `FieldType.GEOMETRY` 字段，否则 400。缺 `OID` 时，内存、文件和数据库工作区都会在创建时补一个 `FID` 字段。传入的 `Fields` 本身不会被改写，补上的字段在创建后的要素类上。

`IFeatureClass`：`getFields()`、`getShapeType()`、`getShapeFieldName()`、`getOIDFieldName()`（没有对象标识时 null）、`featureCount(filter)`（filter 为 null 表示全部，分页不参与计数）、`search(filter)`、`createFeatureBuffer()`、`insert()`。

`search` 返回 `IFeatureCursor`。`nextFeature()` 结束返回 null，用完必须 `close()`。`IFeature`：`getOID()`、`getShape()`（空几何为 null）、`getFields()`、`getValue(index)`、`getValue(fieldName)`（字段不存在 400）、`getAttributes()`。

写入：

```java
Fields fields = Fields.of(
        Field.ofString("dlmc", 50),
        Field.ofGeometry("shape", new GeometryDef(GeometryType.POLYGON, cgcs2000)));
IFeatureClass created = workspace.createFeatureClass("tmp_sp_parcel", fields);
IFeatureBuffer buffer = created.createFeatureBuffer();
buffer.setValue("dlmc", "耕地");
buffer.setShape(parcel);
try (IFeatureInsertCursor cursor = created.insert()) {
    cursor.insertFeature(buffer);
}
```

`insertFeature` 在几何坐标系与要素类不同时先投影再写入。几何类型不符或字段值非法抛 400。`close()` 会 `flush()`。

`FieldType`：`OID`、`SMALL_INTEGER`、`INTEGER`、`BIG_INTEGER`、`SINGLE`、`DOUBLE`、`STRING`、`DATE`、`GEOMETRY`。`Field.of(name, type)` 建可空属性字段；`Field.ofString(name, length)` 建字符串；`Field.ofGeometry(name, geometryDef)` 建几何字段。`Fields.of(Field...)` 要求字段名不重复（大小写不敏感），重复抛 400。

## 10. 数据库执行器

能力层不创建 JDBC 连接。宿主实现 `IWorkspaceSqlResolver`：

```java
IWorkspaceSql resolve(String dataSource);
```

`dataSource` 是 `WorkspaceConnection.ofDatabase` 的第二个参数。数据源不存在抛 404，不可用抛 503。未调用 `withSqlResolver` 时，打开 `postgis` 或 `oracle-sde` 抛 503。

`IWorkspaceSql`：

| 方法 | 行为 |
|------|------|
| `execute(sql)` | DDL，无返回值 |
| `update(sql, args)` | DML，返回影响行数。参数按列表顺序绑定 |
| `batchUpdate(sql, batchArgs)` | 同一语句多组参数。默认逐条 `update` |
| `queryLong(sql, args)` | 首行首列 long，无结果返回 0 |
| `queryDouble(sql, args)` | 首行首列 double，NULL 或无结果返回 0 |
| `queryString(sql, args)` | 首行首列字符串，无结果返回 null |
| `queryForList(sql, args, maxRows)` | 多行。`maxRows <= 0` 表示不限，调用方自己控制上限 |
| `databaseMajorVersion()` | 库主版本号（如 Oracle 11 / 12）。默认实现返回 null；返回 null 时方言按默认版本处理 |

宿主绑定 `List<Object>` 参数时统一调用 `com.crhcss.gis.datasource.sql.JdbcArgsBinder`：

```java
jdbc.query(sql, (PreparedStatementSetter) ps -> JdbcArgsBinder.bind(ps, args), rowMapper);
jdbc.update(sql, (PreparedStatementSetter) ps -> JdbcArgsBinder.bind(ps, args));
```

绑定规则：

| 参数 | 非 Oracle | Oracle |
|------|-----------|--------|
| `String` ≤ 4000 字节 | `setObject` | `setObject` |
| `String` > 4000 字节 | `setObject` | `setStringForClob`（ojdbc）或 `setClob(Reader)` |
| `byte[]`（WKB，非空） | `setObject` | `setBlob`，命中 `SDE.ST_Geometry(blob, srid)` 的 WKB 重载 |
| 其它 | `setObject` | `setObject` |

非 Oracle 一律保持宿主的 `setObject` 语义，本适配器不改写其类型推断；只有 Oracle 才按长度切换到 CLOB / BLOB。

调用方不需要判断 WKT / GeoJSON 字符串长度。

性能口径：

- 长度判断走常数时间快路径：字符数 > 4000 直接判定超限，≤ 1333 必然不超限，只有中间区间逐字符累计 UTF-8 字节数，且超限即返回，不分配字节数组。
- Oracle 下 `byte[]` 一律 `setBlob`。WKB 是二进制导出，比 WKT 文本导出快一个数量级（同机 1 万顶点实测约 22 倍），所以 Oracle 几何链路只导出 WKB，不额外算一份 WKT。
- `bind(ps, args, Boolean oracle)` 可直接传入是否 Oracle，省去每批一次的连接元数据探测；只有字符串 / 二进制参数才会触发探测，纯数值参数不访问元数据。

Oracle SDE 的查询几何（`ISqlDialect.shapeArgument`）和算子几何（`OracleSql`）都以 WKB 绑定；只有文本输出和关系描述仍用 WKT。Oracle 的 WKB 重载依赖 ArcSDE 版本，上线前需在目标库验证 `SDE.ST_Geometry(blob, srid)` 可用。

Oracle SDE 只读。经能力层建表或插入抛 422，提示改用库内下推或其他数据源承接结果。SDE 函数属主由设置项 `oracle-sde.sde-schema` 指定，默认 `SDE`。

Oracle SDE 分页支持 11g 与 12c+：12c+ 用 `OFFSET ? ROWS FETCH NEXT ? ROWS ONLY`，11g 自动改用三层 ROWNUM 包裹（优化器走 COUNT STOPKEY，与 12c 分页效率同级）。模式判定优先级：设置项 `oracle-sde.oracle-paging`（值 `11g` / `12c` / 主版本号数字）显式指定，否则按执行器 `databaseMajorVersion()` 探测，都拿不到按 12c。`limit = 0` 且 `offset = 0` 表示不分页，两种模式都原样输出；查询游标内部仍按页取数（每页 500 行），对调用方透明。

数据库写入的表名必须以 `sql.write-table-prefix` 开头，默认 `tmp_sp_`。值为 `*` 时不限制。不符合抛 400。PostGIS 未加引号的标识符会折成小写，建表列名使用小写。`schema` 传 null 表示连接的当前 schema。

几何列的库内文本输出：`ISqlDialect.shapeToWkt(columnRef)` 返回 SELECT 里把几何列转 WKT 文本的表达式，`shapeToGeoJson(columnRef)` 同理转 GeoJSON。PostGIS 两者都支持（`ST_AsText` / `ST_AsGeoJSON(…, 7)`，7 位小数与算子预览同口径）；Oracle SDE 只支持 WKT（`SDE.ST_AsText`），GeoJSON 抛 422——SDE 没有 `ST_AsGeoJSON`，与算子预览通道的口径一致。默认实现直接 422，新增数据源按库能力覆盖。

## 11. 数据转换

数据集用 `FeatureClassName` 表示，它是 record：`FeatureClassName(IPropertySet workspace, String name)`。没有 `of` 工厂方法。作为输出时，工作区连接必须带 `provider`，由它决定目标格式。名称为空抛 400。

```java
FeatureClassName source = new FeatureClassName(WorkspaceConnection.ofFile(Path.of("D:/data")), "parcels");
FeatureClassName target = new FeatureClassName(
        WorkspaceConnection.ofProvider("shapefile", Path.of("D:/out")), "tmp_sp_parcels");
QueryFilter filter = new QueryFilter();
filter.setWhereClause(FilterExpressionParser.parse("dlmc = '耕地'"));
filter.setOutputSpatialReference(spatialReferences.createSpatialReference(4527));
ConversionResult result = converter.convertFeatureClass(source, filter, target, null, null, null);
long count = result.featureCount();
```

`convertFeatureClass(input, filter, output, outputGeometryDef, outputFields, cancel)`：

| 参数 | null 时的含义 |
|------|----------------|
| `filter` | 全部要素。非空时，过滤器的输出坐标系就是目标坐标系 |
| `outputGeometryDef` | 沿用输入几何类型，坐标系取过滤器或输入 |
| `outputFields` | 沿用输入全部属性字段（不含几何与 OID）。非空时按字段名从输入取值，输入没有的字段写空 |
| `cancel` | 不可取消。需要取消时传入 `ITrackCancel`，执行中轮询 `isContinue()` |

输出工作区不存在时自动创建。输出要素类已存在抛 409。目标格式未注册或无法承载输入几何抛 415。输入不存在抛 404。

`appendFeatures(input, filter, output, selecting, replaceRows, cancel)` 把输入追加到已经存在的同库要素类，不建表、不改列。目标不存在抛 404。跨数据源、坐标系或几何类型不一致抛 422。`selecting` 非空时只写入与该要素类相交的要素，参数顺序由过滤器的 `indexSide` 决定。`replaceRows` 为 true 时先删除再插入，两条语句在同一事务内，插入失败则回滚。文件、内存数据源不走这条路径。

`ConversionResult` 的字段：`output`、`featureCount`（成功写入数）、`invalidObjects`（跳过的坏要素）、`fieldErrors`（目标格式导致的字段改名）、`isCancelled`。单个坏要素不中断整批。

`validate(input, output)` 不执行，返回 `GPMessages`。`GPMessage` 含 `severity`（`INFORMATIVE`、`WARNING`、`ERROR`）和 `description`。转换按游标写出，不使用 `scratchWorkspace`，也不受 `maxInMemoryFeatures` 限制。

## 12. 图层空间分析

```java
FeatureClassName source = new FeatureClassName(
        WorkspaceConnection.ofDatabase("postgis", "dj_drone", "public"), "parcels");
FeatureClassName zones = new FeatureClassName(source.workspace(), "zones");
SpatialOpRequest request = new SpatialOpRequest();
request.setOperator(SpatialOperator.INTERSECT);
request.setInput(GPInput.of(source, filter));
request.setOperand(GPInput.of(zones, null));
request.setOutput(new FeatureClassName(source.workspace(), "tmp_sp_overlap"));
OpResult result = processor.execute(request, null);
```

`execute(request, cancel)` 的 `cancel` 为 null 表示不可取消，也可以传 `ITrackCancel.NEVER`。

`GPInput.of(IGeometry)` 是内存几何，`of(FeatureClassName)` 是整表，`of(name, filter)` 是带过滤的表。几何或数据集为 null 抛 400。`setOutput(null)` 时 `isPreview()` 为 true，要素在 `OpResult.preview()`，条数受 `setPreviewLimit` 限制，默认 `1000`。

`operandCount` 与是否要操作数：

| 条件 | 要求 |
|------|------|
| `isBinary()` 为 true（`operandCount == 2`） | 必须 `setOperand`，几何或图层均可，否则 400 |
| `MERGE`、`SPATIAL_JOIN` | `operandCount` 是 0，但必须是图层操作数（`GPInput.OfDataset`），不能是单个几何 |
| 其余 `operandCount == 0` | 不要求操作数。统计型若带了操作数，只统计与该操作数相交的要素 |

调度按工具提供者的优先级，取第一个 `canExecute` 为 true 的实现。数据库下推优先于内存。内存通道读入的要素数超过 `GPEnvironment.maxInMemoryFeatures` 时抛 422。此时若 `scratchWorkspace` 已配置且带 `provider`，会先把输入复制到该工作区再重选工具；中转后仍然只有内存工具（中转目标不能下推）同样抛 422。未配置 `scratchWorkspace` 时不会自动中转。`GPEnvironment` 是 record，字段依次为 `outputSpatialReference`、`areaSpatialReference`、`extent`、`scratchWorkspace`、`maxInMemoryFeatures`。

库内结果表名受第 10 节写入前缀约束。源表已有 `gid` 列时，PostGIS 下推会先删除该列再重建 `gid BIGSERIAL`。服务入参 `SpatialOpParam` 用 `targetLayerId` 指定已有目标图层，`replaceRows` 控制是否先清空，`indexSide` 传给输入过滤器。算子仍先写入 `tmp_sp_`，再由 `appendFeatures` 追加到目标图层并只删除临时表。算子为空且带 `targetLayerId` 时直接追加，不经过 `IGeoProcessor`。

`OpResult` 字段：`inCount`、`outCount`、`areaTotal`、`elapsedMs`、`output`、`preview`、`rows`、`messages`、`isCancelled`。失败抛 `GisException`，不返回半成品。`areaTotal` 只由统计型算子填写，单位见下表；产出型不要把它当成结果面积。预览要素在 `preview`，分组行在 `rows`。`validate(request)` 返回 `GPMessages`，不执行。`listTools(FeatureClassName)` 返回该输入上可用的 `SpatialOperator` 列表。`getEnvironment()` 返回当前 `GPEnvironment`。

参数用 `request.setParam(key, value)` 写入，用 `getParams()` 读取。没有按类型取值的 `getParam`。常量与校验：

| 常量 | 键 | 谁读取 | 约束 |
|------|----|--------|------|
| `P_DISTANCE` | `distance` | `BUFFER`、`BATCH_BUFFER` 必填；`NEAR` 可选 | 大于 0，单位米。缺必填项 400 |
| `P_TOLERANCE` | `tolerance` | `SIMPLIFY` 必填 | 大于 0，单位米 |
| `P_TARGET_SPATIAL_REFERENCE` | `targetSpatialReference` | `REPROJECT` 必填 | 已知的 `ISpatialReference` |
| `P_GROUP_BY` | `groupBy` | `STAT_GROUP` 必填，`DISSOLVE` 可选 | `List<String>` 或逗号分隔字符串。分组统计为空则 400 |
| `P_STAT_AGG` | `statAgg` | `STAT_GROUP` 可选 | `函数:字段`，函数为 count、sum、avg、min、max。结果列名为 `函数_字段` 全小写 |
| `P_JOIN_MODE` | `joinMode` | `SPATIAL_JOIN` | `all`（默认）或 `first`，其它值 400 |
| `P_NEAR_LIMIT` | `nearLimit` | `NEAR` | 正整数，默认 10，大于 500 时按 500 |
| `P_RESULT_FIELDS` | `resultFields` | 当前算子不读取 | 设置它不会裁剪结果字段 |

`BUFFER`、`SIMPLIFY`、`NEAR` 的米制距离由 `MetricFrame` 处理：投影坐标系按 `getMetersPerUnit()` 换算；地理坐标系先投到以要素中心经度（取整度）为中央经线的横轴墨卡托，算完再投回。PostGIS 的缓冲、捕捉、偏移、简化容差和最近邻距离使用同一组投影参数。文件通道在地理坐标系上对这些距离算子返回 422。单几何 `buffer(distance)` 在地理坐标系上仍直接 422。

二元叠加在内存通道把操作数的全部几何并成一个再运算。`INTERSECT`、`CLIP`、`UNION`、`SYM_DIFFERENCE` 只保留与操作数相交的要素。`DIFFERENCE`、`ERASE` 保留不相交要素的原几何。`INTERSECT` 与 `CLIP` 的结果维度取输入和操作数中较低者。

| 算子 | category | operandCount | 结果 |
|------|----------|--------------|------|
| `STAT_COUNT` | 1 | 0 | 与操作数相交的要素数。无操作数则计全部。内存通道 `inCount` 是输入行数，`outCount` 是命中数；SQL 通道两者都是命中数 |
| `STAT_AREA` | 1 | 0 | `areaTotal`。`area-srid ≤ 0` 时为椭球平方米；指定投影时为该坐标系下的平面面积；坐标系未知时为平面面积 |
| `STAT_GROUP` | 1 | 0 | `rows` 为分组行，固定列 `intersect_count`、`area_total`，另加聚合列。内存通道 `outCount` 是命中要素数；SQL 通道 `outCount` 是分组行数，`inCount` 是各组 `intersect_count` 之和 |
| `BUFFER` | 2 | 1 | 按米缓冲 |
| `SIMPLIFY` | 2 | 1 | 按米容差做 Douglas-Peucker |
| `MAKE_VALID` | 2 | 1 | 调用 `simplify()` |
| `CENTROID` | 2 | 1 | 面内点 |
| `REPROJECT` | 2 | 1 | 对每个几何调用 `project` |
| `DISSOLVE` | 2 | 1 | `groupBy` 为空时整表并成一个要素 |
| `INTERSECT` | 2 | 2 | 求交，只留相交要素 |
| `CLIP` | 2 | 2 | 裁切，保留源属性 |
| `UNION` | 2 | 2 | 与操作数做几何并，保留源属性。不是表追加 |
| `DIFFERENCE` | 2 | 2 | 源减操作数 |
| `ERASE` | 2 | 2 | 与 `DIFFERENCE` 相同的图层语义 |
| `SYM_DIFFERENCE` | 2 | 2 | 对称差 |
| `NEAR` | 2 | 2 | 按米制距离取最近 N 个，保留源几何与属性，追加 `near_distance`（米）。可选 `distance` 为最大搜索距离（米）。输入已有 `near_distance` 列则 400 |
| `MERGE` | 3 | 0 | 两个同几何类型、同属性结构的图层追加。结构不一致在执行期失败。必须是图层操作数 |
| `BATCH_BUFFER` | 3 | 0 | 与 `BUFFER` 相同的米制缓冲，按整表调度 |
| `SPATIAL_JOIN` | 3 | 0 | 按相交挂接操作数属性，字段名前缀 `oj_`。`all` 每个匹配一行，`first` 只留第一个。没有匹配的输入不输出。几何保持输入。`producesGeometry()` 对它返回 false |

`getCategory()`：1 统计、2 产出、3 图层级。`producesGeometry()` 对三个统计算子和 `SPATIAL_JOIN` 为 false。`getLabel()`、`getArcgisName()` 只用于展示。

## 13. 异常

统一 `GisException`，`getCode()`：

| 常量 | 值 | 能力层里的典型条件 |
|------|----|--------------------|
| `BAD_REQUEST` | 400 | 参数缺失、WKT 无法解析、过滤表达式非法、字段越界、空间关系码不是 1–10、缓冲参数不完整、基准转换方向不匹配、库表名不带写入前缀、输出连接未指定 provider |
| `FORBIDDEN` | 403 | 能力层本身不抛。业务服务用它拒绝无权访问的作业 |
| `NOT_FOUND` | 404 | 工作区、要素类或数据源不存在 |
| `CONFLICT` | 409 | 要素类已存在 |
| `PAYLOAD_TOO_LARGE` | 413 | 请求超出规模限制 |
| `UNSUPPORTED_FORMAT` | 415 | 没有工厂认领，或目标格式无法承载该几何 |
| `CRS_UNRESOLVED` | 422 | 坐标系无法识别或未知 |
| `UNSUPPORTED_OPERATION` | 422 | 与上一行数值相同。地理坐标系上直接 `buffer`、不支持的基准转换、Oracle SDE 写入、没有通道能执行算子 |
| `SERVER_ERROR` | 500 | 未预期的内部错误，例如创建目录失败 |
| `CAPABILITY_MISSING` | 503 | 指定内核不可用，或数据库执行器未注入 |

`422` 同时对应两个常量。判断时比较数值，或同时接受这两个常量。

## 14. Spring 配置

自动配置类 `GisSpatialAutoConfiguration` 注册 `GisEnvironment`，配置前缀 `mygis`（即 `mygis.*`）。它只在宿主为 Spring Boot 且引入 `my-gis` 时生效；能力层核心本身零 Spring 依赖，非 Spring 宿主直接 `new GisEnvironmentBuilder().build()` 即可。

| 键 | 写入位置 |
|----|----------|
| `work-dir` | 宿主统一工作目录根。下发为 `ogr.work-dir` 与 `ogr.gp-work-dir`；未配置时解析临时文件回退系统临时目录 |
| `file-roots` | 属性 `raster.file-roots`，文件数据集根目录 |
| `job.statement-timeout-seconds` | 属性 `job.statement-timeout-seconds`，语句超时秒数 |
| `oracle.spatial-index` | Oracle SDE 空间索引参数 |
| `gdal-home` | `GisSettings` 属性 `ogr.gdal-home` |
| `gdal-bin-path` | 属性 `ogr.gdal-bin-path` |
| `gdal-native-path` | 属性 `ogr.gdal-native-path` |
| `sde-schema` | 属性 `oracle-sde.sde-schema`，默认 `SDE` |
| `oracle-paging` | 属性 `oracle-sde.oracle-paging`。Oracle 分页模式：`11g` / `12c` / 主版本号数字；未配按连接自动探测，探测不到按 `12c` |
| `platform-engine` | 方言工厂。表没有独立数据源时使用，取值 `postgis` 或 `oracle-sde`；不配置则 422 |
| `geometry-kernel` | `GisSettings.geometryKernel`，空则按优先级自动选择 |
| `projection-kernel` | `GisSettings.projectionKernel` |
| `shapefile-charset` | `GisSettings.shapefileCharset`，默认 `auto`（先读 `.cpg`，再探测） |
| `area-srid` | `withAreaSrid`。默认 `0`，即椭球平方米 |
| `max-in-memory-features` | `GPEnvironment.maxInMemoryFeatures`，默认 `100000` |

`sql.write-table-prefix` 不在自动配置的绑定范围内。需要放宽库表写入时，自行 `GisSettings.withProperty("sql.write-table-prefix", "*")` 后 `withSettings`。

GDAL 可执行文件的查找顺序：`gdal-bin-path`（`ogr2ogr` 所在目录）优先于 `gdal-home`。`gdal-home` 是安装根，conda 环境根可用，程序会在其下查找 `Library/bin` 或 `bin`。两者都没配时再查 `PATH`。FileGDB 等格式走 `ogr2ogr` 命令行，不要求本机有 `gdalalljni`。`gdal-native-path` 只在使用 JNI 绑定的探测路径时才需要。

宿主若提供 `IWorkspaceSqlResolver` Bean，自动配置会注入。没有该 Bean 时，几何与文件工作区可用，数据库工作区打开抛 503。能力层不内置任何具体数据源解析器；`dataSource` 标识到 JDBC 连接的映射由宿主实现（含连接池与凭据）。

```yaml
mygis:
  gdal-home: D:/ProgramData/anaconda3/envs/gis311
  sde-schema: SDE
  oracle-paging: 11g
  platform-engine: postgis
  shapefile-charset: auto
```

`gdal-home` 只影响 FileGDB 等 OGR 格式。`sde-schema` 与 `oracle-paging` 只影响 `oracle-sde`。`shapefile-charset` 只影响 Shapefile 的 `.dbf`。`platform-engine` 只决定表在平台库、没有独立数据源时用哪一种方言。数据库连接仍由 `IWorkspaceSqlResolver` 和 `WorkspaceConnection.ofDatabase` 决定。

## 15. 快速调用

三个工具类在 `com.crhcss.gis.util`，随 `my-gis` 发布。它们内部使用进程内唯一的默认运行时（`GisEnvironmentBuilder` 的 `ServiceLoader` 装配），调用方不传入工厂、转换器或工作区。几何为 null 抛 400。对象不是对应运算接口时抛 422。

`GeometryUtils` 仍负责关系、叠加和度量，方法见下表。投影可以直接给目标 WKID 或坐标系 WKT：

```java
boolean isOverlap = GeometryUtils.intersects(parcel, road);
IGeometry buffered = GeometryUtils.buffer(GeometryUtils.project(parcel, 4527), 50);
```

`project(geometry, 4527)` 的 `4527` 是 CGCS2000 三度带 39 带，单位米，所以后面的 `50` 是 50 米。`project(geometry, target)` 的文本是 WKID、`EPSG:4527`，或 `+proj=` 参数串，不是坐标系 WKT。`project(geometry, ISpatialReference)` 与 `projectEx` 仍保留，给已经拿到坐标系对象的调用方。

| 方法 | 含义 |
|------|------|
| `intersects` / `contains` / `within` / `disjoint` / `crosses` / `overlaps` / `touches` / `spatialEquals` / `covers` / `coveredBy` | 空间关系 |
| `buffer(geometry, distanceInCrsUnits)` | 坐标系单位。地理坐标系仍 422 |
| `intersect` / `union` / `difference` / `symmetricDifference` | 两个几何的叠加结果 |
| `union(Iterable)` | 多个几何合并。只有一个时返回该对象 |
| `selectIntersects(subject, candidates)` | 返回与 subject 相交的候选，保持原顺序 |
| `clip` / `convexHull` / `boundary` / `simplify` | 同 `ITopologicalOperator` |
| `areaInCrsUnits` / `areaSquareMeters` | 仅面。前者是坐标系单位的平方，后者是平方米 |
| `centroid` | 仅面的质心，可能落在面外 |
| `labelPoint` | 仅面的面内点 |
| `center` | 外接矩形中心，点、线、面都可用 |
| `extent` | 四至，返回 `IEnvelope`（`xMin`、`yMin`、`xMax`、`yMax`）。空几何的边界为 NaN |
| `lengthInCrsUnits` / `lengthMeters` | 平面长度对线、面、环有效。米只对线 |
| `distanceInCrsUnits` | 左操作数坐标系下的距离，不是米 |
| `project(geometry, wkid)` / `project(geometry, text)` | 按 WKID，或按 WKID 文本 / `EPSG:` 编码 / `+proj=` 参数串投影。不接收 WKT |

`SpatialReferenceUtils` 的入参只有 WKID 和文本：

| 方法 | 入参 | 结果 |
|------|------|------|
| `fromWkid(wkid)` | EPSG 编码 | `ISpatialReference`。无法识别 422 |
| `fromText(text)` | `4490`、`EPSG:4490`，或 `+proj=` 参数串 | 同上。GEOGCS / PROJCS 等 WKT 直接 400 |
| `geographicOf(wkid)` / `geographicOf(text)` | 编码或上述空间参考字符串 | 地理坐标系；投影坐标系返回其基准面；未知 422 |
| `registerFrame(name, fromWkid, toWkid, parameters)` | 名称、两端地理 WKID、七参数文本 | 无返回值，写入默认登记表 |

坐标系 WKT（`.prj`）仍由 `ISpatialReferenceFactory.createFromWkt` 解析，不走这个快捷入口。

`parameters` 固定为 `dx,dy,dz,rx,ry,rz,scalePpm`，逗号分隔共 7 项。平移单位米，旋转单位角秒，尺度单位 ppm。缺项、非数字，或任一端不是地理坐标系，抛 400。登记后，`GeometryUtils.project` 跨基准会使用这张表。

`ConversionUtils` 把几何写成四种形式，或从文本读回：

| 方法 | 结果 |
|------|------|
| `toWkt(geometry)` / `fromWkt(wkt)` | OGC 几何 WKT。`fromWkt` 不带编码时坐标系未知，除非文本自带 `SRID=` |
| `fromWkt(wkt, wkid)` | 读入并指定 WKID |
| `toGeoJson(geometry)` / `fromGeoJson(geoJson)` / `fromGeoJson(geoJson, wkid)` | GeoJSON 几何对象，不是 Feature |
| `toShapefile(geometry, directory, layerName)` | 在目录下新建 `layerName.shp` 并写入一个要素。返回 `.shp` 路径。图层名不含扩展名，已存在 409 |
| `toFileGdb(geometry, gdbPath, layerName)` | 写入 `.gdb` 目录中的图层，目录不存在则创建。返回 `gdbPath`。无 FileGDB 提供者时 415，GDAL 不可用时 503 |

```java
IGeometry parcel = ConversionUtils.fromWkt(wkt, 4490);
String json = ConversionUtils.toGeoJson(parcel);
String shp = ConversionUtils.toShapefile(parcel, "D:/out", "parcel");
String gdb = ConversionUtils.toFileGdb(parcel, "D:/out/parcels.gdb", "parcel");
```

## 16. 稳定边界

第三方依赖这些公开类型：

- `com.crhcss.gis.model` 下的接口、枚举、`GisException`、`FilterExpressionParser`
- `geometry`：`IGeometry` 及运算接口、`SpatialRelation`、`IGeometryFactory`
- `geodatabase`：`IFeatureClass`、`IFeature`、`WorkspaceConnection`、`FeatureClassName`、`Field`、`Fields`、`GeometryDef`
- `geodatabase.filter`：`QueryFilter`、`SpatialFilter`
- `geoprocessing`：`IGeoProcessor`、`SpatialOpRequest`、`GPInput`、`OpResult`、`SpatialOperator`
- `conversion`：`ConversionResult`、`IFeatureDataConverter`

根包里曾经的服务式 `IGeometry`、`IFeatureClass`、`GeometryRequest`、`SpatialFilter` 已删除，不要再从 `com.crhcss.gis.model` 根包按这些名字导入。`GeometryUtils` 是对几何运算接口的快捷调用，算法仍在几何对象上。
- `com.crhcss.gis.util` 的 `GeometryUtils`、`SpatialReferenceUtils`、`ConversionUtils`
- `com.crhcss.gis.runtime` 的 `GisEnvironmentBuilder`、`DefaultGisEnvironment`、`GisSettings`
- 提供者标识常量：`ShapefileWorkspaceFactory.PROVIDER_ID`、`GeoJsonWorkspaceFactory.PROVIDER_ID`、`PostgisWorkspaceFactoryProvider.PROVIDER_ID`、`OracleSdeWorkspaceFactoryProvider.PROVIDER_ID`

`getGeometryFactory()` 的声明类型是 `IGeometryFactory`。`GeometryEnvironment.toJts` 与 `wrap` 只在几何包内可见，业务代码拿不到 JTS 几何。

`com.crhcss.gis.util` 以外的 `com.crhcss.gis` 类，以及 `my-gis-ogr` 里的驱动实现，可随版本调整。文件格式通过 `ServiceLoader` 发现，调用方用提供者标识或 `ConversionUtils` 打开，不引用驱动类。`IGeometryKernel` 仍用 JTS `Geometry` 在内核之间交换，这样默认路径不用把坐标写成 WKB 再解析；它不是上面的稳定业务 API。

新增文件格式实现 `com.crhcss.gis.spi.IWorkspaceFactoryProvider`，并注册到 `META-INF/services`。投影内核的交换类型是 `CrsDescriptor`，不是 proj4j 或 GDAL 的坐标系对象。
