本文记录 Polygon 题面（Statement）的编辑与渲染方式，重点是如何让题面支持中文，以及有关更高程度自定义题面的方法。

## 新建题面

进入题目页，点击上方的 `Statement`，选择题面语言后点击 `Create`，就可以逐栏填写题面了：`Name` 是题目标题，`Legend` 是题目描述，`Input`、`Output` 分别是输入、输出格式，`Notes` 用于样例说明等补充内容，此外还有 `Scoring`、`Interaction` 等栏目。各栏内容都按 LaTeX 语法书写，点击 `In HTML` 和 `In PDF` 可以用 HTML 和 PDF 预览题面。

中文题面选择 `Chinese` 即可。如果之后还打算把题目导入 Codeforces，建议同时保留一份英文题面，因为导入 Mashup/Gym 时默认展示英文题面（实际上，你可以在英文题面里写中文，在 Codeforces 上是可以渲染的）。

### 图片

题面里要插图时，把图片传到**题目 Statements 页面底部的 `Statement Resource Files`**（不是 `Files` 页面里的 `Resource Files`，那里放的是 `problem.tex`、`olymp.sty` 这类构建资源）。上传后，在 `problem.tex` 里直接按文件名引用即可。

## 渲染题面

题面的渲染有两条路线，但都以 Files 里的 `problem.tex` 为内容来源：

