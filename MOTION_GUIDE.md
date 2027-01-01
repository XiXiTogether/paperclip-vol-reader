# 回形针动效复刻手册

[打开动效库](https://xixitogether.github.io/paperclip-vol-reader/#motion)　·　[只看 182 个新增案例](https://xixitogether.github.io/paperclip-vol-reader/#motion-new)　·　[打开 2D 练习台](https://xixitogether.github.io/paperclip-vol-reader/lab.html)　·　[下载 230 条复刻清单](https://xixitogether.github.io/paperclip-vol-reader/motion-index.csv)

从回形针 PaperClip Vol.001–177 的画面中整理了 15 类常用动作。每条案例都可以回看无声片段，核对时间码，并跳转到这一期的文稿。

## 第一次使用

1. 想清楚看完要懂什么。比如用一支圆珠笔讲分层，选 [B01 同轴合拢再分层拆开](https://xixitogether.github.io/paperclip-vol-reader/#motion-B01)。要讲笔尖与纸面的间距，选 [A01 实体对齐变线稿](https://xixitogether.github.io/paperclip-vol-reader/#motion-A01)。要讲墨迹怎样留下，选 [H05 让痕迹跟着接触点延伸](https://xixitogether.github.io/paperclip-vol-reader/#motion-H05)。
2. 按类型、期号、动作词或技能名称筛选。点开案例，先观察哪个东西始终留在原位，哪个东西先动。支持逐帧解码的浏览器可拖动、慢放和逐帧看无声预览。
3. 填写自己的主体，选择交付物和帧率。复制提示词给制作助手，附上自己的素材和数据。改动主题后可导出当前筛选结果的全部提示词到文本文件。
4. 要在剪映修改时，点“剪映分轨”。文字和简单 PNG 分轨，位置、缩放、旋转与透明度可保留关键帧。曲线形变、粒子和三维先渲染成底片，并保留源工程供改动。

5. 想自己拆动作，先打开 [2D 练习台](https://xixitogether.github.io/paperclip-vol-reader/lab.html)。每类有一个原创 6 秒练习。拖动时间轴或点步骤定位，关闭一层检查锚点。可下载当前可见图层的 SVG，或下载全部 15 例的离线 HTML 文件。用文本编辑器搜索 demos.A 等编号即可改动作。

一个完整需求可以这样写。

> 用 $jianying-2d、$svg-animation 和 $gsap-timeline 做 5 秒圆珠笔接触纸面的图解。横屏 1920×1080，30 fps。先推近笔尖，在第 2 秒锁住钢珠下缘和纸面基线。沿实物画出轮廓，轮廓贴齐后淡去材质。最后一秒显示间隙引线，只写示意。交付独立剪映草稿，笔尖图标和标签可分别移动，另附 SVG 源文件与无声 MP4。

## 15 类手法速查

| 类别 | 解决的问题 | 数量 | 推荐入口 | 示例技能 |
|---|---|---:|---|---|
| [A 运镜转场](https://xixitogether.github.io/paperclip-vol-reader/#motion-A) | 从一个画面自然进入下一个 | 15 | [A10 仪表读数原位变成表格单元格](https://xixitogether.github.io/paperclip-vol-reader/#motion-A10) | `$jianying-2d` `$hyperframes` `$gsap-timeline` |
| [B 结构拆解](https://xixitogether.github.io/paperclip-vol-reader/#motion-B) | 讲清零件怎样叠在一起 | 23 | [B01 同轴合拢再分层拆开](https://xixitogether.github.io/paperclip-vol-reader/#motion-B01) | `$paperclip-industrial-animation` `$hyperframes` |
| [C 实拍标注](https://xixitogether.github.io/paperclip-vol-reader/#motion-C) | 让线和字一直指向实物 | 11 | [C11 抽掉雪景，留下斜坡和运动员](https://xixitogether.github.io/paperclip-vol-reader/#motion-C11) | `$paperclip-edit` `$blender-compositing` `$hyperframes` |
| [D 分屏对照](https://xixitogether.github.io/paperclip-vol-reader/#motion-D) | 让两组画面可以直接比较 | 16 | [D15 快速横移切换两台设备](https://xixitogether.github.io/paperclip-vol-reader/#motion-D15) | `$paperclip-edit` `$jianying-2d` `$gsap-timeline` |
| [E 数据图表](https://xixitogether.github.io/paperclip-vol-reader/#motion-E) | 让数字、单位与图形同步 | 24 | [E21 矩阵填色显示交叉关系](https://xixitogether.github.io/paperclip-vol-reader/#motion-E21) | `$hyperframes` `$gsap-core` `$gsap-timeline` |
| [F 流程与资料](https://xixitogether.github.io/paperclip-vol-reader/#motion-F) | 从一堆证据里找出关键一步 | 27 | [F20 扇形文档摊平成检索列](https://xixitogether.github.io/paperclip-vol-reader/#motion-F20) | `$hyperframes` `$gsap-timeline` |
| [G 光影特效](https://xixitogether.github.io/paperclip-vol-reader/#motion-G) | 用光线、镜片或明暗变化解释现象 | 14 | [G09 插入镜片让交点后移](https://xixitogether.github.io/paperclip-vol-reader/#motion-G09) | `$svg-animation` `$gsap-core` `$jianying-2d` |
| [H 流体与粒子](https://xixitogether.github.io/paperclip-vol-reader/#motion-H) | 看清看不见的流向和边界 | 10 | [H01 双色流线绕过截面](https://xixitogether.github.io/paperclip-vol-reader/#motion-H01) | `$hyperframes` `$gsap-timeline` |
| [I 文字与版式](https://xixitogether.github.io/paperclip-vol-reader/#motion-I) | 让标题、术语与画面交替成为重点 | 20 | [I08 词云退成术语底纹](https://xixitogether.github.io/paperclip-vol-reader/#motion-I08) | `$jianying-2d` `$gsap-timeline` |
| [J 地图与空间](https://xixitogether.github.io/paperclip-vol-reader/#motion-J) | 交代地点、路线与空间层级 | 21 | [J15 从全图推近一条往返路线](https://xixitogether.github.io/paperclip-vol-reader/#motion-J15) | `$svg-animation` `$gsap-timeline` `$jianying-2d` |
| [K 角色与比喻](https://xixitogether.github.io/paperclip-vol-reader/#motion-K) | 用人物、剪影或图标解释抽象关系 | 7 | [K05 连续动作定格成几级台阶](https://xixitogether.github.io/paperclip-vol-reader/#motion-K05) | `$paperclip-edit` `$jianying-2d` `$gsap-timeline` |
| [L 机械联动](https://xixitogether.github.io/paperclip-vol-reader/#motion-L) | 解释谁带动谁运动 | 7 | [L01 曲柄转一圈带动活塞往复](https://xixitogether.github.io/paperclip-vol-reader/#motion-L01) | `$paperclip-industrial-animation` `$blender-animation` |
| [M 信号与编码](https://xixitogether.github.io/paperclip-vol-reader/#motion-M) | 把一次读取和对应的信号连起来 | 14 | [M12 数字串切到介质上的扫描点](https://xixitogether.github.io/paperclip-vol-reader/#motion-M12) | `$jianying-2d` `$svg-animation` `$gsap-core` |
| [N 尺度与阵列](https://xixitogether.github.io/paperclip-vol-reader/#motion-N) | 从一个样本过渡到整体数量 | 13 | [N06 百人图局部褪色并框出比例](https://xixitogether.github.io/paperclip-vol-reader/#motion-N06) | `$jianying-2d` `$gsap-core` |
| [O 时间与轨迹](https://xixitogether.github.io/paperclip-vol-reader/#motion-O) | 把先后、周期或方向变成能看见的过程 | 8 | [O04 跨行扫亮月历标出时间窗口](https://xixitogether.github.io/paperclip-vol-reader/#motion-O04) | `$jianying-2d` `$gsap-timeline` `$gsap-core` |

## 每类怎样动

### A　运镜转场

[A10 仪表读数原位变成表格单元格](https://xixitogether.github.io/paperclip-vol-reader/#motion-A10)　·　Vol.132　00:22.40–00:27.70　·　[练习同类手法](https://xixitogether.github.io/paperclip-vol-reader/lab.html#A)

镜头靠近仪表黑色显示窗，周围突然变为密排数字，黑底读数留在网格中。拉远后，行列指示把它定位在表内。

1. 找两镜共同的边、圆心或数字，标出对位帧。
2. 让前景靠近锚点，在尺寸和透视最接近时换画。
3. 保留同方向的位移，末尾降速，等观众认出新环境。

**复制后替换【主体】**

> 请用 $jianying-2d、$hyperframes、$gsap-timeline 制作原创镜头。参考回形针 Vol.132 00:22.40–00:27.70 的「仪表读数原位变成表格单元格」手法（A10），使用自有或获授权的素材。为【主体】做 6 秒查表动画。前两秒推近仪表，锁定最后的读数。用一个同样大小的黑格对准显示窗，切换到表格后保留该格。缓慢拉远，让整行和整列从交点向外亮起，露出表头和单位。验收时，用同一文本节点跨越切点，先匹配数字基线再对齐外框。查表值从原表读取。默认横屏 1920×1080，帧率沿用已有项目，未指定时用 30 fps。交付可编辑动效源文件和无声 MP4 预览。保留分层素材，列出可替换的文字、数据和关键帧。

### B　结构拆解

[B01 同轴合拢再分层拆开](https://xixitogether.github.io/paperclip-vol-reader/#motion-B01)　·　Vol.124　00:54.50–01:00.50　·　[练习同类手法](https://xixitogether.github.io/paperclip-vol-reader/lab.html#B)

光缆的金属线和外护层逐步包住内芯，外观看起来只剩一根黑管。随后各层沿轴向错开，左右两侧伸出引线并标出名称。

1. 用实拍或结构图核对层序，先定装配轴和剖切面。
2. 固定参照件，其余部件沿各自方向错开，必要时淡去外壳。
3. 逐条接上引线，反向播放一次，查看能否无穿插地合回去。

**复制后替换【主体】**

> 请用 $paperclip-industrial-animation、$hyperframes 制作原创镜头。参考回形针 Vol.124 00:54.50–01:00.50 的「同轴合拢再分层拆开」手法（B01），使用自有或获授权的素材。给【主体】做 6 秒同轴爆炸图。前 2 秒按装配顺序包住内芯，完整外观停半秒。锁住中心轴，依次把每层沿轴向错开，让截面都露出来。第 5 秒把引线分到左右两侧，末帧保留 1 秒。层数按资料建模。验收时，把每条引线的起点绑定到对应层，终点留在屏幕空间。展开到一半时检查引线是否穿过相邻层。默认横屏 1920×1080，帧率沿用已有项目，未指定时用 30 fps。交付可编辑动效源文件和无声 MP4 预览。保留分层素材，列出可替换的文字、数据和关键帧。

### C　实拍标注

[C11 抽掉雪景，留下斜坡和运动员](https://xixitogether.github.io/paperclip-vol-reader/#motion-C11)　·　Vol.153　01:51.00–01:55.60　·　[练习同类手法](https://xixitogether.github.io/paperclip-vol-reader/lab.html#C)

实拍雪坡上叠出粉色斜面和角度字样。背景逐渐退成深色雪花，滑雪者仍沿图形坡道前进，下一段坡道随后展开。

1. 挑出能连续辨认的特征点，记录起点、中点和终点。
2. 标注起点跟着物件，文字稳在屏幕上，用折线连接两端。
3. 把遮挡物单独放到上层，逐帧查看转弯和遮挡的位置。

**复制后替换【主体】**

> 请用 $paperclip-edit、$blender-compositing、$hyperframes 制作原创镜头。参考回形针 Vol.153 01:51.00–01:55.60 的「抽掉雪景，留下斜坡和运动员」手法（C11），使用自有或获授权的素材。做 5 秒【主体】的运动图解。选一段侧面拍摄的授权素材，以接触点对齐斜面轮廓，前 2 秒叠上半透明彩面。给运动物件做独立遮罩，淡出环境，保留运动和地面基线。最后画出夹角，有依据才填数。验收时，在坡顶、坡中、坡底分别检查接触点。透视明显的画面只能示意，不能直接从屏幕读真实坡度。默认横屏 1920×1080，帧率沿用已有项目，未指定时用 30 fps。交付可编辑动效源文件和无声 MP4 预览。保留分层素材，列出可替换的文字、数据和关键帧。

### D　分屏对照

[D15 快速横移切换两台设备](https://xixitogether.github.io/paperclip-vol-reader/#motion-D15)　·　Vol.161　00:42.65–00:47.65　·　[练习同类手法](https://xixitogether.github.io/paperclip-vol-reader/lab.html#D)

挖掘机沿水平方向快速滑出，带着运动模糊的另一台进入，背景型号由 330 变为 349，随后又换回 330。

1. 先统一尺度、地面线或时间基准，标出两段相同动作。
2. 用各自的裁切框对齐主体，锁定背景，再替换要比较的内容。
3. 让标签在切换时同步变化，保留一次完整对照。

**复制后替换【主体】**

> 请用 $paperclip-edit、$jianying-2d、$gsap-timeline 制作原创镜头。参考回形针 Vol.161 00:42.65–00:47.65 的「快速横移切换两台设备」手法（D15），使用自有或获授权的素材。用 5 秒比较【主体】的两个型号。先将两张自有设备图按地面线排齐，让第一台停住。用 0.3 秒把它横移出画，另一台沿同方向进场，移动中加少量模糊。背景型号同时切换，停下后标出差异。验收时，保持地面线与画面比例尺稳定。对比不同视角时，不用投影宽度推算实物大小。默认横屏 1920×1080，帧率沿用已有项目，未指定时用 30 fps。交付可编辑动效源文件和无声 MP4 预览。保留分层素材，列出可替换的文字、数据和关键帧。

### E　数据图表

[E21 矩阵填色显示交叉关系](https://xixitogether.github.io/paperclip-vol-reader/#motion-E21)　·　Vol.169　01:33.68–01:37.12　·　[练习同类手法](https://xixitogether.github.io/paperclip-vol-reader/lab.html#E)

镜头从表格左上角拉远，顶行与首列逐步露全。红黄绿三色从左上角沿对角方向扫过空白矩阵，直至填满整张表。

1. 准备原始表、分母和单位，先核对一行与总计。
2. 用同一个值驱动形状和读数，统一起点、比例尺与舍入规则。
3. 突出一组差异，再停住轴、图例和来源，检查零值与缺失值。

**复制后替换【主体】**

> 请用 $hyperframes、$gsap-core、$gsap-timeline 制作原创镜头。参考回形针 Vol.169 01:33.68–01:37.12 的「矩阵填色显示交叉关系」手法（E21），使用自有或获授权的素材。为【主体】做 4 秒矩阵图。先放清晰的行列标题，再从左上角按数据填色。每种颜色固定一个含义，交叉处保留边框和编号。拉远后显示图例和数据日期。验收时，颜色只能来自预先定义的类别。空白单元格保持空白，别用颜色补齐。默认横屏 1920×1080，帧率沿用已有项目，未指定时用 30 fps。交付可编辑动效源文件和无声 MP4 预览。保留分层素材，列出可替换的文字、数据和关键帧。

### F　流程与资料

[F20 扇形文档摊平成检索列](https://xixitogether.github.io/paperclip-vol-reader/#motion-F20)　·　Vol.122　00:27.00–00:32.60　·　[练习同类手法](https://xixitogether.github.io/paperclip-vol-reader/lab.html#F)

数张白纸扇状展开，页边转正并排，镜头横穿这些页，青色小块依次标出各页的文字。

1. 先展示带出处的整页资料或完整流程，确定阅读顺序。
2. 让框线、标记或局部高亮按口播逐项出现，只强调当前一处。
3. 保留页码或上一步的位置，读完再进入下一份资料。

**复制后替换【主体】**

> 请用 $hyperframes、$gsap-timeline 制作原创镜头。参考回形针 Vol.122 00:27.00–00:32.60 的「扇形文档摊平成检索列」手法（F20），使用自有或获授权的素材。给【主体】做 6 秒文献定位。先让经核验的文档绕同一底角张开，1 秒后旋回正向，沿一条上沿排齐。镜头平移到下一页前，用窄青条标出目标词。第三次命中停住，保留页码与出处。验收时，按页将高亮和原文编组，旋转与平移时共同变换。核对每个标记是否真的命中原句。默认横屏 1920×1080，帧率沿用已有项目，未指定时用 30 fps。交付可编辑动效源文件和无声 MP4 预览。保留分层素材，列出可替换的文字、数据和关键帧。

### G　光影特效

[G09 插入镜片让交点后移](https://xixitogether.github.io/paperclip-vol-reader/#motion-G09)　·　Vol.069　00:40.90–00:46.70　·　[练习同类手法](https://xixitogether.github.io/paperclip-vol-reader/lab.html#G)

眼球截面前有两条平行线，眼内交点用深色小圆标出。一枚浅色凹透镜插到光路中，交点向眼球后方移动。

1. 分开物件、光路和背景，标出光源、边界与遮挡关系。
2. 先用细线或灰阶测试运动，再在局部加光晕、景深或颜色。
3. 停在变化前后各检查一次，重要轮廓和读数仍应清楚。

**复制后替换【主体】**

> 请用 $svg-animation、$gsap-core、$jianying-2d 制作原创镜头。参考回形针 Vol.069 00:40.90–00:46.70 的「插入镜片让交点后移」手法（G09），使用自有或获授权的素材。用 6 秒说明【主体】对光路的影响。固定光轴与目标面，先画两束光并标出原交点。第 3 秒沿垂直方向插入元件，按给定光学示意同步重画折线和新交点，以虚线保留旧位置供比较。验收时，让交点取自两条光线的几何相交处，避免单独补间后圆点脱离线束。默认横屏 1920×1080，帧率沿用已有项目，未指定时用 30 fps。交付可编辑动效源文件和无声 MP4 预览。保留分层素材，列出可替换的文字、数据和关键帧。

### H　流体与粒子

[H01 双色流线绕过截面](https://xixitogether.github.io/paperclip-vol-reader/#motion-H01)　·　Vol.126　02:09.00–02:15.00　·　[练习同类手法](https://xixitogether.github.io/paperclip-vol-reader/lab.html#H)

飞机侧影中央留下深色翼型。红、青两束细线分别贴着上下表面绕开，随后上下两区出现文字，升力箭头向上伸出。

1. 画出边界、入口和出口，用一粒测试点跑完整条路径。
2. 复制少量示踪点，错开出发时间，尾迹只保留最近一段。
3. 暂停查看拐弯和边缘是否穿透，概念演示标明示意。

**复制后替换【主体】**

> 请用 $hyperframes、$gsap-timeline 制作原创镜头。参考回形针 Vol.126 02:09.00–02:15.00 的「双色流线绕过截面」手法（H01），使用自有或获授权的素材。第 1 秒把【主体】的截面定在中央。第 2 至 3 秒让两束不同颜色的细线从右侧进入，贴着上下边缘绕行，保持线条连续。第 4 秒补上区域名称和方向箭头，停 1 秒。没有实测数据时标明流动示意。验收时，将翼型轮廓作为流线的避让边界。单独显示上下两组路径，确认线条没有穿过实体或在前缘突然折断。默认横屏 1920×1080，帧率沿用已有项目，未指定时用 30 fps。交付可编辑动效源文件和无声 MP4 预览。保留分层素材，列出可替换的文字、数据和关键帧。

### I　文字与版式

[I08 词云退成术语底纹](https://xixitogether.github.io/paperclip-vol-reader/#motion-I08)　·　Vol.061　03:29.20–03:33.80　·　[练习同类手法](https://xixitogether.github.io/paperclip-vol-reader/lab.html#I)

中央文书两侧挤满大小不一的词。文书撤走，原词同时变暗，蓝括号中的术语和小字解释接管画面。

1. 先排最终静态版，确定主词、基线、阅读顺序和字幕区。
2. 用遮罩、字距或错峰入场带出关键词，每拍只突出一层。
3. 收尾保留完整词组，换一组长短不同的文字测试边界。

**复制后替换【主体】**

> 请用 $jianying-2d、$gsap-timeline 制作原创镜头。参考回形针 Vol.061 03:29.20–03:33.80 的「词云退成术语底纹」手法（I08），使用自有或获授权的素材。用 5 秒解释【主体】。先在一页材料旁排出五六个原文关键词，第 2 秒撤下文书，把词群亮度降到两成。蓝色方括号向两边张开，露出居中术语，再补一行不超过十五字的通俗解释，停 2 秒。验收时，词云在退暗前后保持坐标不变。用短术语测试括号能否跟着文字宽度收拢。默认横屏 1920×1080，帧率沿用已有项目，未指定时用 30 fps。交付可编辑动效源文件和无声 MP4 预览。保留分层素材，列出可替换的文字、数据和关键帧。

### J　地图与空间

[J15 从全图推近一条往返路线](https://xixitogether.github.io/paperclip-vol-reader/#motion-J15)　·　Vol.110　01:06.60–01:12.50　·　[练习同类手法](https://xixitogether.github.io/paperclip-vol-reader/lab.html#J)

广域地图上分布着多枚黄色标记。视野向东亚靠近，周围标记逐渐退暗。两枚圆形小图分别从弧线两端出发，在中途交错后到达对侧。

1. 先对齐底图、地点和投影，区分示意路线与真实轨迹。
2. 让亮点和线头共用同一路径，地理锚点随底图移动。
3. 推近后换成局部标签，留一小块总览或明确起终点。

**复制后替换【主体】**

> 请用 $svg-animation、$gsap-timeline、$jianying-2d 制作原创镜头。参考回形针 Vol.110 01:06.60–01:12.50 的「从全图推近一条往返路线」手法（J15），使用自有或获授权的素材。为【主体】制作 6 秒往返路线图。先给全图，再推近经确认的两个地点，压暗其他标记。让两枚圆形小图分别从两端出发，沿略微错开的弧线相向移动，交会时保持可辨认，最后停在对侧。连线仅示意时加图注。验收时，地图定位与路径端点使用同一投影。弧线表示关系时，不画成真实行进路线。默认横屏 1920×1080，帧率沿用已有项目，未指定时用 30 fps。交付可编辑动效源文件和无声 MP4 预览。保留分层素材，列出可替换的文字、数据和关键帧。

### K　角色与比喻

[K05 连续动作定格成几级台阶](https://xixitogether.github.io/paperclip-vol-reader/#motion-K05)　·　Vol.154　01:36.00–01:41.15　·　[练习同类手法](https://xixitogether.github.io/paperclip-vol-reader/lab.html#K)

同一位示范者的不同动作沿阶梯状点线排列，手部附近有黄色圆形强调，旁边逐个补上字样，右侧小圆窗内仍有动作。

1. 先写清一个角色代表什么，画出准备、变化、结果三个姿态。
2. 固定接触点或落脚位置，按关键姿态补动作，错开配角入场。
3. 定格在关系最清楚的一帧，移去装饰后检查还能否看懂。

**复制后替换【主体】**

> 请用 $paperclip-edit、$jianying-2d、$gsap-timeline 制作原创镜头。参考回形针 Vol.154 01:36.00–01:41.15 的「连续动作定格成几级台阶」手法（K05），使用自有或获授权的素材。用 5 秒分析【主体】的连续动作。用获授权的演示素材，在准备、接触、结束三个时刻各留一张静帧，剪出轮廓后放在阶梯状点线上。依次点亮关键部位，右侧小窗连续播放原动作，最后留一拍对照。验收时，定格的时点要能在连续小窗中找到，别把相邻的两个姿势画成同时发生。默认横屏 1920×1080，帧率沿用已有项目，未指定时用 30 fps。交付可编辑动效源文件和无声 MP4 预览。保留分层素材，列出可替换的文字、数据和关键帧。

### L　机械联动

[L01 曲柄转一圈带动活塞往复](https://xixitogether.github.io/paperclip-vol-reader/#motion-L01)　·　Vol.031　01:13.20–01:18.80　·　[练习同类手法](https://xixitogether.github.io/paperclip-vol-reader/lab.html#L)

气缸下方的圆盘转动，连杆摆动，活塞沿缸壁上下滑动。两侧气门交替开闭，缸内颜色也随之变化。

1. 按资料标出主动件、从动件、转轴和允许移动的方向。
2. 只驱动一个主参数，用约束或表达式计算其余部件的位置。
3. 慢放一整轮，在两个极限位置检查接触、行程和相位。

**复制后替换【主体】**

> 请用 $paperclip-industrial-animation、$blender-animation 制作原创镜头。参考回形针 Vol.031 01:13.20–01:18.80 的「曲柄转一圈带动活塞往复」手法（L01），使用自有或获授权的素材。给【主体】做 6 秒剖面动画。固定气缸轴线，用曲柄角度控制偏心销，再以固定杆长求出滑块位置。先慢放一个往复周期，再配合资料给开闭部件和工作区上色。保留连杆端点以便检查。验收时，逐帧量连杆两端距离，滑块不得跑出导轨，阀门开闭要对上运动阶段。默认横屏 1920×1080，帧率沿用已有项目，未指定时用 30 fps。交付可编辑动效源文件和无声 MP4 预览。保留分层素材，列出可替换的文字、数据和关键帧。

### M　信号与编码

[M12 数字串切到介质上的扫描点](https://xixitogether.github.io/paperclip-vol-reader/#motion-M12)　·　Vol.128　01:59.20–02:04.90　·　[练习同类手法](https://xixitogether.github.io/paperclip-vol-reader/lab.html#M)

横排数字中相邻几位变红，灰色沟槽阵列压到前景。其余区域变暗，一条窄亮带里红点沿行移动。

1. 列出实体位置、采样时刻与符号之间的对应关系。
2. 让扫描点、当前格与读数共用同一索引，逐项显出结果。
3. 冻结一个边界帧，检查看到的符号是否正好对应触点。

**复制后替换【主体】**

> 请用 $jianying-2d、$svg-animation、$gsap-core 制作原创镜头。参考回形针 Vol.128 01:59.20–02:04.90 的「数字串切到介质上的扫描点」手法（M12），使用自有或获授权的素材。给【主体】做 6 秒读取示意。横排一组示例符号，圈出相邻两位。让同一行的刻痕从上方盖到符号上，压暗邻行。第 3 秒开始红点沿选中行匀速走，读到哪一格就点亮对应符号。验收时，先列出符号与格子的对应关系。暂停在两处边界，检查光点和亮起的字符是否同步。默认横屏 1920×1080，帧率沿用已有项目，未指定时用 30 fps。交付可编辑动效源文件和无声 MP4 预览。保留分层素材，列出可替换的文字、数据和关键帧。

### N　尺度与阵列

[N06 百人图局部褪色并框出比例](https://xixitogether.github.io/paperclip-vol-reader/#motion-N06)　·　Vol.058　03:37.80–03:41.70　·　[练习同类手法](https://xixitogether.github.io/paperclip-vol-reader/lab.html#N)

人形图标排成紧密的红色方阵。右侧一列部分人形褪成轮廓，细框圈住这些图标，旁边浮现百分数。

1. 先规定每个图标表示多少，确定行列间距和视野范围。
2. 用同一单元复制出阵列，保持选中项可追踪，逐步拉远。
3. 在整体旁补总量和比例，不能按个数对应时标明示意。

**复制后替换【主体】**

> 请用 $jianying-2d、$gsap-core 制作原创镜头。参考回形针 Vol.058 03:37.80–03:41.70 的「百人图局部褪色并框出比例」手法（N06），使用自有或获授权的素材。给【主体】做 5 秒百格图。排十行十列，每格代表 1%。从右上依次让目标组图标褪成轮廓，框住已褪色的部分，旁边写出对应比例和分母。遇到不足一格的部分，以等宽矩形底条显示剩余比例，完整保留图标。验收时，用 12.5% 试算，应有 12 个完整轮廓和半格底条。检查图例明确指出框内是目标组。默认横屏 1920×1080，帧率沿用已有项目，未指定时用 30 fps。交付可编辑动效源文件和无声 MP4 预览。保留分层素材，列出可替换的文字、数据和关键帧。

### O　时间与轨迹

[O04 跨行扫亮月历标出时间窗口](https://xixitogether.github.io/paperclip-vol-reader/#motion-O04)　·　Vol.113　03:42.30–03:48.20　·　[练习同类手法](https://xixitogether.github.io/paperclip-vol-reader/lab.html#O)

十一月月历中，一个日期先带出金额。灰色高亮从它开始逐行铺开，到红色日期停下，右侧再伸出蓝色结果牌。

1. 选定时间起点、单位和固定参照物，标出关键时刻。
2. 用同一时钟推进位置和标签，过去的轨迹降低亮度。
3. 停在两条路径相交或状态切换时，核对先后与持续时间。

**复制后替换【主体】**

> 请用 $jianying-2d、$gsap-timeline、$gsap-core 制作原创镜头。参考回形针 Vol.113 03:42.30–03:48.20 的「跨行扫亮月历标出时间窗口」手法（O04），使用自有或获授权的素材。用 6 秒解释【主体】经过了多少天。按真实月份排好星期和日期，先点亮起点。让高亮带逐格前进，遇到周末从下一行开头继续，到终点换色停止。最后列出起止日期和经过天数，写明是否包含首日。验收时，按日历中的日期索引逐格着色，跳过月初空白格。用一次跨周例子核对首尾日口径。默认横屏 1920×1080，帧率沿用已有项目，未指定时用 30 fps。交付可编辑动效源文件和无声 MP4 预览。保留分层素材，列出可替换的文字、数据和关键帧。

## Skill 分工

技能名是制作助手的调用提示。名称前加 $，在支持这些技能的环境中使用。部分为自定义工作流，未安装时仍可用同一段动作描述在现有软件中制作。这些是制作建议，不能据此推断原团队用过哪些软件。

| Skill | 用于 | 具体任务 |
|---|---|---|
| `$jianying-2d` | 剪映与二维 | 把图解拆成独立文字和透明图片，设置位置、缩放、旋转或透明度关键帧。 |
| `$paperclip-edit` | 剪辑与合成 | 安排底片、图解和画中画的剪辑点，检查动作能否衔接。 |
| `$hyperframes` | 二维图解 | 用 HTML、SVG 和可定位的时间轴排版，生成可修改的画面源文件。 |
| `$svg-animation` | 路径与描边 | 将形状分层，用路径长度控制线条显现、擦除与沿线运动。 |
| `$gsap-timeline` | 错峰与停顿 | 用时间标签排好进场、主动作、停留和退场，让各层按同一进度播放。 |
| `$gsap-core` | 联动读数 | 用同一动画参数更新位置、比例和文字，便于定位到任意一帧。 |
| `$gsap-plugins` | 沿线运动 | 按项目可用的插件把箭头、标注与路径进度绑定，处理曲线与方向。 |
| `$huixingzhen` | 剪影与贴纸 | 把授权照片或自绘角色处理成带轮廓的独立图层，安排大画布中的动作。 |
| `$motion-canvas` | 程序化二维 | 用 TypeScript 场景中的信号驱动几何图形和文本，共用场景时间轴。 |
| `$manimce-best-practices` | 数学图解 | 用 Manim Community 的参数和更新函数同步绘制曲线、公式与坐标。 |
| `$paperclip-industrial-animation` | 工业剖面 | 核对装配关系，确定剖面和零件分离方向，规划机械运动。 |
| `$blender-animation` | 三维运动 | 设置物件原点、父子关系、约束和关键帧，检查运动曲线。 |
| `$blender-camera-framing` | 透视对位 | 用实拍的角点、地平线和构图边界校准相机。 |
| `$blender-cameras` | 运镜与焦点 | 安排镜头轨迹、焦距和对焦目标，让前后景变化有依据。 |
| `$blender-geometry-nodes` | 阵列与轨迹 | 在曲线或表面上实例化单元，控制间距、数量和轨迹。 |
| `$blender-compositing` | 遮罩与合成 | 分开前景、遮挡和发光层，在合成中控制它们的覆盖范围。 |
| `$blender-stylized-npr` | 技术线稿 | 把模型的轮廓、可见边和剖面区分成不同线条。 |
| `$blender-pbr-materials` | 表面材质 | 调整粗糙度、反射和透明度，让相邻部件容易区分。 |
| `$blender-lighting-lookdev` | 灯光与材质测试 | 安排主光与轮廓光，查看高光在运动时是否仍能说明形状。 |
| `$blender-rendering` | 渲染与模糊 | 为运动镜头测试采样、边缘与运动模糊，输出序列或底片。 |
| `$blender-simulation` | 物理模拟 | 给需要模拟的物件设定碰撞边界，先低精度试算，再缓存稳定结果。 |
| `$blender-weather-fx` | 气氛与天气 | 按远近安排雾、雪与风向，控制密度和层次。 |

以上 22 项用于案例推荐。额外选择“剪映分轨”时，提示词会指定 $jianying-601 创建独立草稿，$jianying-2d 负责图解分层。原生图层的范围取决于实际素材、草稿工具和剪映版本。

## 原片与本次复查

- 首版 48 例来自 37 期。沿用原片段与编号，复查 48 例，修订 10 条原片描述，补充每例检查方法。地图、时间、机械等交叉手法可通过关键词找到原编号。
- 本次补录 182 例，逐期覆盖 177 期。每一例按一个主要手法分组。230 是案例总数，同一种动作在不同镜头里可能有多种用途。
- 从 177 份参考文件提取 14,044 个关键帧，每期选 12 个位置定位。再对候选片段用相邻帧核对，保留便于观察手法的短片段。结果不代表对全系列逐帧穷举。
- 参考文件的标称帧率分布为 97 期 30 fps、72 期 25 fps、8 期约 29.97 fps，未发现 60 fps。不同版本的交付或转码可能有差异。无声 WebP 预览已抽帧，不能据此判断源文件帧率。
- 文稿按相邻段首定位，自动转写可能有误。案例取画面现象，图表中的数字和引语请另核对来源、单位、分母和舍入方式。

原片及其画面归各自权利人。片段用于辨认手法和对照分析，另做视频请使用自有或获授权的素材。
