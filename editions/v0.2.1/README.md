# 《醫事啓源》部分轉錄（今邨亮，元治元年，千葉大學附屬圖書館亥鼻分館，國書 300055276） / Iji keigen — Chinese and Western Medicine in Late Edo Japan (1864), Partial Transcription

**0.2.1 定點補校**　[補校表](ERRATA.md)　·　[逐項紀錄](errata.json)　·　[前版](https://doi.org/10.5281/zenodo.25427234)

本版由 AI 參照原圖補校 2 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

今邨亮（今村了庵）在《醫事啓源》中比較漢醫與西洋醫學，從醫籍徵引、醫家論辯和診療用語討論兩者的關係。千葉大學所藏元治元年（1864）本有序跋、著述目錄及三都書商名單，可供研究幕末醫學交流、漢文訓讀與醫書流通。

38 幅均可定位原圖。第 17、18、29 幅部分操作性欄文只留欄位，不提供全文。提供保留小字和訓點的逐欄本、漢文閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份 AI 讀稿回圖後另作定點補校，未經人工審定。疑讀另標，未經人工全文校訂。

In Iji keigen, Imamura Ryōan (今邨亮) compares Chinese and Western medicine through references to earlier texts and debates over medical practice. This 1864 copy at Chiba University includes a list of works and booksellers in Kyoto, Osaka and Edo, documenting the circulation of medical books in late Tokugawa Japan.

All 38 frames link to their images. Selected procedural columns in frames 017, 018 and 029 are intentionally omitted and marked in place. Column and reading editions are supplied with TXT, JSON, TSV, TEI XML and PDF files. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.1** · [本版 GitHub](https://github.com/poplolioi11/chiba-300055276-iji-keigen/releases/tag/v0.2.1) · [系列 DOI](https://doi.org/10.5281/zenodo.25426922) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055276) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055276/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055276-iji-keigen)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 第 3 幅右面為書名與署款，左面起敘。第 5 幅左面及第 6 幅右面分上下兩層列題，第 6 幅左面起正文。
- 第 32 幅右面留卷末題，其餘多背透，左面起跋。第 34 幅左面至第 37 幅右面有著述目錄，保留原有日文。第 37 幅左面上方的題字分三組，下方按書店逐欄列出地名及店名。
- 版本對讀可查另一冊[文久二年本第 37 幅](https://kokusho.nijl.ac.jp/biblio/300054996)。本資料集僅轉錄元治元年本。大段留白、題署與小訓請配合原圖比對。

【省錄】表示整欄有意省略，不計入疑字。〖 〗表示暫讀，□ 表示未辨，〔 〕內為小字或訓點，｜分隔並行小字，從右讀起。逐欄本保留旁訓，閱讀本略訓點，雙行小註合讀，原有疑讀照留。○、●、。及頓點保留原書句讀，點形及辨讀可能有別。均照原書，不另加現代句讀。 共 650 個讀序單位，其中 22 欄只標位置。範圍見 statistics.json 的 omitted_columns。例「006R01」是第六幅右面第一欄。各面從右向左。PDF 旁列段首欄號，分段只供檢索。閱讀本去除訓讀符號，原以「｜」標示的雙行小字按右、左順序合讀，置圓括號內。細部請核對逐欄本及原圖。

Frame 003 contains the title and preface. The two-tier list runs across 005 L and 006 R. The main text starts at 006 L. See 032 L for the postscript, 034 L for the catalogue and 037 L for the booksellers. The reading edition omits reading marks.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 3159 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。獨立於括號外的返點仍在逐欄本，可按欄內字元直接定位。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 46 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 41 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the 4800-pixel image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>兩份獨立 AI 讀稿分別保存，逐幅比對原圖，附異讀與處理紀錄。按原書由右至左編欄，分記小字、點記與印章，閱讀本不補現代標點。</p><p>Two independent AI readings were preserved and checked against the images. A decision log is included. Columns are numbered from right to left. Small type, marks and seals are separately documented. No modern punctuation is supplied.</p>

## Notes

<p>底本為千葉大學藏 80286，書內題今邨亮，館目作今村了庵。第 37 幅記元治元年發兌，左面有三都發行書林。館藏 74403 文久二年本同幅左面空白，供版本比對，本資料集只錄 80286。原圖另依館方條件，資料集不含掃描。僅供歷史研究。</p><p>Source DOI 10.20730/300055276, shelfmark 80286. Frame 037 contains the 1864 issue statement and booksellers list. The corresponding left side in the 1862 copy (10.20730/300054996) is blank. Only the 1864 copy is transcribed. Scans are excluded. For historical research only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《醫事啓源》部分轉錄（今邨亮，元治元年，千葉大學附屬圖書館亥鼻分館，國書 300055276） / Iji keigen — Chinese and Western Medicine in Late Edo Japan (1864), Partial Transcription*. v0.2.1. GitHub. https://github.com/poplolioi11/chiba-300055276-iji-keigen/releases/tag/v0.2.1

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055276-iji-keigen/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).
