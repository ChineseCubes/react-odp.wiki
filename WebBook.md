![WebBook](http://i.imgur.com/ri11eBW.png)

## 執行

在 console 下，切換到 react-odp 所在的目錄，執行：

```sh
npm start
```

待程式執行到輸出以下訊息後：

```sh
...
[17:49:11] Finished 'default' after 8.16 μs
[17:49:11] Server started http://localhost:8080
[17:49:11] LiveReload started on port 35729
```

就能以瀏覽器打開 [localhost:8080](http://localhost:8080) 預覽 WebBook 。

## 注意事項

按開發的狀況，可能必須在本機啟動 [cnl](cnl) ，否則 WebBook 會連往開發用的 [cnl.linode.caasih.net/books/](http://cnl.linode.caasih.net/books/) 取得書籍列表。