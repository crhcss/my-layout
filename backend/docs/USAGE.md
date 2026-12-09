# my-gis 后端使用说明（第三方 / AI 读取）

> 版本 `1.0.0-SNAPSHOT`（tag `be-v1.0.0-SNAPSHOT`）
> 接口与类型细节见同目录 [API.md](API.md)；本文只讲**怎么拿到、怎么跑起来、怎么避坑**。

## 1. 这是什么

`my-gis` 是 GIS 能力层的 Java 库，提供几何内核、空间参考、工作区、数据转换与空间算子。
两个 jar：

| jar | 能力 | 何时需要 |
|-----|------|----------|
| `my-gis-1.0.0-SNAPSHOT.jar` | 图形解析、矢量读写、空间方言与算子；纯 Java，零 Spring、零 JDBC 连接 | 只要几何 / 投影 / 空间算子就够 |
| `my-gis-ogr-1.0.0-SNAPSHOT.jar` | GDAL/OGR 文件数据集：FileGDB / SHP / GeoJSON | 需要读写文件型数据集 |

## 2. 获取 jar

```bash
# gitee 公开仓（推荐，国内链路稳）
git clone --depth 1 --branch main https://gitee.com/crhcss/my-pub-rep.git
cp my-pub-rep/backend/1.0.0-SNAPSHOT/*.jar libs/

# GitHub（同源，目录结构相同）
git clone --depth 1 --branch main https://github.com/crhcss/my-layout.git
cp my-layout/backend/1.0.0-SNAPSHOT/*.jar libs/
```

锁定版本时用 tag：`git clone --branch be-v1.0.0-SNAPSHOT ...`。

## 3. Maven 坐标

```xml
<dependency>
    <groupId>com.crhcss.gis</groupId>
    <artifactId>my-gis</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
<dependency>
    <groupId>com.crhcss.gis</groupId>
    <artifactId>my-gis-ogr</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
```

`backend/pom.xml` 是聚合父 POM，可直接作为依赖版本管理参考（JTS / proj4j / Spring Boot 版本都在里面）。

## 4. 运行环境

| 项 | 要求 | 说明 |
|----|------|------|
| JDK | 21+ | 父 POM `maven.compiler.release=21` |
| Spring Boot | 3.3.x（可选） | 仅 `com.crhcss.gis.autoconfigure` 使用；核心本身零 Spring，非 Spring 宿主直接 `new GisEnvironmentBuilder().build()` |
| GDAL | 仅 `my-gis-ogr` 需要 | FileGDB 走 `ogr2ogr` 命令行；用 JNI 绑定时 `gdalalljni` 版本必须与 jar 严格一致 |

## 5. 快速开始

```java
// 1) 非 Spring 宿主：直接构建环境
GisEnvironment gis = new GisEnvironmentBuilder().build();
IGeometryFactory geometries = gis.getGeometryFactory();
ISpatialReferenceFactory spatialReferences = gis.getSpatialReferenceFactory();

// 2) Spring Boot 宿主：引入 my-gis 后自动装配 GisEnvironment Bean，无需手写
```

完整入口、几何类型、度量单位、工作区、转换、异常码见 [API.md](API.md) 第 2、4、6、9、11、13 节。

## 6. 配置项（前缀 `mygis`）

配置来自 Spring `Environment`；非 Spring 宿主改用 `GisSettings.withProperty(...)`。

| 键 | 作用 | 缺省 |
|----|------|------|
| `mygis.work-dir` | 宿主统一工作目录根；下发为 `ogr.work-dir` 与 `ogr.gp-work-dir` | 未配置时解析临时文件回退系统临时目录 |
| `mygis.file-roots` | 文件数据集根目录（`raster.file-roots`） | 无 |
| `mygis.job.statement-timeout-seconds` | 语句超时秒数 | 无 |
| `mygis.gdal-home` | GDAL 安装根（conda 环境根可用） | 无 |
| `mygis.gdal-bin-path` | `ogr2ogr` 所在目录，优先级高于 `gdal-home` | 无 |
| `mygis.gdal-native-path` | JNI 库目录，仅 JNI 绑定时需要 | 无 |
| `mygis.sde-schema` | Oracle ST_Geometry 函数属主 | `SDE` |
| `mygis.oracle-paging` | Oracle 分页模式 `11g` / `12c` / 主版本号 | 自动探测，探测不到按 `12c` |
| `mygis.oracle.spatial-index` | Oracle SDE 空间索引参数 | 无 |
| `mygis.platform-engine` | 表在平台库无独立数据源时的方言：`postgis` / `oracle-sde` | 不配则 422 |
| `mygis.geometry-kernel` | 几何内核提供者 | 按优先级自动选择 |
| `mygis.projection-kernel` | 投影内核提供者 | 按优先级自动选择 |
| `mygis.shapefile-charset` | Shapefile `.dbf` 编码 | `auto`（先读 `.cpg`，再探测） |
| `mygis.area-srid` | 统计面积所用投影 EPSG；`0` 为椭球平方米 | `0` |
| `mygis.max-in-memory-features` | 内存要素上限 | `100000` |

```yaml
mygis:
  work-dir: D:/data/gis-work
  gdal-home: D:/ProgramData/anaconda3/envs/gis311
  sde-schema: SDE
  oracle-paging: 11g
  platform-engine: postgis
  shapefile-charset: auto
```

## 7. 常见坑

| 现象 / 错误码 | 原因 | 处置 |
|---|---|---|
| `503 CAPABILITY_MISSING` 打开数据库工作区 | 宿主未提供 `IWorkspaceSqlResolver` Bean | 提供解析器 Bean；仅几何/文件工作区不需要 |
| `415 UNSUPPORTED_FORMAT` 打开 FileGDB | `my-gis-ogr` 未引入，或 GDAL 未探测到 | 引入 ogr jar，配 `gdal-bin-path` / `gdal-home` |
| `422 CRS_UNRESOLVED` | 坐标系 WKID/WKT 无法识别 | 用 `SpatialReferenceUtils.fromWkid/text` 显式创建 |
| `422` 地理坐标系上 `buffer` | 单几何 `buffer` 单位是坐标系单位 | 先 `project` 到投影坐标系，或改用图层算子 `BUFFER`（单位米） |
| `UnsatisfiedLinkError` | `gdalalljni` 与 jar 版本混版 | 保证 native 与 jar 严格同版 |
| 属性乱码 | Shapefile 未配字符集 | 配 `shapefile-charset`，或提供 `.cpg` |

## 8. 本目录内容

| 文件 | 内容 |
|------|------|
| `API.md` | 全量 Java API：类型、方法、单位、异常码、稳定边界 |
| `USAGE.md` | 本文：获取、坐标、环境、配置、避坑 |
| `pom.xml` | 聚合父 POM，依赖版本管理参考 |
| `1.0.0-SNAPSHOT/` | `my-gis` 与 `my-gis-ogr` 两个 jar |

发布仓目录：`backend/`（本文与 `API.md` 均在该目录下）。