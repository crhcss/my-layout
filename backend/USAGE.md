# my-gis 后端使用说明（第三方 / AI 读取）

版本：1.0.0-SNAPSHOT（tag be-v1.0.0-SNAPSHOT）｜坐标：`com.crhcss.gis:my-gis` / `com.crhcss.gis:my-gis-ogr`

## 1. 获取 jar

```bash
git clone --depth 1 --branch main https://gitee.com/crhcss/my-pub-rep.git
cp my-layout/backend/1.0.0-SNAPSHOT/*.jar libs/
```

或直接下载本目录 `1.0.0-SNAPSHOT/` 下两个 jar。

## 2. 依赖坐标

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

同目录 `pom.xml` 为聚合父 POM，可作依赖版本管理参考。

## 3. 运行环境

| 项 | 要求 |
| --- | --- |
| JDK | 21+ |
| Spring Boot | 3.3.x（仅 autoconfigure 子包使用，`my-gis` 核心本身零 Spring） |
| native 依赖 | 仅 `my-gis-ogr` 需要；GDAL JNI 版本必须与 jar 严格一致，混版会 UnsatisfiedLinkError |

## 4. 配置项（Spring `Environment`，前缀 `mygis.`）

| 键 | 说明 | 缺省 |
| --- | --- | --- |
| `mygis.work-dir` | 宿主统一工作目录根 | 必填 |
| `mygis.gdal-home` | GDAL 安装根 | 无 |
| `mygis.gdal-bin-path` | GDAL 可执行目录 | 无 |
| `mygis.gdal-native-path` | GDAL JNI 库目录 | 无 |
| `mygis.sde-schema` | Oracle SDE schema | `SDE` |
| `mygis.oracle-paging` | Oracle 分页模式 `11g` / `12c` | `12c` |
| `mygis.file-roots` | 文件数据集根目录 | 无 |
| `mygis.geometry-kernel` | 几何内核提供者 | 纯 Java 默认 |
| `mygis.projection-kernel` | 投影内核提供者 | 纯 Java 默认 |
| `mygis.shapefile-charset` | Shapefile 字符集 | 无 |

## 5. 常见坑

| 现象 | 原因 | 处置 |
| --- | --- | --- |
| `UnsatisfiedLinkError` | GDAL jar 与 native 混版 | 保证 `gdalalljni` 与 jar 版本严格一致 |
| 工作区打开即 503 | 宿主未注入 `IWorkspaceSqlResolver` | 提供数据库执行器 Bean |
| 文件型图层打不开 | 未配 `mygis.file-roots` | 补配置或走内存数据源 |

## 6. API 文档

`API.md` 为 public 类型与 public 方法签名全量清单，按包分组；实现细节以源码为准。
