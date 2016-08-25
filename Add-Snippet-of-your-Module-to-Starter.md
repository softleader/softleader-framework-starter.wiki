## 準備敘述你的 module 的 json

```json
{
    "artifact": "tw.com.softleader:softleader-data-jpa",
    "dirs": [],
    "removeRootConfigs": [
        "tw.com.softleader.data.config.DataSourceConfiguration.class"
    ],
    "removeServletConfigs": [],
    "removeServletFilters": [],
    "requires": [
        "tw.com.softleader:softleader-data"
    ],
    "rootConfigs": [
        "DataSourceConfig.class"
    ],
    "servletConfigs": [],
    "servletFilters": [
        "new org.springframework.orm.jpa.support.OpenEntityManagerInViewFilter()"
    ],
    "sources": [
        {
            "appendDefaultRoot": true,
            "entryName": null,
            "fullPath": "null/softleader-data-jpa",
            "path": "/softleader-data-jpa",
            "root": null
        }
    ]
}
```