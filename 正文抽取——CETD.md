# DOM based content extraction via text density
该算法是主要思想是：在典型的网页结构中，噪声信息（指正文信息以外）通常被高度格式化，因此包含的文本信息通常很少，而正文通常包含大量文本。而且，正文通常在页面中保持完整性，即其内容通常不会被分到多个DOM树节点中。
### 优点
- 没有对页面结构作任何假设。
- 保持原页面的信息。
## Text Density
- CharNumber：该节点下所有子树中的字符数；
- TagNumber：该节点下所有子树的标签数；
定义Text Density为：$TD_i=\frac{C_i}{T_i}$,$C_i$表示CharNumber，$T_i$表示TagNumber，当$T_i$为0时，将其设置为1。通常来说，该值越高，该节点内容越有可能是正文。
```c
Algorithm 1 Pseudocode of ComputeDensity(N)
1: INPUT: N 
2: OUTPUT: N 
3: for all child node C in N do 
4:    ComputeDensity(C)
5: end for 
6: N.CharNumber ←CountChar(N) 
7: N.TagNumber ←CountTag(N) 
8: if N.TagNumber == 0 then 
9:    N.TagNumber ←1
10: end if 11: N.Density ←N.CharNumber/N.TagNumber
```
## Composite Text Density
在Text Density的基础上加了关于超链接的统计信息。论文作者经过研究发现，大部分的噪声节点中都包含超链接，这个信息可以用来进一步判断该节点内容是正文还是噪声。基于这个发现，定义另外两个统计信息：
- LinkCharNumber：该节点下所有子树中的超链接字符数；
- LinkTagNumber：该节点下所有子树中的超链接标签数；
定义Composite Text Density为：$CTD_i=frac{C_i}{T_i}log_{ln(\frac{C_i}{-LC_i}LC_i+\frac{LC_b}{C_b}C_i+e)(\frac{C_i}{LC_i}\frac{T_i}{LT_i})}$
- $C_i$：字符数；
- $T_i$：标签数
- $LC_i$：链接字符；
- $-LC_i$：非链接字符；
- $LT_i$：链接标签；
- $LC_b$：`<body>`标签下的超链接字符数
- $C_b$：`<body>`标签下的字符数
如果某个节点下包含大量的链接，而文本却很少，这种节点不是太重要。
## Content Extraction
通过计算每个节点的TD或CTD，我们可以根据该值来判断是否抽取该节点下的文本当做正文，判断方式就是设置一个阈值，如果大于该阈值就抽取，小于该阈值就不抽取。论文作者用了一个非常巧妙的值当做阈值，即`<body>`的Text Density。
## DensitySum
在实践中发现，有一些正文包含的Text Density值很低，如正文的日期，正文的引用等。论文作者发现，一般来说，正文块都是属于DOM树中的某个祖先节点的，又因为正文节点的text density大于噪声节点，所以正文块对应的节点，如果把它所有孩子的text densities相加，将会得到最大的text densities值。从而可以通过DensitySum可以解决该问题，定义DensitySum为：$DensitySum_N=\sum_{i\in C}TextDensity_i$，$C$是N的孩子集合。
在算法的具体实现中，如果网页只包含一个content block，我们只需要在`<body>`标签下寻找最大的DensitySum，然后将其标记为content即可。对于有多个content block的情况，我们需要对于text density大于阈值的所有节点，都用上述方法进行抽取。
```c
Algorithm 2 Pseudocode of ExtractContent(N)
1: INPUT: N 
2: if N.TextDensity >= threshold then 
3:       T ←FindMaxDensitySumTag(N)
4:       MarkContent(T) 
5:       for all child node C in N do
6:          ExtractContent(C)
7:       end for
8: end if
```
上面说过，论文作者将`<body>`标签的text density当做是阈值，但是在实践中，有一些content block的text density会低于该阈值，这会导致正文内容的丢失。为了解决这一问题，先把阈值设为0，然后找到最大的DensitySum的标签。紧接着，从`<body>`标签到该标签路径上，将最小的text density值设为阈值。
## 参考
[1] Sun, F., Song, D., & Liao, L. (2011). DOM based content extraction via text density. Proceedings of the 34th International ACM SIGIR Conference on Research and Development in Information - SIGIR ’11, l, 245. 