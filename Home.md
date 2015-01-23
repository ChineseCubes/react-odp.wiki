[CC系統目前的構成圖](https://www.dropbox.com/s/2nv78rhl3az0qka/CC%20System%20Structure.001.png)

現有的結構：

1 由John所開發的PHP上傳

- LibreOffice Impress製作出的[ODP](ODP)
- [VTT](WebVTT)
- MP3檔案
- 輸入[Metadata](Metadata)

2 透過[odp2json](odp2json)處理

3 透過???取得字詞義，整理為json等資料。

4 之後透過[cnl](cnl) API Proxy

- 整理成[react-odp](react-odp)可用的資料格式
- 利用MoeDict API產生出dict.json

5 [react-odp](react-odp)利用

- 4的資料產生出Web版本。
- 並使用3的資料產生出EPUB檔案。

***

[第一階段修整構成圖](https://www.dropbox.com/s/m6x4i6yqvrv7ki7/CC%20System%20Structure.002.png)

第一階段主要修改5產生EPUB的資料，與Web版本一樣使用3的資料製作。

***

[第二階段修整構成圖](https://www.dropbox.com/s/o06uilvww3xdngu/CC%20System%20Structure.003.png)

第二階段主要將4整合到前方PHP中，一次轉出所需的資料。

***

[新功能開發](https://www.dropbox.com/s/twerqyvrctjcvm3/CC%20System%20Structure.004.png?dl=0)



***

### react-odp需要套件

* [node.js](node.js)
* [LiveScript](LiveScript)
