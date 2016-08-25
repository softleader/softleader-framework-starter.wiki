## Json

準備敘述你的 module 的 json

```json
{
    "artifact": "tw.com.softleader:softleader-data-jpa",
    "dirs": [],
    "rootConfigs": [
        "DataSourceConfig.class"
    ],
    "removeRootConfigs": [
        "tw.com.softleader.data.config.DataSourceConfiguration.class"
    ],
    "servletConfigs": [],
    "removeServletConfigs": [],
    "servletFilters": [
        "new org.springframework.orm.jpa.support.OpenEntityManagerInViewFilter()"
    ],
    "removeServletFilters": [],
    "requires": [
        "tw.com.softleader:softleader-data"
    ],
    "sources": [
        {
            "appendDefaultRoot": 1,
            "entryName": null,
            "fullPath": "null/softleader-data-jpa",
            "path": "/softleader-data-jpa"
        }
    ]
}
```

- `artifact`: 唯一值不能重複, pattern為: `{groupId}:{artifactId}`
- `dir`: 當 eclipse 建立專案時, 要被建立的資料夾路徑, 通常會使用在開一個空的資料夾
- `rootConfigs`: 會被加到`WebApplicationInitializer.getRootConfigClasses()`中的文字
- `removeRootConfigs`: 會從`WebApplicationInitializer.getRootConfigClasses()`移除的文字, 通常用於載入這個 module 就要移除其他的 config
- `servletConfigs`: 會被加到`WebApplicationInitializer.getServletConfigClasses()`中的文字
- `removeServletConfigs`: 會從`WebApplicationInitializer.getServletConfigClasses()`移除的文字
- `servletFilters`: 會被加到`WebApplicationInitializer.getServletMappings()`中的文字
- `removeServletFilters`: 會從`WebApplicationInitializer.getServletMappings()`移除的文字