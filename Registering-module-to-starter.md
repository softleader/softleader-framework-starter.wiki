準備下列資訊及程式碼, 提供給 RD 成員, 或開一張 [Issue](https://github.com/softleader/softleader-framework-starter/issues), 即可將你的核心專案註冊到 SoftLeader Starter 中

### Describe module

會需要一個 JSON 用來描述你的 module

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

#### 格式說明

| Name | Value |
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

### Keyword

在任何 ***路徑*** 或是 ***程式碼*** 中, 支援以下 keyword 轉換

| Keyword | 說明 |
|---------|------|
| `{pkgPath}` | 使用者所輸入的 package, 並將`.`取代成`/`, 如 `tw/com/softleader` |
| `{pkg}` | 使用者所輸入的 package, 如 `tw.com.softleader` |
| `{pj}` | 使用者所輸入的 project name |

如你的程式碼 package 可以寫:

```java
package {pkg}.config;

public class SomeConfig {
    // ...
}
```

而`SomeConfig`則可以被放在

```
.
└── src
    └── main
        └── java
            └── {pkgPath}
                └── config
                    └── SomeConfig.java
```
