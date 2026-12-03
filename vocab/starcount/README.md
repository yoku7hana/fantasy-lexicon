# Starcount 星星计数器
14 glyphs derived from star shapes, with 14 corresponding stages, used to mark stat key values.<br>
由星形推演而成的 14 个字形，以及相应的 14 个阶段，用于标注 stat 键的数值。

## Stage 阶段
Stages 0-11 are ordinary values; stages 12-13 are transcendent. The scale runs 0-139, and 140 is left vacant — a value the counter can no longer mark. Exact values are marked as glyph + offset: Mound Effigy +5 = 5.<br>
阶段 0 到 11 是常规数值，阶段 12 到 13 是超越常规的数值。数值范围是 0 到 139，140 空置——这个数值已经无法用计数器标注。精确值的标注方式为 [ 字形 + 偏移 ]：山丘像 +5 = 5。

1. ![Mound Effigy](glyphs/LXVS_0001.png) Mound Effigy 山丘像 0 (0-9)
2. ![Lozenge Star](glyphs/LXVS_0002.png) Lozenge Star 菱星 1 (10-19)
3. ![Obelisk Effigy](glyphs/LXVS_0003.png) Obelisk Effigy 方尖像 2 (20-29)
4. ![Shield Star](glyphs/LXVS_0004.png) Shield Star 盾星 3 (30-39)
5. ![Starfall Effigy](glyphs/LXVS_0005.png) Starfall Effigy 星落像 4 (40-49)
6. ![Morning Star](glyphs/LXVS_0006.png) Morning Star 晨星 5 (50-59)
7. ![Laurel Effigy](glyphs/LXVS_0007.png) Laurel Effigy 月桂像 6 (60-69)
8. ![Young Star](glyphs/LXVS_0008.png) Young Star 幼星 7 (70-79)
9. ![Palm Effigy](glyphs/LXVS_0009.png) Palm Effigy 棕榈像 8 (80-89)
10. ![Wind Star](glyphs/LXVS_0010.png) Wind Star 风星 9 (90-99)
11. ![Goddess Effigy](glyphs/LXVS_0011.png) Goddess Effigy 女神像 10 (100-109)
12. ![Elder Star](glyphs/LXVS_0012.png) Elder Star 长星 11 (110-119)
13. ![Headless Effigy](glyphs/LXVS_0013.png) Headless Effigy 断首像 12 (120-129)
14. ![Evening Star](glyphs/LXVS_0014.png) Evening Star 暮星 13 (130-139)

## Verses 诗句

![山丘像](glyphs/LXVS_0001.png) 夜空下的山丘，一切的起点。<br>
![菱星](glyphs/LXVS_0002.png) 在山丘之上，人类建起了城堡。<br>
![方尖像](glyphs/LXVS_0003.png) 高度繁荣的文明，为自身树立纪念碑。<br>
![盾星](glyphs/LXVS_0004.png) 观测到末日的预兆，制造徒劳的盾墙。<br>
![星落像](glyphs/LXVS_0005.png) 飞星坠落，毁灭一切。<br>
![晨星](glyphs/LXVS_0006.png) 黎明，天边又升起一颗晨星。<br>
![月桂像](glyphs/LXVS_0007.png) 土地上长出大树。<br>
![幼星](glyphs/LXVS_0008.png) 星星还是幼年。<br>
![棕榈像](glyphs/LXVS_0009.png) 大树成长，开枝散叶。<br>
![风星](glyphs/LXVS_0010.png) 那么渺小，却在风中飘摇。<br>
![女神像](glyphs/LXVS_0011.png) 大树变成了一尊女神的雕像。<br>
![长星](glyphs/LXVS_0012.png) 女神。是避风港。<br>
![断首像](glyphs/LXVS_0013.png) 女神的雕像失去头部。<br>
![暮星](glyphs/LXVS_0014.png) 夕阳和晚霞中那一抹极度悲伤的惨黄。

## ## Design 设计

Starting from a basic triangle (3 edges), the edge count increases while the top point is kept. Odd indices are flat-based effigies; even indices are radiating stars. Total edges = index + 2.<br>
从基础的三角形（边数 3）开始，增加边数，并且保持顶端的尖角。序号为奇数的是平底的“像”，序号为偶数的是放射状的“星”。图形的总边数 = 序号 + 2。

From index 6 onward, standard n-pointed stars appear: index 6 is a four-pointed star, 8 a five-pointed star, 10 a six-pointed star, 12 a seven-pointed star, and 14 an eight-pointed star.<br>
从序号 6 的图形开始，形成了标准的 n 角星：序号 6 是四角星、序号 8 是五角星、序号 10 是六角星、序号 12 是七角星、序号 14 是八角星。

Each glyph's fill colour begins at H230 (HSV, deep blue) for the Mound Effigy (index 1) and increases by 15 along the hue wheel for each stage, wrapping past 360 back to 0, until the Evening Star (index 14) ends at H65 (HSV, yellow with a faint green).<br>
每个图形的固有色从山丘像（序号 1）的 H230（HSV，深蓝色）开始，在色相条上向右依次增加 15，中间会越过 H（HSV）的最大值 360，回到 0 继续增加，直到暮星（序号 14）的 H65（HSV，黄色微微偏绿）结束。





