
#得到pdf文件
> *   安装[MikTex](http://miktex.org/download)(版本不低于2.9.6022)
> *   用[WinEdit](http://www.winedt.com/)打开NetonRing.tex,取消61~68行相应行的注释(每次只能取消其中一行的注释)
> *   在WinEdit中选择LuaLaTex编译两遍或运行Make.bat得到PDF文件
    * 例如要得到牛顿环装置示意图，取消NetonRing.tex第61行注释得到如下代码
```LaTex          
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
\usetag{0}%%%%%只有玻璃和透镜 光路
%\usetag{1}%%%%装置 和牛顿环的像
%\usetag{2}%%%%%%%仅装置但包含辅助线
%\usetag{3}%%%%%怎么数环            %pdf动画单独一页standalone 选项为不要tikz
    %\usetag{3ToSWF}%pdf动画每帧为一页单独输出  此时 standalone 选项必须加 tikz ,要转换swf文件时才使用此行
%\usetag{4}%%%%dm ds lm ls 关系
%\usetag{5}%怎么读数              %pdf动画单独一页standalone 选项为不要tikz
    %\usetag{5ToSWF}%pdf动画每帧为一页单独输出    此时 standalone 选项必须加 tikz ,要转换swf文件时才使用此行 
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
```
     然后在WinEdit中选择LuaLaTex编译两遍或运行Make.bat得到PDF文件
> * 再比如要得到几何关系示意图,则要取消第63行的注释编译
```LaTex          
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%\usetag{0}%%%%%只有玻璃和透镜 光路
%\usetag{1}%%%%装置 和牛顿环的像
\usetag{2}%%%%%%%仅装置但包含辅助线
%\usetag{3}%%%%%怎么数环            %pdf动画单独一页standalone 选项为不要tikz
    %\usetag{3ToSWF}%pdf动画每帧为一页单独输出  此时 standalone 选项必须加 tikz ,要转换swf文件时才使用此行
%\usetag{4}%%%%dm ds lm ls 关系
%\usetag{5}%怎么读数              %pdf动画单独一页standalone 选项为不要tikz
    %\usetag{5ToSWF}%pdf动画每帧为一页单独输出    此时 standalone 选项必须加 tikz ,要转换swf文件时才使用此行 
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
```
#为方便在任意电脑都能看到,将得到的pdf转换为swf文件
> *   对``` \usetag{0} \usetag{1} \usetag{2} \usetag{4} ```这4行生成的pdf,由于不包含动画,因此可直接使用对应的pdf文件转换为swf,具体步骤如下
    + 在NetonRing.pdf所在目录打开cmd,执行```set PATH="%CD%\SWFTools";"%CD%\NRConfig\ViewerTemplate";%PATH%```
    + 然后执行```pdf2swf.exe -v --zlib -j 100 -S -f -T 9  -w   --set  drawonlyshapes  --set storeallcharacters --set enablezlib --set bboxvars --set dots   --set flashversion=9   --set animate  --output NetonRing.swf NetonRing.pdf```便可得到swf文件
> *   而对```\usetag{3} \usetag{5} ```这2行生成的pdf,由于包含动画,因此不能直接使用对应的pdf文件转换为swf,而是需要取消第65行或68行的注释,例如要得到*怎么数环*的swf动画,则取消第65行注释得到
```LaTex          
        %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
        %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
        %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
        %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
        %\usetag{0}%%%%%只有玻璃和透镜 光路
        %\usetag{1}%%%%装置 和牛顿环的像
        %\usetag{2}%%%%%%%仅装置但包含辅助线
        %\usetag{3}%%%%%怎么数环            %pdf动画单独一页standalone 选项为不要tikz
            \usetag{3ToSWF}%pdf动画每帧为一页单独输出  此时 standalone 选项必须加 tikz ,要转换swf文件时才使用此行
        %\usetag{4}%%%%dm ds lm ls 关系
        %\usetag{5}%怎么读数              %pdf动画单独一页standalone 选项为不要tikz
            %\usetag{5ToSWF}%pdf动画每帧为一页单独输出    此时 standalone 选项必须加 tikz ,要转换swf文件时才使用此行 
        %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
        %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
        %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
        %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
``` 
        同时文件的第2行要更改为
```LaTex
        \documentclass[tikz]{standalone}%[varwidth=18cm,] mutlti=true [tikz]
``` 
        LuaLaTex编译两遍或运行Make.bat得到PDF文件

   + 在NetonRing.pdf所在目录打开cmd,执行```set PATH="%CD%\SWFTools";"%CD%\NRConfig\ViewerTemplate";%PATH%```,然后执行```pdf2swf.exe -v --zlib -j 100 -S -f -T 9  -w -B "%CD%\NRConfig\ViewerTemplate\3ViewerTemplate.swf" --set framerate=1 --set  drawonlyshapes  --set storeallcharacters --set enablezlib --set bboxvars --set dots   --set flashversion=9   --set animate  --output NetonRing.swf NetonRing.pdf```
   + 同理，对第68行也一样，只是最后一步命令为```pdf2swf.exe -v --zlib -j 100 -S -f -T 9  -w -B "%CD%\NRConfig\ViewerTemplate\5ViewerTemplate.swf" --set framerate=1 --set  drawonlyshapes  --set storeallcharacters --set enablezlib --set bboxvars --set dots   --set flashversion=9   --set animate  --output NetonRing.swf NetonRing.pdf```

