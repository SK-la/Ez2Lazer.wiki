Hit Mode
- 自5-3日后，判定模式将同时修改计分系统。
- 对于BMS系列、EZ2AC判定，不考虑combo加成
> BMS系列统一使用 EX Score, 见: [iidx.org文章](https://iidx.org/compendium/exscore)

> EZ2AC 数据见: [namu.wiki文章](https://namu.wiki/w/EZ2AC%20%EC%8B%9C%EB%A6%AC%EC%A6%88/%ED%8C%90%EC%A0%95%EA%B3%BC%20%EC%A0%90%EC%88%98%EC%B2%B4%EA%B3%84)

> Malody 数据见: [moegirl.org文章](https://mzh.moegirl.org.cn/Malody#.E5.88.86.E6.95.B0)

> O2Jam 由于机制过于复杂，这里简化忽略加成，只考虑50%比例；原始算法参考: [文章](https://games.sina.com.cn/o/z/jyt/2005-01-11/197476.shtml)

| 305  | 300  | Good  | OK | Meh       | Miss      | Poor   | MapTo       |
|------|------|-------|----|-----------|-----------|--------|-------------|
| Cool |      | Good  |    | Bad       | Miss      |        | O2Jam       |
| 1/8  | -    | 3/8   | -  | 25/48     | NoHit     | -      | BeatLength  |
| -    | -    | -     | -  | -         | -         | -      | -           |
| Kool | Cool | Good  |    | Miss      | Fail      |        | Ez2Ac       |
| 1/60 | 2/60 | 5/60  | -  | 6/60      | 7/60      | -      | Frame       |
| -    | -    | -     | -  | -         | -         | -      | -           |
| Kool | Cool | Good  |    | Bad       | Poor      | KPoor  | BMS         |
| 16.7 | 33.3 | 116.7 | -  | ±250      | -500/+150 | NoNote | IIDX        |
| 15.0 | 30.0 | 60.0  | -  | ±200      | -1000     | NoNote | LR2 Hard    |
| 15.0 | 45.0 | 112.0 | -  | -165/+210 | -500/+150 | NoNote | Raja Normal |
| 20.0 | 60.0 | 150.0 | -  | -220/+280 | -500/+150 | NoNote | Raja Easy   |
| -    | -    | -     | -  | -         | -         | -      | -           |
| Best | Cool | Good  |    |           | Miss      |        | Malody      |
| 20.0 | 60.0 | 94.0  | -  | -         | 150       | -      | E(Hard)     |
| 44.0 | 84.0 | 118.0 | -  | -         | 150       | -      | B(Easy+)    |

Health Mode

| 305   | 300   | 200   | 100  | 50   | Miss | Poor   | MapTo     |
|-------|-------|-------|------|------|------|--------|-----------|
| 0.4%  | 0.3%  | 0.1%  | -    | -1%  | -6%  | -0%    | Lazer     |
| -     | -     | -     | -    | -    | -    | -      | -         |
| Cool  |       | Good  |      | Bad  | Miss |        | O2Jam     |
| 0.3%  | -     | 0.2%  | -    | -1%  | -5%  | -      | O2 Easy   |
| 0.2%  | -     | 0.1%  | -    | -7%  | -4%  | -      | O2 Normal |
| 0.1%  | -     | 0.0%  | -    | -5%  | -3%  | -      | O2 Hard   |
| -     | -     | -     | -    | -    | -    | -      | -         |
| Kool  | Cool  | Good  |      | Bad  | Poor | []Poor | BMS       |
| 0.16% | 0.16% | -     | -    | -5%  | -9%  | -5%    | IIDX Hard |
| 0.10% | 0.10% | 0.05% | -    | -6%  | -10% | -2%    | LR2 Hard  |
| 0.15% | 0.12% | 0.03% | -    | -5%  | -10% | -5%    | Raja Hard |