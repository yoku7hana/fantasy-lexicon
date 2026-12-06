# Manual 手册
fantasy-lexicon / *collection* / *volume* / *row*<br>
幻想词库 /《合集》/《册》/《行》

组（group）用于分类《行》，但不设层级。<br>
《表》，指 CSV。

编码 UTF-8（无 BOM）换行用 LF。

[新建《册》](#新建册)<br>
[新建组](#新建组)<br>
[追加《行》](#追加行)<br>
[修改《行》](#修改行)<br>
[删除《行》](#删除行)<br>
[追加素材](#追加素材)<br>
[追加资料](#追加资料)

## 新建《册》
````feat(<合集>): create <册>````

在《合集》文件夹下新建……
- 《册》文件夹，命名为 A，A =《册》。

打开《册》文件夹，新建……
1. 3 个文件夹，分别命名为 <br>detail glyphs visual source，各放一个 ````.gitkeep````
2. 《表》CSV，命名为 A_B，<br>A =《合集》，B =《册》。
3. ````lx--_id,en_name,zh_name,description````
3. README.md，一级标题为《册》 [ English 中文 ]。

在根 README 的对应 List 追加……
- ````![Incubating 孵化中](vocab/feathercount/glyphs/LXVF_0001.png) [<volume> <册>](<collection>/<volume>/)````

[新建组](#新建组) 对行进行分类<br>
[追加《行》](#追加行) 不分类


## 新建组
````feat(<合集>/<册>): create <组>````

在《册》文件夹下新建……
- 分组 CSV，命名为 A_group,<br>A =《表》。
- ````lx--g_id,en_name,zh_name,description````

G 分组表的 ID 前缀 =
- 对应《册》的 ID 前缀 + G

在《册》README，追加……
1. 链接 ````[<voulume> Group <册>分组](A_group.csv)````在一级标题下。
2. 二级标题为````<En Name> <中文名> [icon 图标](glyphs/<组 id>.png) [MD](detail/<组 id>.md)。````

在同《册》的《表》中，插入……
- group 列在 id 列和 en_name 列之间

[追加《行》](#追加行)


## 追加《行》
````data(<表>): add <en_name>````<br>
````data(<表>): add LX--_0000-0000````<br>
````data(<表>): add - group rows````<br>
````data(<表>): add - rows````

打开《表》CSV
1. 求 A，A = 现有 ID 最大值<br>````(Import-Csv info/species/info_species.csv).lxis_id | Sort-Object | Select-Object -Last 1````
2. 追加《行》的 ID = A + 1
3. 填入每列对应的值

在《册》README，追加……
1. ````- ID [icon 图标](glyphs/<id>.png) <En Name> <中文名> [MD](detail/<id>.md)````
2. 第一步有分组的，追加在对应分组的二级标题下，如果这是第一条，和标题隔一个空行。

在同册 detail 文件夹，追加……
- ID.md，一级标题 En Name 中文名

ID 分配原则
- 四位数字：从 0001 开始。
- **仅追加**：追加《行》 ID = 现有 ID 最大值 +1。
- **永不复用**：删除的 ID 永远空置，不分配新《行》。
- **永不重排**：修改内容，ID 不变。

description（描述）列
- 还没想好的写“-”
- 无话可说的写“无需描述。”

## 修改《行》
````data(<表>): update <en_name>````<br>
````data(<表>): update LX--_0000-0000````<br>
````data(<表>): update - group rows````<br>
````data(<表>): update - rows````

同步进行
1. 《表》.CSV
2. README.md
3. ID.md


## 删除《行》
````data(<表>): remove <en_name>````<br>
````data(<表>): remove LX--_0000-0000````<br>
````data(<表>): remove - group rows````<br>
````data(<表>): remove - rows````<br>

同步进行
1. 《表》.CSV
2. README.md
3. ID.md
4. 要删除素材的，<br>删除 detail glyphs visual 对应文件。

## 追加素材
````art(<表>): add glyph <ID>````<br>
````art(<表>): add visual <ID>````

在《册》文件夹下……

1. A =《表》
2. glyphs 绘制时以 32×32 为基准
3. 存放源文件 A_frame.aseprite 和<br> A_sheet.aseprite 到 source/
4. 存放导出文件：ID.png 和<br>A_sheet.png 到 glyphs/
5. 有插画的，存放 ID.png 和<br>A.png 到 visual/
6. 《册》README 里把````[图标] ()````改成<br> ````[图标] (glyphs/<ID>.png)````

以分组为目标的，
1. 步骤中的 A = 分组
2. 《册》README 里把二级标题 ````[图标] ()````改成<br> ````[图标] (glyphs/<组 ID>.png)````

## 追加资料
````docs(<表>): write LX--_0000````<br>
````docs(<表>): write LX--_0000-0000````

打开 detail/<ID>.md……
- 根据具体情况填写