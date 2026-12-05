# KIOXIA SSD換装手順（Clonezilla使用）

## 構成

- 旧SSD：現在のWindowsが入っているSSD
- 新SSD：KIOXIA EXCERIA BASIC
- マザーボード：ASRock B460M Pro4

---

# 1. Clonezillaでクローン

## 1-1. Clonezilla USBを作成

公式サイトからISOを取得

https://clonezilla.org/downloads.php

RufusでUSBメモリへ書き込む

https://rufus.ie/ja/

---

## 1-2. 新SSDを取り付け

PCの電源を切る。

KIOXIA SSDを空いているM.2スロットへ装着する。

---

## 1-3. Clonezillaを起動

電源投入時に

```
F11
```

を押してブートメニューを表示。

Clonezilla USBを選択。

---

## 1-4. Clonezillaの設定

順番に選択。

```text
Clonezilla live
↓
Japanese
↓
Keep
↓
Start Clonezilla
↓
device-device
↓
disk_to_local_disk
```

---

## 1-5. ディスク選択

### コピー元

```text
旧SSD
```

### コピー先

```text
KIOXIA SSD
```

注意：

コピー先の内容は全消去される。

---

## 1-6. クローン開始

確認画面で

```text
y
```

を入力。

クローン完了まで待つ。

---

# 2. 新SSDで起動確認

## 2-1. PCをシャットダウン

Clonezilla終了後

```text
poweroff
```

を選択。

---

## 2-2. 旧SSDを一旦外す

重要：

起動確認時は旧SSDを取り外す。

理由：

- BIOSが旧SSDを起動する場合がある
- クローン成功判定が分かりやすい

---

## 2-3. KIOXIAのみ接続

KIOXIA SSDだけ接続した状態で起動。

Windowsが正常起動したら成功。

---

# 3. 旧SSDを再接続

PCをシャットダウン。

旧SSDを再度取り付ける。

---

# 4. BIOS確認

起動時に

```
F2
```

または

```
Del
```

でBIOSへ入る。

Boot Priorityを確認。

### 1番目

```text
KIOXIA SSD
```

になっていることを確認。

保存して終了。

---

# 5. 旧SSDをデータドライブ化

## 5-1. Windows起動

KIOXIAから起動する。

---

## 5-2. ディスクの管理を開く

```
Win + X
↓
ディスクの管理
```

---

## 5-3. 旧SSD確認

容量を見て旧SSDを特定する。

間違ってKIOXIAを消さないこと。

---

## 5-4. パーティション削除

旧SSDの各パーティションを右クリック。

```text
ボリュームの削除
```

を実行。

削除後

```text
未割り当て
```

になる。

---

## 5-5. 新しいボリューム作成

未割り当て領域を右クリック。

```text
新しいシンプル ボリューム
```

を選択。

以下を設定。

```text
容量：最大
ドライブ文字：D
ファイル形式：NTFS
```

---

## 5-6. 完了

エクスプローラーで

```text
D:
```

として利用可能になる。

用途例：

- Steamゲーム
- 写真
- 動画
- ダウンロード保存先
- バックアップ

---

# 最終構成

```text
KIOXIA SSD（C:）
└ Windows

旧SSD（D:）
└ データ保存
└ Steam
└ バックアップ
```

この構成が最も管理しやすく、トラブルも少ない。