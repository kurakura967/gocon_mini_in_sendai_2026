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

`{"name":"Alice","age":30}` を`"Alice"`まで読んだ状態：

```
buf: {"name":"Alice","age":30}
     |  読了済み  |前回値 |  未読   |
     {"name":      "Alice" ,"age":30}
              ↑         ↑
          prevStart  prevEnd
```

- 前回値(`"Alice"`)にコピーなしでアクセス可能
- io.Readerからの逐次読み込み（ストリーミング）にも対応

**応用**: バッファを論理分割すると、再利用とストリーミングを両立できる

---
# まとめ: 標準ライブラリから学ぶ設計パターン

| 改善 | v2での実装 | 自分のコードへの応用 |
|------|-----------|-------------------|
| パッケージ分離 | jsontext + json | 低レベル/高レベルを分ける |
| エラーの原因特定 | SemanticError | 必要な情報をエラーに含める |
| オブジェクトの再利用 | sync.Pool | 高頻度オブジェクトをプール |
| 効率的なバッファ管理 | decodeBuffer | バッファの論理分割で再利用 |

<br>

**標準ライブラリのコードを読むと、自分のコードに活かせる設計パターンが見つかる**

---
