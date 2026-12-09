# my-gis 后端部署包

版本：1.0.0-SNAPSHOT（tag be-v1.0.0-SNAPSHOT）

| jar | 说明 |
| --- | --- |
| 1.0.0-SNAPSHOT/my-gis-1.0.0-SNAPSHOT.jar | GIS 能力层核心：图形解析、矢量读写、空间方言与算子 |
| 1.0.0-SNAPSHOT/my-gis-ogr-1.0.0-SNAPSHOT.jar | GDAL/OGR 文件数据集扩展（FileGDB / SHP / GeoJSON） |

| 文档 | 内容 |
| --- | --- |
| `USAGE.md` | 第三方 / AI 读取入口：获取 jar、依赖坐标、运行环境、配置项、常见坑 |
| `API.md` | public 类型与 public 方法签名全量清单 |
| `pom.xml` | 聚合父 POM，依赖版本管理参考 |
