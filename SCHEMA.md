# Data Schema 数据规范

前注：
1. 最小单位 = 一个条目（一条 CSV 行）
2. group 是最小单位的上一级分组（不参与文件夹级别）
3.  0000 是4位数字的占位 ID，实际 ID 从 0001 开始。
4. 二级文件夹 = info / stat / vocab
5. 仓库中所有双语内容英文在前，中文在后。<br>需要违反的用括号包裹在后的文本。

## Directory Structure 目录结构

根目录 - 二级文件夹（assets 除外） - 三级文件夹 - 具体内容：
1.  README.md - 总览，展示
2. CSV - 数据本体
3. 文件夹 - 美术素材，被引用的文本资料<br>（vocab 除外的二级文件夹下被引用的美术素材存放在 assets）
4. groupCSV - 分组数据本体

特殊二级文件夹（assets）- 三级文件夹 - 四级文件夹 - 具体内容
1. 三级文件夹：现有 icon（图标）， visual（视觉原画）。
2. 四级文件夹：复刻其它二级文件夹（assets、vocab 除外）下的三级文件夹
3. 具体内容：被引用的美术素材。

## ID

格式：LXAB_0000
1. LX - 仓库名称后半段 lexicon 缩写
2. A - 二级文件夹名称首字母
3. B - 三级文件夹名称首字母
4. 0000 - 4位数字

注意
1. **仅追加**：新条目 ID = 所在 LXAB 的最大 ID +1。
2. **永不复用**：删除的 ID 永远空置，不分配新条目。
3. **永不重排**：修改内容，ID 不变。

特殊格式：LXAB[G]_0000
- G -  最小单位的上一级分组（不参与文件夹级别）名称的首字母

## File Naming 文件命名规则

A_B（CSV 名称）
1.  A - 二级文件夹
2. B - 三级文件夹

A_B_group（groupCSV 名称）
- _group - 直接照抄

LXAB_0000 （美术素材，被引用的美术素材，文本资料）
1. 与引用、指向的条目 ID 一致。<br>
↓ 后缀添接 ↓
2. 首要美术素材（icon下的，vocab下具备唯一性的）和文本资料，无需添接后缀。
3. _visual - visual下的美术素材
4. _sheet - 美术素材集合

## CSV Headers 表头

CSV 数据本体（基础框架）
- lxab_id,en_name,zh_name,description
- ID,英文名称,中文名称,描述

groupCSV 特化
1. 修改 lxab_id 为 lxabg_id

其他特化
1. 有分组的，添加 group 列，在 id 和 en_name 之间。
2. description 永远位于最后一列。
3. 新列添加在 zh_name 和 description 之间。

## Name Usage 名称提及

在 CSV 数据本体中
1. en_name - 单词首字母大写，用下划线分隔
2. zh_name - 不用空格和符号

在 README.md 中
1. en_name - 同上，用空格分隔
2. zh_name - 同上

## References 引用

有分组的 CSV 数据本体对 group（分组名称）的引用
- group 列的值，分组数据本体中应存在对应条目<br>（该值应与 en_name 一致）

README.md 中的引用以及格式
1. 二级标题（分组名称）：<br>## 英文 中文 [图标]() [MD](detail/LXABG_0000.md)
2. 条目： <br> - LXAB_0000 英文 中文 [图标]() [MD](detail/LXAB_0000.md)

## Encoding 编码
- UTF-8，不带 BOM
- 换行一律 LF
- 文件末尾保留一个换行
- 字符串含逗号或半角双引号时，用一组半角双引号包裹字符串，<br>在被包裹的字符串中：半角双引号换成半角单引号或其他类型引号

## Notes 补充
- description（描述）无话可说的，写“无需描述。”
- description（描述）还没想好的，写“-”
