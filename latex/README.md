# PathMind 报告 LaTeX 源码

后续请在 [`main.tex`](main.tex) 中修改各自负责的章节，并通过各自的分支提交 PR。请在 PR 描述里注明修改了哪些章节。GitHub 的 **Files changed** 可以逐行查看正文改动。

需要新增或替换图片时，请把图片和对应的 `\includegraphics` 改动放在同一个 PR 里。

在 `latex/` 目录运行 `pdflatex main.tex` 即可生成 PDF，也可以在 Overleaf 中导入本目录文件，选择 `main.tex` 作为主文档。

## Word 排版版

这份 32 页版本含陈齐荣的更新。源码和插图在 [`word-layout/`](word-layout/)。在该目录运行两次 `xelatex main.tex` 生成 PDF。Overleaf 中请选择 XeLaTeX。

源码使用固定的分页和行位置。大段增删时请调整对应行位置，并重新编译检查。
