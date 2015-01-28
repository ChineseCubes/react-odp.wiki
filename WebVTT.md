[WebVTT](http://dev.w3.org/html5/webvtt/)是網路影片字幕規格，源自於SRT格式。

WebVTT的資料格式為：

    WEBVTT
    00:11.000 --> 00:13.000
    這是第一句

    00:13.000 --> 00:16.000
    這是第二句

請以純文字（TXT）編輯器製作即可。

但須注意，與ODP內文字方塊中的文字，需以斷行為單位做到完整對應，包含標點符號在內，不然會造成朗讀失敗。

要輸出聲音檔的的時間點，可以使用[Audacity](http://audacity.sourceforge.net/download/?lang=zh-TW)加入標籤（label）後輸出純文字，再改成WebVTT格式。

現在 [react-vtt](https://github.com/chinesecubes/react-vtt) 的 Cue 其實可以[處理 timestamp tag](https://github.com/ChineseCubes/react-vtt/blob/gh-pages/src/ReactVTT.ls#L34) 。

## 參考資料

* [WebVTT - MDN](https://developer.mozilla.org/en/docs/Web/API/Web_Video_Text_Tracks_Format)