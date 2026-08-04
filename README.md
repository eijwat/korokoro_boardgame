# KOROKORO Boardgame ころころ

**Chain the pips. Roll the die.**

[English](#english) | [日本語](#日本語)

---

## English

**KOROKORO** is a two-player abstract strategy game where every card is a die face. Build a road where **1→2→3→4→5→6** sit side by side in order — and the die rolls down it. Whoever completes the road, keeps the die. (*Korokoro* is the Japanese onomatopoeia for something small rolling along.)

**Play in your browser:** open `korokoro.html`. No install, no server, no dependencies. One file, ~33KB.

### How to play

- A shared deck of **40 cards**: six each of pips **1–6**, plus **4 blank** cards. You hold 3.
- Take turns placing one card on the 7×7 board — the first goes in the center, then any empty cell edge-adjacent to a card. Draw one afterwards.
- If a road runs through the card you just placed — **a 2 next to the 1, a 3 next to that 2, all the way up to 6** — the die is complete! The road may bend freely, but may not visit a card twice. **A blank becomes whatever pip is missing.** The six cards leave the board and are yours. Detection is automatic.

### Scoring

| Roll | Points |
|---|---|
| Each completed die | 1 pt |
| Rolled without using a blank | +1 pt |
| The road is a perfectly straight line | +1 pt |

When the deck and both hands run out, the higher total wins.

### Tips

- Never hand your opponent a road that is one card from rolling — a chain up to 5 is a feast for whoever holds a 6. The classic dots-and-boxes dilemma, in pips.
- The board is only 7×7. Space runs out; contact is inevitable. The empty ground a rolled die leaves behind is the next battlefield.
- A stray card with the wrong number is a roadblock. Cutting an opponent's 4 off from every possible 5 is as good as scoring.
- The single pip of the 1 is red, in the tradition of Japanese dice.

### Features

- **vs CPU** or **2-player** hot-seat mode
- Japanese / English interface with automatic browser-language detection and live toggle
- Pure algorithmic CPU opponent (path search, threat detection, chain-building — no external AI)
- Single self-contained HTML file — easy to share, easy to host

*Status: v0.2 — rules are settling through playtesting. Feedback welcome.*

### GitHub Pages

[GitHub Pages](https://eijwat.github.io/korokoro_boardgame/)


---

## 日本語

**KOROKORO（ころころ）**は、カード1枚がサイコロの目になる2人用アブストラクトゲームです。**1→2→3→4→5→6**が順番に隣り合う道ができたら、サイコロがその道を転がり抜けます。道を完成させた人がサイコロを獲得。

**遊び方：** `korokoro.html` をブラウザで開くだけ。インストール不要、サーバー不要、外部依存なし。1ファイル約33KBです。

### ルール

- 共通の山札は**40枚**（**1〜6**の目が各6枚＋**無印**4枚）。手札は3枚。
- 交代で1枚ずつ7×7の盤に置きます。最初の1枚は中央、以降はカードと辺で接する空きマスへ。置いたら山札から1枚補充。
- いま置いたカードを通って、**1の隣に2、2の隣に3……6まで**一本の道がつながったら完成！道は自由に曲がってOK、同じカードを2回通るのはダメ。**無印は足りない目に化けます。**完成した6枚は盤から消え、置いた人のものになります。判定は自動です。

### 得点

| 完成 | 得点 |
|---|---|
| サイコロ1個 | 1点 |
| 無印を使わず完成 | +1点 |
| 道が一直線 | +1点 |

山札と両者の手札が尽きたら終了。合計点の多い方が勝ちです。

### コツ

- 「あと1枚で完成」の道を相手に渡さないこと。5まで通った道は、6を持つ誰かのごちそうです。ドット＆ボックスのあのジレンマが、サイコロの目で甦ります。
- 盤は7×7しかありません。空間は必ず尽き、接触は避けられません。サイコロが転がったあとの空き地が、次の戦場です。
- 違う数字のカードは道路封鎖になります。相手の4をすべての5から切り離せたら、それは得点に匹敵する一手です。
- 1の目だけ朱色なのは、日本のサイコロの伝統へのオマージュです。

### 特徴

- **CPU戦**／**2人対戦**（交互プレイ）
- 日本語／英語インターフェース。ブラウザ言語の自動判定＋いつでも切り替え可能
- CPUは純アルゴリズム（経路探索＋脅威検出＋連鎖構築。外部AIは不使用）
- 自己完結の単一HTMLファイル——共有も公開も簡単

*現在 v0.2 — プレイテストでルールを調整中。感想歓迎です。*

### GitHub Pages

[GitHub Pages](https://eijwat.github.io/korokoro_boardgame/)
