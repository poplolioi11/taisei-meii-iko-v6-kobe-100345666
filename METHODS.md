# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 1 冊、24 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。以原刊框線、直欄與書面定位。正文大小的漢字、片假名在閱讀 TXT 連讀，欄左右的側訓與返點分別附字位。卷末線圖只錄圖題、圖中標籤和原圖位置。

本機古籍 OCR 在 23 幅產出候選，空白封底直接回圖。全 24 幅檢視正文、欄左欄右小字、返點、句讀與圖旁標籤。逐幅評估正面印文、可辨訓點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 24 canvases were inspected against the source images with AI assistance. Local historical OCR supplied candidates on 23 canvases. The back cover was checked directly. Review covered the main text, readings on both sides, reading-order marks and figure labels on all 24 canvases.The record follows all original faces and vertical columns. Full-size kanji and katakana remain in the running text. Side readings, small notes and reading-order marks are anchored separately, preserving the side on which they appear. The two illustrations are identified by caption and figure labels. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://kokusho.nijl.ac.jp/biblio/100345666) · [IIIF 1](https://kokusho.nijl.ac.jp/biblio/100345666/manifest)
