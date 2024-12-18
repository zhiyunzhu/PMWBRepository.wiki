
# この WIki の使い方

## 記事の階層構造
| レベル1 | レベル2 | 用途 |
|:-- |:-- |:-- |
| HowToWriteWiki | - | このページ。Wiki の使い方についての記事|
| 受入チェックリスト | - | 新規参画者が開発に参加するまでに何を終わらせる必要があるかのチェックリスト|
| FY〇〇やること | - | 現在の年度で計画されている活動についての記事を書く |
| Suite／PMWB問い合わせ（無錫移管） | - | Suite／PMWBの問い合わせについて無錫移管した時の資料 |
| PMWB体制図 | - | 体制図 |
| 検討内容 | - | 調べたこと・検討したことを置く。必要に応じ適切な場所に記事を移動する|
| PMWB 用語集 | - | 開発で使う用語の意味や由来を書く |
| リンク集 | - | この manage にない情報がある場所やよく使う外部システムへのリンク |
| 管理プロセス| - | お仕事のルールを置く |
| リリース | - | 商用環境へのリリース手順などを置く |
| 環境 | - | 商用・ステージング環境や、開発環境の情報を置く|
| AP開発技術 | - | AP 開発のノウハウを置く |
| 基盤開発技術 | - | 基盤開発のノウハウを置く|
| 外部申請(ITMNow・他部署) | - | ITMNow 化された X-NET 基盤の各種申請の設定や Box 上の申請書のリンクを記録、申請内容の変更時に随時修正する |  
| Scrumイベント | - | Scrum でのデモなどで使う記事を置く |
| QA対応記録 | - | QAに対する調査結果や対応方法を記録する |
| Tips | - | 技術的なTips、ビジネス的なTips |
| 個人メモ | - | 個人毎のメモ、Work資料、Tips、等々 |
| いらないもの置き場 | - | ゴミ箱。いらないと思うけど確信がないものを置く |

## Wiki 記法
↓を参考にして書いてね。

wi の参照
#100
#200
#400

```
#100
#200
#400
```

## query の参照
WYSIWYG メニューの「クエリ結果]から、クエリの結果のWI一覧が参照できる

::: query-table 46fe7b98-a644-4286-911d-e379b2f91c88
:::


```c
::: query-table 46fe7b98-a644-4286-911d-e379b2f91c88
:::
// 操作の結果、上記のような記述(クエリGUID)が追加され、表示の際に展開される
```


#Introduction 
It is wiki repository.
Don’t hesitate to create and modify Wiki!!
Maybe tfs2018 support wiki feature.
After update managepmwbv, this repository will be migrated to tfs2018 wiki.
#1
## markdown memo

`引用記法`
>引用記法。ネスト可能
>>引用記法。ネスト可能
```
`引用記法`
>引用記法。ネスト可能
>>引用記法。ネスト可能
```
---

``バッククオートはShift+@` `` 

`バッククオートはShift+@`

--- 

` <span style="color: red; ">赤文字</span> `
<span style="color: red; ">赤文字</span>

---

` [googleへのリンク](https://www.google.co.jp/) `
[googleへのリンク](https://www.google.co.jp/)

---
```
|ここに|項目を|入れます|
|:-|-:|:-:|
|ここから|テキストを|入れていきます|
|昨日|今日|明日|
```

|ここに|項目を|入れます|
|:-|-:|:-:|
|ここから|テキストを|入れていきます|
|左寄せ|右寄せ|中央|
- 1行目に項目名を「|」で区切って記入
- 2行目に「-」を項目の数だけ区切って記入
- 2行目の「-」の両端に「:」をつけることで、どこに寄せるか指定可能
- 3行目以降に実際のデータを書く
- 左右両端の「|」は省略可能
- 整形のための半角スペース・タブは省略可能

---
### 画像
Edit から添付ファイルのマークで画像を挿入できるよ
![ads_component.drawio.png](/.attachments/ads_component.drawio-5dc0b95b-9b3c-4fc3-be3d-4eefa705d8ea.png)
画像の例

![デモ動画_品質上流-エラー定点観測.gif](.attachments/デモ動画_品質上流-エラー定点観測-77a89001-9bb3-4898-bd0d-8a44ec04b492.gif)
gif アニメも動く

>> hoge
>> fuga
```
>> hoge
>> fuga
```

``` 
const count = records.length;
```

引用符でシンタックスハイライト
```cs
// コメントもそれっぽい色で
Console.WriteLine("Hello, World!");
```


- [ ] A
- [x] B

```
- [ ] A
- [x] B
```

:smile:
```
:smile:
```

$$
\sum_{i=1}^{10} t_i
$$


$$
\int_0^\infty \mathrm{e}^{-x}\,\mathrm{d}x
$$     

<details>
<summary>クリックすると折りたたみ展開される見出し</summary>
折りたたみで見えなくなる本文
</details>

```
<details>
<summary>見出し</summary>
折りたたみで見えなくなる本文
</details>
```

::: mermaid
sequenceDiagram
  ユーザ    ->> +Vue         : ログインボタンクリック
  Vue      ->> +Laravel     : ログインAPI
  Laravel  ->> +Database    : SQL
    Note right of Database  : 認証テーブル参照
  Database ->> -Laravel     : Result
  alt ログイン成功
    Laravel ->> Vue         : success
  else 失敗
    Laravel ->> -Vue        : failure
  end
  Vue       ->> -ユーザ      : 結果表示
:::