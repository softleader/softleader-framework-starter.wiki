- 準備描述 module 的 json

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
            "path": "/softleader-data-jpa",
            "entryName": null
        }
    ]
}
```

| name | 說明 |
|------|-----|
| `artifact` | 唯一值不能重複, pattern為: `{groupId}:{artifactId}` |
| `dirs` | 當 eclipse 建立專案時, 要被建立的資料夾路徑, 通常會使用在開一個空的資料夾 |
| `rootConfigs` | 會被加到`WebApplicationInitializer.getRootConfigClasses()`中的文字 |
| `removeRootConfigs` | 會從`WebApplicationInitializer.getRootConfigClasses()`移除的文字, 通常用於載入這個 module 就要移除其他的 config |
| `servletConfigs` | 會被加到`WebApplicationInitializer.getServletConfigClasses()`中的文字 |
| `removeServletConfigs` | 會從`WebApplicationInitializer.getServletConfigClasses()`移除的文字 |
| `servletFilters` | 會被加到`WebApplicationInitializer.getServletMappings()`中的文字 |
| `removeServletFilters` | 會從`WebApplicationInitializer.getServletMappings()`移除的文字 |
| `requires` | 只要使用了這個 module, 會連帶載入另一個 module |
| `sources` | 這個 module 的程式碼 |
| `appendDefaultRoot` | `path`是否要加上定義在 properties 中的 source.root, 或是一個絕對路徑, 0/1 |
| `path` | 程式碼位置, 可以是一個檔案或一個資料夾, 如果是一個資料夾則期下所有檔案都會自動被載入 |
| `entryName` | 當`path`是一的檔案時才會且必須參考, 是在定義放入壓縮檔中的路徑及名稱 |

- 將上述 json 及其 `sources` 中定義的程式碼提供給 `matt.ho@softleader.com.tw` 或開一張 [Issue](https://github.com/softleader/softleader-framework-starter/issues)