# Law Journals Citation Style Guide (法學期刊引註格式凡例) CSL

> [!WARNING]
> **This style is no longer maintained. Please use [taiwan-law-journals-citation-csl](https://github.com/jurahare/taiwan-law-journals-citation-csl) instead**, which follows the version of the _Guide_ revised on 18 May 2026 and supports Chinese, English, German, Japanese, and French references. This style follows the first version of 2025 and only supports Chinese references.
>
> **本樣式已停止維護，請改用 [taiwan-law-journals-citation-csl](https://github.com/jurahare/taiwan-law-journals-citation-csl)。** 新樣式依《凡例》2026 年 5 月 18 日修訂版製作，支援中、英、德、日、法文文獻；本樣式依 2025 年第 1 版製作，僅支援中文文獻。
>
> Zotero treats the two as different styles, so this one will **not** update itself to the new one. Install the new style, then select it in the document preferences of your existing documents.
>
> Zotero 會將兩者視為不同的樣式，**不會自動更新**。請安裝新樣式，並在既有文件的「文件偏好設定」中改選。安裝與升級方式見[新專案的說明](https://github.com/jurahare/taiwan-law-journals-citation-csl#安裝)。

## Introduction 專案介紹

This repository provides the Citation Style Language (CSL) file for the _Law Journals Citation Style Guide_ (non-official translation, 法學期刊引註格式凡例). This style was jointly established by the four Tier 1 TSSCI law journals in Taiwan.

本專案提供由台灣四本 TSSCI 第一級法律學期刊共同研擬之《法學期刊引註格式凡例》 Citation Style Language (CSL) 檔案，方便研究者於 Zotero 等文獻管理軟體中使用。

This project is an unofficial implementation, and is not affiliated with the NSTC or the editorial boards of the aforementioned journals. No guarantee is given regarding the accuracy of the automatic citation format; users should exercise due diligence in verifying their citations.

本專案並非由國科會人文處、人社中心、法律學門或上述期刊編輯單位官方提供，並不擔保自動引用格式的完全正確性，使用者仍應謹慎檢查。

The CSL file in this project is adapted from the "[_Manual of Legal Citation_ (Multilingual)](https://zotero-chinese.com/styles/法学引注手册（多语言）)" CSL style developed by Zeping Lee and licensed under CC BY-SA 3.0. This project is released under the CC BY-SA 4.0 license.

本專案的 CSL 檔案，是基於 Zeping Lee 開發的「法学引注手册（多语言）」 CSL 檔案（採用 CC BY-SA 3.0 授權）修改而成，採用 CC BY-SA 4.0 授權。

Currently, this project only supports citation formatting for Chinese references. Citation formats for English, Japanese, German, and French references remain unchanged and follow the original _Manual of Legal Citation_ (Multilingual) style. It should be noted in particular that while the English version of _Manual of Legal Citation_ (Multilingual) largely follows The Bluebook, the _Guide_ is not entirely consistent with The Bluebook.

本專案目前僅支持中文文獻引註，英、日、德、法引註格式仍依「法学引注手册（多语言）」版本，尚未修改。尤其需要注意的是，該格式的英文版基本上參考 Bluebook，但《凡例》與 Bluebook 並非完全一致。

If you find any formatting errors or have suggestions for improvement, please open an issue or submit a pull request.

如果發現格式錯誤或有改進建議，歡迎提出 Issues 或提交 Pull Request。

## 特殊欄位說明

《法學期刊引註格式凡例》不要求在文末提供參考文獻清單，但部分使用《凡例》的期刊仍要求在投稿時提供，出刊時才會移除。

為方便撰稿人使用本 CSL 樣式，仍提供參考文獻清單輸出設定（是否輸出，是由您在 Microsoft Word 或 LaTex 等文件編輯器中決定），其中中文作者可依據姓氏筆畫數排序。

我們使用中文法學引註較少用到的欄位 `number-of-pages` 來儲存姓氏筆畫資訊，請將姓氏筆畫數以字串形式（為便程式比對，請記得補 0, 例如黃姓為 `"12"`，林姓為 `"08"`）輸入到該則文獻的 `number-of-pages` 欄位。
