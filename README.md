# 政治大學碩博士論文 XeLaTeX 模板

## 前言

本模板 Fork 自[政治大學碩博士論文 XeLaTeX 模板](https://github.com/Walker088/nccu-thesis)，其前身為[交通大學碩博士論文 XeLaTeX 模板](https://github.com/Po-haoHuang/nctu-thesis)。<br>
現由 AIMLab 依據[政大圖書館](https://thesis.lib.nccu.edu.tw/zh-hant/help/download)提供的學位論文格式規範修改而成。[@Walker088](https://github.com/Walker088) Thanks, bro.

## 快速開始

本模板主要供 [Overleaf](https://www.overleaf.com) 使用，設定步驟如下：

1. 將本 repo 下載為 zip 檔，並上傳至 Overleaf 建立 Project。
2. 進入「Settings」>「Compiler」，將 Compiler 設為 **XeLaTeX**，即可順利編譯。

撰寫論文時，請依需求修改以下檔案：

* `nccuvars.tex`：論文資訊，包括論文標題、研究生姓名、指導教授與口試日期等。
* `chapters/`：論文各章節的內容，可自行新增檔案。
* `thesis.tex`：論文主檔，可在此加入章節並調整順序。
* `thesis.bib`：參考文獻，請使用 BibTeX 格式。

## 模板說明

`nccuthesis.cls` 提供名為 `nccuthesis` 的 class。由於 `nccuthesis` 繼承自 `book`，因此也支援 `book` 的所有參數。

### 模板參數

除了 `book` 的參數之外，`nccuthesis` 還支援以下參數：

* `phd`：撰寫博士論文時使用，例如 `\documentclass[oneside,phd]{nccuthesis}`。
* `proposal`：撰寫碩士論文計畫書時使用，例如 `\documentclass[oneside,proposal]{nccuthesis}`。
* `progress`：撰寫碩士論文進度報告時使用，例如 `\documentclass[oneside,progress]{nccuthesis}`。

> 撰寫碩士論文計畫書或進度報告時，別忘記將 `thesis.tex` 中的 `\input{acknowledgements}` 等相關指令註解掉。

### 中文論文

本模板預設以英文撰寫論文，並採用雙倍行高。若要以中文撰寫，請加上以下參數：

* `zh`：將行高改為 1.5 倍，並將章節編號、目錄及圖表標題等改為中文，例如 `\documentclass[oneside,zh]{nccuthesis}`。

## 詳細說明

請參考 [shaform](https://github.com/shaform) 撰寫的 [ntu-thesis Wiki](https://github.com/shaform/ntu-thesis/wiki)。
