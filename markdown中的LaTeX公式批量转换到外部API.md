我们试图将markdown文件中的LaTeX公式识别出来.

标记公式的美元符号是否都是成对出现的?  (若一对美元符号之间相隔太远, 则可能不是)

是否有不用于标记公式的普通美元符号存在呢?

## 行内公式

```text
本书主要关注概率模型，形式是$p(y|X)$或者$p(x)$，取决于监督学习还是无监督学习。
```



## 行间公式

不一定上下都有空行, 注意其后的编号标签

```text
$p(y=c|x,D,K) = \frac{1}{K} \sum_{i\in N_{K(x,D)}}\prod (y_i=c)$ (1.2)
```

使用了$$格式的行间公式

```text
$$
\prod (e) = \begin{cases} 1 & \text{if e is true}  \\
0 & \text{if e is false}
\end{cases}
$$(1.3)
```
