# my-gis 后端部署包

版本：1.0.0-SNAPSHOT（tag be-v1.0.0-SNAPSHOT）

| jar | 说明 |
| --- | --- |
| backend/1.0.0-SNAPSHOT/my-gis-1.0.0-SNAPSHOT.jar | GIS 能力层核心：图形解析、矢量读写、空间方言与算子 |
| backend/1.0.0-SNAPSHOT/my-gis-ogr-1.0.0-SNAPSHOT.jar | GDAL/OGR 文件数据集扩展（FileGDB / SHP / GeoJSON） |

获取方式：

```bash
git clone --depth 1 --branch main https://gitee.com/crhcss/my-layout.git
cp my-layout/backend/1.0.0-SNAPSHOT/*.jar libs/
```

依赖坐标（com.crhcss.gis / my-gis / my-gis-ogr）与版本管理见 backend/pom.xml。
