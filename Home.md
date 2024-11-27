#Zotero  scrivener  在RTF/ODF-Scan for Zotero不能使用时（用better bibtex），如何操作？
## 非常简单(其实不简单，搞了一天)：
1. 安装zettlr, https://docs.zettlr.com/en/；
2. 安装一个better bibletex：Better BibTeX for Zotero；
逻辑：替代libreoffice。用scrivener的compile功能生成.MD文件。用zettle打开，编译成doc，就会在最后面出现参考问下。 
## Zotero需要设置
1.安装better bibtex后，设置下pandoc citation。这个citekey 可拉，可复制。text 格式如下， [@harmsen25YearsMonitoring2018]， **注意**，括号前面要有留一个空格。否则zettlr就罢工了。
<img width="557" alt="图片" src="https://github.com/user-attachments/assets/9a7bcf83-2d83-4c4e-9cb7-5524a59ae25a">

**多篇文献格式如下（手动调整）：**
[@abdelnabyExposureBenzoapyreneDecreases2023; @belskyQuantificationPaceBiological2020]
2. Zettlr 有两个文件需要设置。
    - 从zotero生成bible 文件，export，放好备用（所有文章用到的文献都要导入，这是latex写SCI的必备选项）。
￼
<img width="582" alt="图片" src="https://github.com/user-attachments/assets/f14f7986-cbad-49f9-b19d-85685d82922a">

   - 从https://github.com/citation-style-language/styles 里面下载自己需要的格式，如NC啥的。 
然后把文件指派到Zettlr中（这个是Zettlr最后出参考文件必须得zotero库和样式）。
￼
<img width="588" alt="图片" src="https://github.com/user-attachments/assets/de6dc24f-254e-4c55-988f-d88883c21a9e">

## 结果
然后就是成果了。 见图。
Scrivener 写写稿子
￼
<img width="596" alt="图片" src="https://github.com/user-attachments/assets/724cdc01-b43f-4a81-a5d6-f31194f51031">


￼
用zettlr打开。
￼
<img width="553" alt="图片" src="https://github.com/user-attachments/assets/981decb6-e09a-42d2-819e-aa87ab1cf132">

转换下。
￼
<img width="390" alt="图片" src="https://github.com/user-attachments/assets/b2c98cd9-42e0-4e91-be65-df5c3ca1c462">

看看word结果。
<img width="431" alt="图片" src="https://github.com/user-attachments/assets/e16b0abd-a328-4000-a5ed-32cedcc8d96f">
没啥毛病。
附：两个文章的代码发霉，有需要联系。
{Chen et al., "Identification of crosstalk genes relating to ECM-receptor interaction genes in MASH and DN using bioinformatics and machine learning", 2024}
{Chen et al., "Screening immune-related blood biomarkers for DKD-related HCC using machine learning", 2024}




