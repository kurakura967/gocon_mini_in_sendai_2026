---
marp: true
title: encoding/json/v2のUnmarshalはこう変わった：内部実装で見る設計改善
author: kurasawah
theme: default
style: |
  section:not(.title) {
    display: flex;
    flex-direction: column;
    justify-content: flex-start !important;
    align-items: stretch !important;
    padding: 50px 60px;
  }
  section:not(.title) h1 {
    margin-top: 0;
    margin-bottom: 20px;
  }
  .columns {
    display: flex;
    align-items: flex-start;
    gap: 40px;
  }
  .columns > div {
    flex: 1;
  }
---
<!--
paginate: true
-->

<!-- _class: title -->
# encoding/json/v2のUnmarshalはこう変わった

~ 内部実装で見る設計改善 ~

Go Conference mini in Sendai 2026

@kurasawah

---
# 自己紹介

<div class="columns">
<div>

![h:300 w:300](./images/icon.jpg)

</div>
<div>

**倉澤 大樹**(@kurasawah)

- 株式会社ZOZOでZOZOTOWNの検索機能の開発をしています
- GoとElasticsearchが好きです

</div>
</div>

---
# なぜ内部設計を追ったのか

- v2では処理速度、メモリ使用量、アロケーション回数が改善された
- 「なぜ改善されたのか？」を内部設計から理解したくなった
- 調べてみると、自分のコードにも活かせる設計パターンがあった

**今日話す4つの改善ポイント**
1. パッケージ分離
2. エラーの原因特定
3. オブジェクトの再利用（sync.Pool）
4. 効率的なバッファ管理

---
# v2のUnmarshal: 4つの改善ポイント

```go
func Unmarshal(in []byte, out any, opts ...Options) (err error) {
    dec := export.GetBufferedDecoder(in, opts...)
    defer export.PutBufferedDecoder(dec)
    xd := export.Decoder(dec)
    err = unmarshalDecode(dec, out, &xd.Struct, true)
    return err
}
```

| コード | 改善ポイント |
|--------|-------------|
| `export`オブジェクト | パッケージ分離 |
| `err` | エラーの原因特定 |
| `Get/PutBufferedDecoder` | オブジェクトの再利用（sync.Pool） |
| `Decoder`構造体 | 効率的なバッファ管理 |

---
# 改善点1: パッケージ分離

- **v1**: encoding/json 1パッケージに全機能が混在
- **v2**: jsontext（構文層）+ json（意味層）に分離

| パッケージ | 層 | 例 |
|-----------|-----|-----|
| jsontext | 構文層 | `{`, `"name"`, `:`, `"Alice"` ... |
| json | 意味層 | `"Alice"` → `User.Name` |

**なぜ良いか**
- 責務が分かれ、変更の影響範囲が限定される
- 構文層（jsontext）を単独で利用できる


---
# 改善点2: エラーの原因特定

`{"name":"Alice","age":"thirty"}` → User.Ageはint型なのでエラー

- **v1**: `cannot unmarshal string into Go struct field User.Age`
- **v2**: `cannot unmarshal JSON string into Go int within "/age"`
```go
// SemanticError (json層)
&SemanticError{
    JSONPointer: "/age",       // どこで
    JSONKind:    '"',          // JSON型（string）
    GoType:      reflect.TypeOf(int(0)), // 期待した型
    ...
}
```

**なぜ原因特定が容易か**
- JSONPointerで「どこで」、JSONKindで「何型が」失敗したか分かる

---
# 改善点3: オブジェクトの再利用（sync.Pool）

```
1回目: Unmarshal({"name":"Alice",...})
         ↓ Decoder取得
         ↓ 処理
         ↓ Poolへ戻す

2回目: Unmarshal({"name":"Bob",...})
         ↓ 同じDecoder再利用
```

- **v1**: 毎回ゼロ値初期化 → 呼び出しごとにメモリ確保
- **v2**: `GetBufferedDecoder`/`PutBufferedDecoder`でプール管理

**なぜ良いか**: 高頻度呼び出し時のアロケーションとGC圧力を削減

---
# 改善点4: 効率的なバッファ管理

`decodeBuffer` — 1つの`[]byte`を論理的に4分割

```go
type decodeBuffer struct {
    buf       []byte    // 入力全体を保持するバッファ
    prevStart int       // 前回読んだ値の開始位置
    prevEnd   int       // 前回読んだ値の終了位置
    rd        io.Reader // 入力元（ストリーミング対応）
}
```

**責務**: `prevStart`/`prevEnd`で前回値の位置を追跡
→ `buf[prevStart:prevEnd]`でコピーなしに前回値へアクセス可能


---
# 改善点4: decodeBufferの動作例

`{"name":"Alice","age":30}` を`"Alice"`まで読んだ状態：

| セグメント | 範囲 | 中身 |
|-----------|------|------|
| 読了済み | `buf[0:prevStart]` | `{"name":` |
| 前回値 | `buf[prevStart:prevEnd]` | `"Alice"` |
| 未読 | `buf[prevEnd:len]` | `,"age":30}` |

- 読み進めるたびに`prevStart`/`prevEnd`を更新するだけ
- 前回値にコピーなしでアクセス可能
- **v1**: 値ごとに新しい`[]byte`を切り出し → アロケーション発生

---
# まとめ: 標準ライブラリから学ぶ設計パターン

- **パッケージ分離**: jsontext + jsonによる責務の分離
- **エラーの原因特定**: SemanticErrorによる構造化エラー
- **オブジェクトの再利用**: sync.Poolによるアロケーション削減
- **効率的なバッファ管理**: decodeBufferによるコピーなしアクセス

<br>

