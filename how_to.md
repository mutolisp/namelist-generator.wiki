# How to

## 建立名錄檔
建立名錄可透過「名錄產生器」搜尋物種加入，並建立成中名(或俗名)的文字檔，之後可重複載入此文字檔增修物種。透過隨打即找(type-and-find)的功能，可以輸入部分中名、學名或科名的關鍵字，系統會自動將符合的物種列在輸入框下方清單，當輸入的關鍵字愈多，則列出的項目會愈接近您要找的物種，例如輸入「臺灣」則會列出像是：「臺灣」杉、「臺灣」紅豆杉；輸入「柏科」則會列出柏科的所有物種，當找到符合您要的物種時，點選後按 Enter 或 Return 鍵、或「加入物種(Add species)」按鍵皆可加入下方「物種名錄」樹狀列表中

![點選物種加入名錄清單中](https://raw.github.com/mutolisp/namelist-generator/master/docs/doc_search_for_sp.png)

加入樹狀列表後，您必須要選擇:

1. 「輸出名錄」，目前支援 Microsoft Word (.docx), Open document (odt), Microsoft Excel (.xlsx) 等，若沒有選擇副檔名，預設會輸出為 Word 檔 (.docx) 以及 markdown (.md)

2. 「儲存中名之暫存檔」，也就是將「物種名錄」之樹狀列表所有的物種存成一個文字檔(.txt)，以 UTF-8 編碼，每行是一個物種的中名(俗名)，您可以將此文字檔妥善保存，未來需要做歷史名錄比較或區域性名錄比較時可載入此檔案，批次載入請參考下方之「批次載入」說明

輸入完上述資料後，按「輸出」即可產生排版好的物種名錄檔案。

### 批次載入

選擇「載入中名檔批次處理」，即可載入物種，若物種名稱資料庫未收錄(同物異名目前尚未處理），則會提示有哪些物種比對不到，請再手動查詢是否寫錯字，或載入錯誤的物種名錄資料庫(比如說預設為臺灣維管束植物名錄，確載入了臺灣的鳥類名錄中名檔）。

## 合併多個名錄(Merge)
名錄產生器可以將多個名錄合併成單一名錄，只要將儲存中名(或俗名)的檔案載入即可，選擇輸出格式即可合併，如下圖

![合併名錄](https://raw.github.com/mutolisp/namelist-generator/master/docs/doc_merge.png)

## 比較不同名錄(Compare)

這個功能可以比較兩個物種名錄(假設物種名錄 A 及物種名錄 B)，比較則會有下列四種集合：

1. A - B: A 差集 B，也就是 A 有，B 沒有的物種
2. B - A: B 差集 A，也就是 B 有，A 沒有的物種
3. A ∩ B: A 和 B 都有的物種
4. A ∪ B: 所有 A, B 中所出現的物種

![比較名錄](https://raw.github.com/mutolisp/namelist-generator/master/docs/doc_compare.png)

選擇比較的集合後，按「比較」即可將差異的物種載入下方「物種名錄」中，並且自動將差異物種要儲存的中名文字檔載入「儲存中名之暫存檔」，例如選擇交集，則此中名文字檔案名稱預設為 「名錄檔案a之檔名_名錄檔案b之檔名-ab_intersection.txt」。

## 組合名錄(Combine)

組合名錄這個功能和合併名錄本質相同，但會標示出不同物種名錄所出現的物種，如下表：

| species  | site1 | site2 | site3 | site4 |
|----------|-------|-------|-------| ------|
| species1 |   +   |       |   +   |   +   |
| species2 |       |   +   |       |       |
| species3 |       |   +   |       |       |
|   ...    |  ...  |  ...  |  ...  |  ...  |

預設會輸出 Microsoft Excel (.xlsx) 檔案，有出現的物種以「+」表示。

![組合名錄](https://raw.github.com/mutolisp/namelist-generator/master/docs/doc_combine.png)