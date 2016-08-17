使用 Eclipse Neon 有發生過選單 (New > Other > SoftLeader) 不見, 但 Eclipse Mars 沒有發生過, 如果你也發生, 可以嘗試以下步驟:

1. 到 `${ECLIPSE_HOME}/../configuration` 下, 除 `config.ini` 及 `.settings` 外其餘都刪除
2. 下載 [configuration.zip](https://github.com/softleader/softleader-framework-starter/raw/master/doc/configuration.zip)
3. 解壓縮到 `${ECLIPSE_HOME}/../configuration`
4. 重開 Eclipse

如果上述方式無法排除, 則請重新安裝 Eclipse