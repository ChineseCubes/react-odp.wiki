ODP檔案是利用[LibreOffice](https://zh-tw.libreoffice.org)中Impress簡報製作出的文件檔案。

１・目前請使用預設4:3模板（28cm x 21cm），以1024x768px圖片逐頁貼入簡報中。

２・使用文字方塊輸入要顯示在投影片上的文字，可轉移格式包括：

- 文字方塊位置
- 文字方塊長寬
- 內文字
- 文字尺寸
- 行距
- 字型（僅限iBooks可用的宋體繁、楷體繁）

３・使用演講者筆記輸入中英文字對照，單數行為中文，偶數行為英文。
系統會自動抓取中文與文字方塊內的文字匹配，所以不需要完全一致。


透過PHP整理後將xml壓縮轉出。所需資料多半來自 `content.xml` 和 `styles.xml` 。

### 參考資料

* [OASIS OpenDocument Essentials](http://books.evc-cit.info/)

### 延伸功能

- [ ] 支援2048 x 1536的retina解析度圖片。
- [ ] [透過長寬比例（cm）自動輸入ViewPort數值，以支援多種類型的出版品](https://github.com/ChineseCubes/react-odp/issues/15)。