- 在 Codeforces 上打开题目时，题面由 HTML 渲染，但它只认识一部分命令：manual 里列出的排版命令（完整列表见 [Statements TeX manual](https://polygon.codeforces.com/docs/statements-tex-manual)），加上默认 `problem.tex` 里用到的结构命令（`\InputFile`、`\OutputFile`、`\Example`、`\Interaction`、`\Scoring`、`\Note`）。这两类之外的命令不会被识别。数学公式交给 MathJax 渲染，公式内部的命令基本不受这份列表限制。
- 构建 PDF 题面时（单题在 Statement 页面的 `In PDF`，比赛则在比赛页面构建整场题面），题面由 LaTeX 渲染。PDF 使用 Files 里的 `olymp.sty` 作为样式包、`statements.ftl` 作为总控模板。

如果只出英文题面，默认的三个文件就够用了；如果要出中文题面，则需要分别修改这三个文件。下面逐一说明。

!!! tip "单题与比赛用的不是同一份文件"

    单题 PDF 使用**题目** Files 页面里的 `problem.tex`、`olymp.sty`、`statements.ftl`；比赛 PDF 使用**比赛** Properties/Files 页面里的 `statements.ftl` 与 `olymp.sty`，而 `problem.tex` 仍取每道题自己的。在比赛里上传额外样式文件时，文件名必须以 `statements-` 开头，并同步修改文件中的 `\ProvidesPackage` 与 `statements.ftl` 里的 `\usepackage`。

## olymp.sty

`olymp.sty` 是 PDF 的样式包，负责页面尺寸与边距、页眉页脚、`problem` 环境（题头、样例表格）以及各章节标题的文本与字号。它默认只提供英文与俄文（新版还支持乌克兰文）的标题，也没有为通信题准备“第一次运行”“第二次运行”这类分节标题。

为此我写了一个扩展包 [olymp-addons](https://github.com/Emertyst/olymp-addons)：它不修改原本的 `olymp.sty`，只是在 `olymp.sty` 之后加载、覆盖其中的标题文本，同时补上通信题需要的分节命令。加载顺序必须是 `olymp` → `olymp-comm` → `olymp-zh`，否则通信题的那几个标题会被覆盖成英文；在比赛中上传时，文件名、`\ProvidesPackage` 和 `\usepackage` 三处都要加 `statements-` 前缀。具体用法见仓库 README。

需要注意的是，`olymp.sty` 只参与 PDF 的生成。针对它的修改、以及额外上传的样式文件，都不会在渲染 HTML 时生效：HTML 只使用内置样式。因此用于生成 HTML 的题面里不能使用自己新建的 LaTeX 命令，只能用 HTML 渲染器支持的那部分命令。

`olymp.sty` 还提供了一批开关，在 `statements.ftl` 的导言区 `\def` 即可改变 PDF 的显示：

| 开关 | 作用 |
| --- | --- |
| `\def\NoInputFileName{}` | 不显示题头中的输入文件名 |
| `\def\NoOutputFileName{}` | 不显示题头中的输出文件名 |
| `\def\NoTimeLimit{}` | 不显示时间限制 |
| `\def\NoMemoryLimit{}` | 不显示内存限制 |
| `\def\NoProblemHead{}` | 不显示题头（题目名、各项限制等） |
| `\def\ShortProblemTitle{}` | 题头只显示题目名，不显示“Problem A.”前缀 |
| `\def\NoExamples{}` | 不显示样例 |
| `\intentionallyblankpagestrue` | 双面印刷时在每题之间补白页，保证每题从右页开始 |

## problem.tex

`problem.tex` 是一个 FreeMarker 模板，负责生成单个题目的题面内容，也就是 `\begin{problem}` 与 `\end{problem}` 之间的部分。下面是它的默认内容。

??? note "默认的 problem.tex"

    ```tex
    \begin{problem}{${problem.name}}<#--
    -->{<#if "stdin" == problem.inputFile><#--
        --><#if "russian" == language>стандартный ввод<#--
        --><#else>standard input<#--
        --></#if><#else>${problem.inputFile}</#if>}<#--
    -->{<#if "stdout" == problem.outputFile><#--
        --><#if "russian" == language>стандартный вывод<#--
        --><#else>standard output<#--
        --></#if><#else>${problem.outputFile}</#if>}<#--
    --><#assign timeLimit=problem.timeLimit/1000/><#--
    --><#if language="russian"><#--
        --><#if problem.timeLimit%1000!=0||(10<=timeLimit%100&&timeLimit%100<20)||timeLimit%10=0||5<=timeLimit><#--
            -->{${timeLimit?c} секунд}<#--
        --><#else><#--
            --><#if timeLimit%10=1><#--
                -->{${timeLimit?c} секунда}<#--
            --><#else><#--
                -->{${timeLimit?c} секунды}<#--
            --></#if><#--
        --></#if><#--
    --><#else><#--
        -->{${timeLimit?c} second<#if (timeLimit!=1)>s</#if>}<#--
    --></#if><#--
    --><#assign memoryLimit=problem.memoryLimit/1048576/><#--
    --><#if language="russian"><#--
        --><#if problem.memoryLimit%1048576==0&&!(10<=memoryLimit%100&&memoryLimit%100<20)&&2<=memoryLimit%10&&memoryLimit%10<5><#--
            -->{${memoryLimit?c} мегабайта}
        <#else><#--
            -->{${memoryLimit?c} мегабайт}
        </#if>
    <#else><#--
        -->{${memoryLimit?c} megabyte<#if (memoryLimit>1)>s</#if>}
    </#if>
    
    <#if providedStatementsCommands?? && providedStatementsCommands?size != 0><#--
        --><#list providedStatementsCommands as command><#--
            -->${command?string}
    </#list>
    
    </#if>
    ${problem.legend}
    
    <#if problem.input?? && (problem.input?length>0)>
    \InputFile
    ${problem.input}
    
    </#if>
    <#if problem.output?? && (problem.output?length>0)>
    \OutputFile
    ${problem.output}
    
    </#if>
    <#if problem.interaction?? && (problem.interaction?length>0)>
    \Interaction
    ${problem.interaction}
    
    </#if>
    <#if problem.scoring?? && (problem.scoring?length>0)>
    \Scoring
    ${problem.scoring}
    
    </#if>
    <#if  (problem.sampleTests?size>0)>
    \Example<#if  (problem.sampleTests?size>1)>s</#if>
    
    \begin{example}
    <#list problem.sampleTests as test>
    \exmpfile{${test.inputFile}}{${test.outputFile}}%
    </#list>
    \end{example}
    </#if>
    
    <#if (problem.notes??) && (problem.notes?length > 0)>
    \Note
    ${problem.notes}
    
    </#if>
    \end{problem}
    ```

可以看出，`standard input` 与 `standard output` 的文本就写死在这里，时限与内存的文本、样例与提示的排版也都在这里。如果要出中文题面，可以把上面这段改成：

??? note "中文适配的 problem.tex"

    ```tex
    \begin{problem}{${problem.name}}<#--
    -->{<#if "stdin" == problem.inputFile><#--
        --><#if "chinese" == language>标准输入<#--
        --><#else>standard input<#--
        --></#if><#else>${problem.inputFile}</#if>}<#--
    -->{<#if "stdout" == problem.outputFile><#--
        --><#if "chinese" == language>标准输出<#--
        --><#else>standard output<#--
        --></#if><#else>${problem.outputFile}</#if>}<#--
    --><#assign timeLimit=problem.timeLimit/1000/><#--
        -->{${timeLimit?c} s}<#--
    --><#assign memoryLimit=problem.memoryLimit/1048576/><#--
        -->{${memoryLimit?c} MB}

    <#if providedStatementsCommands?? && providedStatementsCommands?size != 0><#--
        --><#list providedStatementsCommands as command><#--
            -->${command?string}
    </#list>

    </#if>
    ${problem.legend}

    <#if problem.input?? && (problem.input?length>0)>
    \InputFile
    ${problem.input}

    </#if>
    <#if problem.output?? && (problem.output?length>0)>
    \OutputFile
    ${problem.output}

    </#if>
    <#if problem.interaction?? && (problem.interaction?length>0)>
    \Interaction
    ${problem.interaction}

    </#if>
    <#if problem.scoring?? && (problem.scoring?length>0)>
    \Scoring
    ${problem.scoring}

    </#if>
    <#if  (problem.sampleTests?size>0)>
    \Example<#if  (problem.sampleTests?size>1)>s</#if>

    \begin{example}
    <#list problem.sampleTests as test>
    \exmpfile{${test.inputFile}}{${test.outputFile}}%
    </#list>
    \end{example}
    </#if>

    <#if (problem.notes??) && (problem.notes?length > 0)>
    \Note
    ${problem.notes}

    </#if>
    \end{problem}
    ```

它把 `standard input` 与 `standard output` 改成“标准输入”“标准输出”，并把时限、内存的单位缩写为 `s` 与 `MB`，更符合中文题面的习惯。注意这只改了正文中出现的文本；“时间限制”“输入格式”“样例”这些章节标题由 `olymp.sty` 提供，要显示中文还需要在 `statements.ftl` 里加载 `olymp-zh`。

虽然 `Statement` 页面要求按 `Legend`、`Input` 等逐项编写题面，但他们只是在 `problem.tex` 中的对应标题后被调用。因此如果修改 `problem.tex`，可操作空间将相当大，比如接下来要讲的通信题。

### 通信题

对于通信题，默认的 `problem.tex` 会给两段文本分别套上“输入格式”“输出格式”的标题，这对通信题并不合适，因此我推荐的改法是删掉 `\InputFile` 与 `\OutputFile` 两行：

??? note "针对通信题的 problem.tex"

    ```tex
    \begin{problem}{${problem.name}}<#--
    -->{<#if "stdin" == problem.inputFile><#--
        --><#if "chinese" == language>标准输入<#--
        --><#else>standard input<#--
        --></#if><#else>${problem.inputFile}</#if>}<#--
    -->{<#if "stdout" == problem.outputFile><#--
        --><#if "chinese" == language>标准输出<#--
        --><#else>standard output<#--
        --></#if><#else>${problem.outputFile}</#if>}<#--
    --><#assign timeLimit=problem.timeLimit/1000/><#--
        -->{${timeLimit?c} s}<#--
    --><#assign memoryLimit=problem.memoryLimit/1048576/><#--
        -->{${memoryLimit?c} MB}
    
    <#if providedStatementsCommands?? && providedStatementsCommands?size != 0><#--
        --><#list providedStatementsCommands as command><#--
            -->${command?string}
    </#list>
    
    </#if>
    ${problem.legend}
    
    <#if problem.input?? && (problem.input?length>0)>
    ${problem.input}
    
    </#if>
    <#if problem.output?? && (problem.output?length>0)>
    ${problem.output}
    
    </#if>
    <#if problem.interaction?? && (problem.interaction?length>0)>
    \Interaction
    ${problem.interaction}
    
    </#if>
    <#if problem.scoring?? && (problem.scoring?length>0)>
    \Scoring
    ${problem.scoring}
    
    </#if>
    <#if  (problem.sampleTests?size>0)>
    \Example<#if  (problem.sampleTests?size>1)>s</#if>
    
    \begin{example}
    <#list problem.sampleTests as test>
    \exmpfile{${test.inputFile}}{${test.outputFile}}%
    </#list>
    \end{example}
    </#if>
    
    <#if (problem.notes??) && (problem.notes?length > 0)>
    \Note
    ${problem.notes}
    
    </#if>
    \end{problem}
    ```

这样“输入格式”“输出格式”的标题就没有了，可以直接在 `Input` 一栏写第一次运行的说明、在 `Output` 一栏写第二次运行的说明，正文读起来是连贯的。如果希望保留分节标题，也可以用 olymp-addons 提供的 `\FirstRun`、`\SecondRun`、`\InputProtocol`、`\OutputProtocol` 自行组织。

!!! tip "编写 HTML 题面时需要注意"
    
    前面提到，生成 HTML 题面时只会使用 Polygon 内置的样式，额外上传的扩展不参与渲染。因此通信题的 HTML 题面无法使用 olymp-comm 里定义的 `\FirstRun`、`\SecondRun` 等命令，只能自己用 `\textbf{\Large{第一次运行}}` 这类 LaTeX 原生命令把分节标题拼出来。

!!! tip "用两份题面分别负责 PDF 和 HTML"

    HTML 的命令限制意味着，一份题面很难既把 PDF 排得精致、又在 HTML 里不出错。这时可以准备两份题面：

    - **`Chinese` 题面**：正文按 PDF 的需要写，完整的 LaTeX、`olymp-comm` 的命令都可以用；构建 PDF 时在 Statement 页面切到它。
    - **`English` 题面**：正文同样可以写中文，但只使用 HTML 支持的命令。Codeforces 展示的是英文题面，所以 HTML 这一侧交给它。

    两份题面的正文各自独立，PDF 与 HTML 互不牵制，代价是同一份内容要维护两遍。中文题面只负责出 PDF，它的 HTML 预览不必在意。

    需要注意，`problem.tex`、`olymp.sty`、`statements.ftl` 是题目级资源、两种语言共用（尽管负责 HTML 预览的英文题面只需要用到 `problem.tex`）。

    这样中文走 PDF 专用的写法，英文走 HTML 兼容的写法，配合两份题面，两边都能正常显示。如果两边的排版要求其实一致，那一份题面就够了，不必拆成两份。

## statements.ftl

`statements.ftl` 负责整份 PDF 的骨架：导言区、封面、试题列表，以及把每道题的 `problem.tex` 导入进来。对于一个中文比赛，可以直接使用下面的模板（使用前请先把 `olymp-comm.sty` 与 `olymp-zh.sty` 上传到 Resource Files）：

??? note "推荐的 statements.ftl"

    ```tex
    \documentclass[12pt,a4paper,oneside,UTF8,fontset=fandol]{ctexart}
    \usepackage{olymp}
    \usepackage{olymp-comm}
    \usepackage{olymp-zh}
    \usepackage{lastpage}
    \usepackage{graphicx}
    \usepackage{amsmath}
    \usepackage{amssymb}
    \usepackage{color} % for colored text
    \usepackage{import} % for changing current dir
    \usepackage{epigraph}
    \usepackage{wrapfig} % for having text alongside pictures
    \usepackage{verbatim}
    \usepackage{indentfirst}
    \usepackage[table,xcdraw]{xcolor}
    \usepackage{booktabs}
    \usepackage{longtable,array}
    \usepackage{calc}
    \usepackage{url}
    \DeclareTextFontCommand{\textbf}{\bfseries\heiti}
    \setlength{\parindent}{2em}
    \usepackage{etoolbox}

    \def\NoInputFileName{}
    \def\NoOutputFileName{}
    % \def\NoTimeLimit{}
    % \def\NoMemoryLimit{}

    \newcounter{probcount}
    \renewcommand{\theprobcount}{\Alph{probcount}}
    \def\probtablecontent{}

    \newcommand{\addprobtotable}[2]{\gappto\probtablecontent{#1 & #2 \\}}

    \makeatletter
    \newcommand{\problemtitle}[1]{%
        \stepcounter{probcount}%
        \protected@write\@auxout{}{\string\addprobtotable{\theprobcount}{#1}}%
    }
    \AtEndDocument{
        \immediate\write\@auxout{\string\gdef\string\TotalProblemCount{\arabic{probcount}}}
    }
    \makeatother

    \newcommand{\makeproblemtable}{%
    %  \begin{figure}[b!]
        \begin{center}
            {\heiti 试题列表}
            \vspace{0.5em}

            {\small
            \begin{tabular}{|p{1cm}<{\centering}|p{6cm}<{\centering}|}
                \hline
                \probtablecontent
                \hline
            \end{tabular}}
            \vspace{2em}

            {\footnotesize 本试题册共 \ifdefined\TotalProblemCount \TotalProblemCount \else ? \fi \ 题，\pageref{LastPage} 页。}

            {\footnotesize 如果您的试题册缺少页面，请立即通知志愿者。}
        \end{center}
    %  \end{figure}
    }

    \makeatletter
    \let\origproblem\problem
    \let\origendproblem\endproblem
    \renewenvironment{problem}[5]{%
    \problemtitle{#1}%
    \origproblem{#1}{#2}{#3}{#4}{#5}%
    }{%
    \origendproblem
    }
    \makeatother

    \newif\ifmultistatements

    \title{\vspace{4cm} \heiti ${contest.name!} \\ 试题册}
    \author{\kaishu 出题人}
    \date{${contest.date!}}


    \begin {document}

    <#list statements as statement>
    <#if statement.path??>
    \multistatementstrue
    </#if>
    </#list>

    \ifmultistatements

    \maketitle
    \thispagestyle{empty}
    \setcounter{page}{0}

    \makeproblemtable

    \clearpage

    \fi

    \contest
    {${contest.name!}}%
    {${contest.location!}}%
    {${contest.date!}}%

    \renewcommand{\thefootnote}{\fnsymbol{footnote}}
    \renewcommand{\thempfootnote}{\fnsymbol{mpfootnote}}

    <#list statements as statement>
    <#if statement.path??>
    \graphicspath{{${statement.path}}}
    <#if statement.index??>
    \def\ProblemIndex{${statement.index}}
    </#if>
    \import{${statement.path}}{./${statement.file}}
    <#else>
    \input ${statement.file}
    </#if>
    </#list>

    \end {document}
    ```

下面按块解释这份模板。

### 题头开关

`\def\NoInputFileName{}` 与 `\def\NoOutputFileName{}` 会让题头不显示输入、输出文件名（使用标准输入输出时通常没必要显示），`\NoTimeLimit`、`\NoMemoryLimit` 同理，模板里默认注释掉了。更多开关见上一节的表格。

### 封面与试题列表

`\ifmultistatements` 里的第一段负责封面与试题列表：

```tex
\maketitle
\thispagestyle{empty}
\setcounter{page}{0}

\makeproblemtable

\clearpage
```

`\maketitle` 输出封面，内容来自 `\title`、`\author`、`\date`：标题是「比赛名 + 试题册」，开头的 `\vspace{4cm}` 把它往下压一段；`\author` 与 `\date` 分别是出题人和比赛日期，可以按需改成具体的人名或出题组。`\thispagestyle{empty}` 去掉封面的页眉页脚，`\setcounter{page}{0}` 把封面记作第 0 页，于是正文从第 1 页开始，`\pageref{LastPage}` 得到的也就是正文页数（不含封面）。最后的 `\clearpage` 把封面页送出；随后才调用 `\contest{比赛名}{地点}{日期}`，设置后面各页页眉里的比赛名与日期。

`\makeproblemtable` 直接在封面页上排一个两列表格：左列是题号，右列是题目名，列宽分别是 1cm 与 6cm，可以按需要调整；表格下方是「本试题册共 X 题、Y 页」和缺页提示。它没有用 `figure` 浮动环境，所以表格不会漂到别的页面；如果确实想让它沉到页面底部，把代码里注释掉的 `\begin{figure}[b!]` 与 `\end{figure}` 恢复即可。

表格的内容由 `\problemtitle` 收集。`olymp.sty` 的 `problem` 环境本身不会调用这个宏，所以模板在导言区末尾把原环境包了一层：

```tex
\let\origproblem\problem
\let\origendproblem\endproblem
\renewenvironment{problem}[5]{%
\problemtitle{#1}%
\origproblem{#1}{#2}{#3}{#4}{#5}%
}{%
\origendproblem
}
```

`\let` 先保存原来的 `\problem` 与 `\endproblem`，`\renewenvironment` 只是在外面加一层：进入环境时先调用 `\problemtitle` 登记题号与题目名，再交给原环境排版。这样既不用改动 `olymp.sty`，也不依赖它是否提供钩子；参数与原环境一致，第 6 个可选参数（feedback）仍然交给原环境处理。

`\problemtitle` 本身只做两件事：用 `\stepcounter{probcount}` 递增题号（`\theprobcount` 把它排成 A、B、C……），再用 `\protected@write` 把 `\addprobtotable{题号}{题目名}` 写进 `.aux`。下一次编译读入 `.aux` 时，这些调用被依次执行，累积到 `\probtablecontent` 中，最后由 `\makeproblemtable` 排版。`\AtEndDocument` 里的 `\immediate\write` 则把总题数写成 `\TotalProblemCount`，供表格下方的「共 X 题」使用。

也正因为内容要经过 `.aux` 中转，第一次编译时表格是空的、总题数显示 `?`、页码是 `??`，再编译一次就正常了（详见「题面导入」）。

### 单题与比赛共用一份模板

`\begin{document}` 之后的循环遍历所有 `statement`：构建比赛题面时每道题都带 `path`，于是打开 `\ifmultistatements`；构建单题时没有 `path`，开关保持关闭。封面、`\maketitle`、试题列表都放在这个开关里，所以同一份 `statements.ftl` 既能用于整场比赛，也能直接用于单题，不会在单题 PDF 里多出一页封面。

### 题面导入

末尾的循环负责排版所有题目：`\graphicspath` 让图片能在题目目录下查找，`\def\ProblemIndex{...}` 指定这道题在比赛中的题号，再用 `\import` 导入对应题目的 `problem.tex`；单题构建时没有 `path`，直接 `\input`。其中 `\ProblemIndex` 需要 `olymp.sty` 支持才会生效（上游版本没有用它，部分修改版会用它代替自动编号）。

因为试题列表、总题数和页码都依赖 `.aux`，第一次编译时它们还是空的或显示 `??`，需要再编译一次才能正确；Polygon 构建时会自动多跑一遍，本地手动构建时记得跑两遍。

改完这些文件后，建议先在单题上构建一次 PDF，确认没有缺文件、字体和交叉引用的问题，再去构建整场比赛的题面。

## 题解

### 编写与预览

题解的编写入口在题目的 `Tutorial` 文本框。与题面各栏一样，题解按 LaTeX 语法编写，且**按语言独立存储**；题解里需要插图时，直接把图片上传到同页面底部的 `Statement Resource Files`，与题面共用图片资源。

写完保存后，可以直接在当前 `Statement` 页面预览单题题解：

* 在 `Statement` 页面上方，点击 **In HTML** 或 **In PDF** 即可分别以 HTML 和 PDF 形式渲染当前题目的题解。
* 调试排版时建议先用单题的 **In PDF** 按钮反复预览，确认公式、分页和图片都没有问题；如果只打算把题解发到 Codeforces 博客，则重点看 **In HTML** 的渲染效果（HTML 侧同样受限于内置命令子集）。
* 需要汇总整场比赛的题解时，先在各题完成 `Commit Changes` 并在比赛页更新题目版本，再去比赛页面点击整场题解的预览按钮（`Preview Tutorial as PDF` / `Preview Tutorial as HTML`）一键构建即可。

### 使用 statements.ftl 渲染

单题题解 PDF 的渲染由 `statements.ftl` 负责。如果希望将题解排成适合赛后讲题的 Beamer 幻灯片，可以直接使用下面这份模板：

??? note "Beamer 风格的 statements.ftl（单题预览）"

    ```tex
    <#-- =====================================================================
        1. 模板配置（单题预览）
        ===================================================================== -->

    <#-- 是否在标题里显示罗马页码：
        true  -> "A. 题目名 I"
        false -> "A. 题目名" -->
    <#assign showTutorialPage = false>

    <#-- 题目标题：优先取 Polygon 传入的 problem.name -->
    <#assign previewTitle = "题目">
    <#if problem?? && problem.name??>
    <#assign previewTitle = problem.name>
    </#if>


    % =====================================================================
    %  2. 文档类与编译驱动
    % =====================================================================

    % Polygon 用 latex -> dvipdfmx；同时兼容直接 PDF 与 XeLaTeX。
    \RequirePackage{iftex}
    \ifPDFTeX
    \ifnum\pdfoutput=0
        \def\pgfsysdriver{pgfsys-dvipdfmx.def}
        \PassOptionsToClass{dvipdfmx}{beamer}
        \PassOptionsToPackage{dvipdfmx}{graphicx}
        \PassOptionsToPackage{dvipdfmx}{xcolor}
        \PassOptionsToPackage{dvipdfmx}{hyperref}
    \fi
    \fi

    \documentclass[11pt,aspectratio=43]{beamer}

    % 数学用衬线字体，正文保持 beamer 的无衬线风格
    \usefonttheme[onlymath]{serif}


    % =====================================================================
    %  3. 宏包
    % =====================================================================

    \usepackage[UTF8,fontset=fandol]{ctex}
    \usepackage{etoolbox}
    \usepackage{amsmath}
    \usepackage{amssymb}
    \usepackage{graphicx}
    \usepackage{booktabs}
    \usepackage{array}
    \usepackage{multirow}
    \usepackage{siunitx}
    \usepackage[normalem]{ulem}
    \usepackage{comment}
    \usepackage{epigraph}
    \usepackage{expdlist}
    \usepackage{xparse}
    \usepackage{import}

    \ifpdf
    \DeclareGraphicsRule{*}{mps}{*}{}
    \fi


    % =====================================================================
    %  4. 主题与全局设置
    % =====================================================================

    \usetheme{Madrid}

    % 隐藏右下角的导航按钮
    \setbeamertemplate{navigation symbols}{}

    % 页码由第 7 节的标题逻辑控制，关闭 beamer 自带的续页编号
    \setbeamertemplate{frametitle continuation}{}


    % =====================================================================
    %  5. 颜色
    % =====================================================================

    % --- 5.1 导航条高亮底色的默认值 ---
    \colorlet{tutorialnavhl}{white}

    % --- 5.2 颜色自定义（取消对应行注释即可）---
    % \setbeamercolor{structure}{fg=teal}
    % \setbeamercolor{frametitle}{fg=white,bg=teal}
    % \setbeamercolor{framesubtitle}{fg=white,bg=teal}
    % \setbeamercolor{section in head/foot}{fg=white,bg=black}
    % \colorlet{tutorialnavhl}{yellow}
    % \setbeamercolor{author in head/foot}{fg=white,bg=teal}
    % \setbeamercolor{title in head/foot}{fg=white,bg=teal}
    % \setbeamercolor{date in head/foot}{fg=white,bg=teal}
    % \setbeamercolor{page number in head/foot}{fg=white}
    % \setbeamercolor{block title}{fg=white,bg=blue!50!black}
    % \setbeamercolor{block body}{fg=black,bg=blue!5}
    % \setbeamercolor{block title alerted}{fg=white,bg=red!50!black}
    % \setbeamercolor{block body alerted}{fg=black,bg=red!5}
    % \setbeamercolor{block title example}{fg=white,bg=green!40!black}
    % \setbeamercolor{block body example}{fg=black,bg=green!5}


    % =====================================================================
    %  6. 顶部题目导航条
    % =====================================================================

    \def\TutorialCurrent{A}
    \def\TutorialNavCount{1}
    \def\TutorialNavWidth{\dimexpr\paperwidth/\TutorialNavCount\relax}

    \newcommand{\tutorialnavitem}[1]{%
    \def\TutorialItem{#1}%
    \ifx\TutorialItem\TutorialCurrent
        \begingroup
        \usebeamercolor[fg]{structure}%
        \setlength{\fboxsep}{0pt}%
        \colorbox{tutorialnavhl}{%
            \makebox[\TutorialNavWidth][c]{%
            \rule[-1.125ex]{0pt}{3.625ex}%
            \hyperlink{tut:#1}{\textbf{#1}}%
            }%
        }%
        \endgroup
    \else
        \makebox[\TutorialNavWidth][c]{%
        {\usebeamercolor[fg]{section in head/foot}\hyperlink{tut:#1}{#1}}%
        }%
    \fi
    }

    \setbeamertemplate{headline}{%
    \begin{beamercolorbox}[wd=\paperwidth,ht=2.5ex,dp=1.125ex]{section in head/foot}%
        \usebeamerfont{section in head/foot}%
        \tutorialnavitem{A}%
    \end{beamercolorbox}%
    }


    % =====================================================================
    %  7. 每题标题、罗马页码与导航锚点
    % =====================================================================

    % 本题起始帧号，用于计算“本题内页码”
    \def\TutorialStartFrame{0}

    % 本题内的页码（罗马数字，从 I 开始）
    \newcounter{tutorialpage}
    \newcommand{\TutorialRomanPage}{%
    \setcounter{tutorialpage}{\numexpr\value{framenumber}-\TutorialStartFrame\relax}%
    \Roman{tutorialpage}}

    % 默认帧标题："A. 题目名"（showTutorialPage 为 true 时追加罗马页码）
    <#if showTutorialPage>
    \newcommand{\TutorialDefaultTitle}{\TutorialPrefix\TutorialName\ \TutorialRomanPage}
    <#else>
    \newcommand{\TutorialDefaultTitle}{\TutorialPrefix\TutorialName}
    </#if>

    % 状态变量（\ProblemIndex 预留给 tutorial.tex 读取当前题号）
    \def\TutorialName{}
    \def\TutorialPrefix{}
    \def\ProblemIndex{}
    \def\TutorialEmpty{}

    % 在本题第一页的帧内部打导航锚点，避免帧外 \hypertarget 异常
    \newif\ifTutorialNeedTarget
    \TutorialNeedTargetfalse

    \addtobeamertemplate{frame begin}{}{%
    \ifTutorialNeedTarget
        \ifx\TutorialCurrent\TutorialEmpty\else
        \only<1>{\hypertarget{tut:\TutorialCurrent}{}}%
        \fi
        \global\TutorialNeedTargetfalse
    \fi
    % 兜底：无标题的 fragile 帧不会进入 \beamer@verbatim@frametitle，在此补齐默认标题
    \ifx\TutorialName\TutorialEmpty\else
        \ifx\insertframetitle\@empty
        \frametitle{\TutorialDefaultTitle}%
        \fi
    \fi
    }

    % 根据 \begin{frame} 的可选参数设置帧标题：
    %   \begin{frame}          -> 默认标题
    %   \begin{frame}{做法}    -> 默认标题 --- 做法
    \newcommand{\TutorialSetFrametitle}[1]{%
    \ifx\TutorialName\TutorialEmpty
        \ifblank{#1}{}{\frametitle{#1}}%
    \else
        \ifblank{#1}%
        {\frametitle{\TutorialDefaultTitle}}%
        {\frametitle{\TutorialDefaultTitle\ ---\ #1}}%
    \fi
    }

    \makeatletter
    % 普通帧：接管 beamer 的标题解析
    \def\beamer@checkframetitle{%
    \@ifnextchar\bgroup
        {\beamer@inlineframetitle}
        {\TutorialSetFrametitle{}}%
    }
    \def\beamer@inlineframetitle#1{%
    \@ifnextchar\bgroup
        {\TutorialSetFrametitle{#1}\framesubtitle}
        {\TutorialSetFrametitle{#1}\relax}%
    }

    % fragile 帧：主标题与主/副标题均经由 \TutorialSetFrametitle 写入 .vrb
    \def\beamer@verbatim@frametitle#1{%
    \@ifnextchar\bgroup
        {\beamer@verbatim@framesubtitle{#1}}%
        {\@temptokena{#1}%
        \edef\@tempa{\string\TutorialSetFrametitle\string{\the\@temptokena\string}}%
        \@temptokena\expandafter{\@tempa}%
        \immediate\write\beamer@verbatimfileout{\the\@temptokena}%
        \beamer@verbatimreadframe}%
    }
    \def\beamer@verbatim@framesubtitle#1#2{%
    \@temptokena{#1}%
    \edef\@tempa{\string\TutorialSetFrametitle\string{\the\@temptokena\string}}%
    \@temptokena\expandafter{\@tempa}%
    \immediate\write\beamer@verbatimfileout{\the\@temptokena}%
    \@temptokena{#2}%
    \edef\@tempa{\string\framesubtitle\string{\the\@temptokena\string}}%
    \@temptokena\expandafter{\@tempa}%
    \immediate\write\beamer@verbatimfileout{\the\@temptokena}%
    \beamer@verbatimreadframe}
    \makeatother

    % 只记录题目名，不创建 frame；结束时清空
    \newenvironment{tutorial}[1]{%
    \gdef\TutorialName{#1}%
    }{%
    \gdef\TutorialName{}%
    }


    % =====================================================================
    %  8. 杂项设置
    % =====================================================================

    % 兼容 olymp 风格题解里的 \t{...}
    \renewcommand{\t}{\texttt}

    % 行内公式断行惩罚
    \binoppenalty=10000
    \relpenalty=10000

    % 左右页边距
    \setbeamersize{text margin left=1cm, text margin right=1cm}


    % =====================================================================
    %  9. 正文
    % =====================================================================

    \begin{document}

    \gdef\TutorialName{}
    \gdef\TutorialPrefix{A.\ }
    \xdef\TutorialCurrent{A}
    \gdef\ProblemIndex{A}
    \TutorialNeedTargettrue
    \xdef\TutorialStartFrame{\arabic{framenumber}}%

    \begin{tutorial}{${previewTitle}}
    <#if statements?has_content>
    <#assign statement = statements[0]>
    <#if statement.path??>
    \graphicspath{{${statement.path}}}
    \import{${statement.path}}{./${statement.file}}
    <#else>
    \input{${statement.file}}
    </#if>
    </#if>
    \end{tutorial}

    % ---- 清理尾部状态 ----
    \gdef\TutorialName{}
    \gdef\TutorialPrefix{}
    \gdef\ProblemIndex{}
    \gdef\TutorialCurrent{}
    \TutorialNeedTargetfalse

    \end{document}
    ```

### 样式使用方法

#### 1. 在 `Tutorial` 栏中编写正文

这份模板里的 `tutorial` 环境只负责记录题目名，**不会自动创建 `frame`**，因此需要在 `Tutorial` 文本框中自行用 `\begin{frame} ... \end{frame}` 切分页面。

模板接管了 Beamer 的帧标题解析。单题预览时默认以 `A` 作为占位题号，题目名自动取 Polygon 传入的 `problem.name`（未取到时回退为「题目」），并自动为每页拼上帧标题：

```tex
% 不写标题 -> 自动显示 "A. 题目名"（开启 showTutorialPage 时为 "A. 题目名 I"）
\begin{frame}
  ...
\end{frame}

% 带标题 -> 自动显示 "A. 题目名 --- 做法"
\begin{frame}{做法}
  ...
\end{frame}

% 包含 verbatim / 代码块的 fragile 帧同样支持自动标题
\begin{frame}[fragile]{参考代码}
  ...
\end{frame}
```

此外，模板兼容了 `olymp` 风格的 `\t{...}`（等价于 `\texttt{...}`）；如果需要在正文中读取当前题号，可以直接使用 `\ProblemIndex`（单题预览时为 `A`）。

#### 2. 配置与样式自定义

* **罗马页码开关**（第 1 节）：将 `showTutorialPage` 设为 `true`，会在默认帧标题末尾追加本题内的罗马数字页码（如 `A. 题目名 I`、`A. 题目名 II`），默认为 `false`。
* **顶部导航条**（第 6 节）：单题预览时固定在页面顶部显示单个高亮占位题号 `A`，方便提前查看导航条与正文的排版效果，不生成封面页。
* **自定义配色**（第 5.2 节）：默认使用 `Madrid` 主题配色。第 5.2 节列出了全局主色、帧标题、导航条、页脚以及三种 `block` 的配色指令，想改哪一项直接取消对应行注释即可。

!!! tip "与单题题面预览共用 `statements.ftl`"

    由于单题题解预览复用题目的 `statements.ftl`，替换为这份 Beamer 模板后，在单题页面预览**题面** PDF 时也会套用它。平时预览题面或提交最终版本时，记得将题目的 `statements.ftl` 换回题面模板。
