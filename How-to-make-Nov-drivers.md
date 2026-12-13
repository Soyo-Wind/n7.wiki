n7 (Nov) 基盤上で動作するデバイスドライバの設計・実装・ビルド・組み込み・呼び出しまでの全工程を解説する開発マニュアルです。

---

## 1. アーキテクチャと設計原則

Nov のドライバは、従来のOSカーネルモジュールとは根本的に異なる「無状態な RX（実行専用）コードと R（読み取り専用）定数の束」として設計されています。

### 1.1 厳守すべき制約事項

1. **書き込み可能（RW）領域を持たない**
   * ドライバコードはブートローダー（`core/nov_load.c`）によってメモリに展開された後、`W^X`ポリシーに基づき、RX（読み取り・実行のみ）ページとして封印されます。
   * グローバル変数や `static` な非定数変数（`.data`/`.bss`）を書き換えるとページフォルトが発生します。
   * 状態（初期化フラグ、カーソル位置、キャリブレーション値など）はすべて、呼び出し側（ペイロード）が RW 領域に確保して渡す コンテキスト構造体 (`void *raw_ctx`) に保持してください。

2. **完全なスタンドアロン（Freestanding）環境**
   * コンパイル時には `-ffreestanding -fno-builtin -fno-stack-protector -mno-red-zone -fPIC -fno-plt` が指定されます。
   * 標準Cライブラリ（`libc`）は一切使用できません。使用可能なヘッダは `<stdint.h>`、`<stddef.h>`、`<stdbool.h>` および `header/`・`amd64/` 配下の内部ヘッダのみです。
   * リンク時に `.got`、`.plt`、`.rela*` 等の再配置セクションはすべて破棄（`/DISCARD/`）されるため、位置独立（PIC）で自己完結するコードを書く必要があります。

3. **遅延初期化（Lazy Initialization）パターン**
   * Nov には起動時にドライバの `init()` を一括呼び出しする仕組みはありません。
   * ドライバのエントリポイント関数が呼ばれた際、コンテキスト内の `initialized` フラグを確認し、未初期化であれば初回呼び出し時にハードウェアの初期化とコンテキストのセットアップを実行します。

4. **マルチレベル CPU 最適化と JII パッチ**
   * ビルドシステムはすべてのドライバを `base` (x86-64-v1)、`v2`、`v3`、`v4` の4段階で自動コンパイルし、`script/pack_nov.py` で1つの `.nov` バイナリにパッケージングします。
   * 起動時（Just-In-Init）にローダーが CPU 機能（SSE/AVX2/AVX-512等）を判定し、最適なバリアントまたはパッチスロットを自動適用します。

---

## 2. ディレクトリ構成と関連ファイル

ドライバ開発に関わるリポジトリ内の主要ファイルは以下の通りです。

```text
n7/
├── header/
│   ├── nov_abi.h          # 共通ABI、ステータスコード、カテゴリ構造体、nov_table_t 定義
│   ├── nov_driver_fmt.h   # カテゴリID (nov_category_t)、64バイト固定ヘッダ (nov_drv_header_t)
│   ├── nov_drv_define.h   # ヘッダ定義用補助マクロ (NOV_DEFINE_DRIVER)
│   ├── nov_patch.h        # JII バイナリパッチ定義 (NOV_PATCHABLE マクロ等)
│   └── nov_<category>.h   # 各カテゴリのコンテキスト・戻り値・関数ポインタ型定義
├── amd64/
│   ├── nov_driver.ld      # ドライバ専用リンカスクリプト (.nov_header を先頭 0x0 に配置)
│   ├── boot_entry.s       # EMBED_DRIVER マクロによるドライババイナリのカーネル埋め込み
│   ├── io.h               # ポートI/O (arch_port_in8/out8) および MMIO 読み書きヘルパー
│   └── cpu.h              # CPU制御 (arch_read_cycles, arch_cpu_relax, arch_halt_forever)
├── driver/
│   └── <category>/        # 各カテゴリのドライバ実装 (.c)
├── script/
│   └── pack_nov.py        # 4バリアントの結合、オフセット計算、パッチテーブル生成スクリプト
├── drvlist                # ビルド対象ドライバの登録リスト
└── build.sh               # ビルド・QEMUテスト実行スクリプト
```

---

## 3. ドライバ実装の手順

### Step 1: カテゴリと ABI 仕様の定義（`header/`）

1. **`header/nov_driver_fmt.h` からカテゴリIDを選択**
   実装するデバイスに対応する `nov_category_t` を確認します（例: `NOV_CAT_DEBUG`、`NOV_CAT_DISPLAY`、`NOV_CAT_IRQ`、`NOV_CAT_POWER`）。既存の分類に当てはまらない場合は `NOV_CAT_USER` を使用します。

2. **専用ヘッダの確認または新規作成（`header/nov_<category>.h`）**
   ペイロードとドライバ間で共有する以下の3つを定義します。
   * **コンテキスト構造体**: ペイロードが確保する状態保存用構造体（先頭や末尾に `uint8_t initialized;` を含めるのが定石です）。状態が不要なドライバ（例: `amd64_power.c`）では定義不要です。
   * **戻り値構造体 / ステータス**: `nov_status_t`（`NOV_OK`、`NOV_ERR_INVALID_ARG` 等）を含む戻り値型。
   * **エントリポイント関数ポインタ型**: 第1引数は必ず `void *raw_ctx` とします。

例: `header/custom.h`
```c:custom.h
#pragma once
#include <stdint.h>
#include <stddef.h>
#include "nov_abi.h"

typedef struct {
    uint16_t io_base;
    uint8_t  initialized;
    uint8_t  _pad[5];
} custom_ctx_t;

typedef struct {
    nov_status_t status;
    uint32_t     _pad;
    uint64_t     data;
} nov_custom_result_t;

typedef nov_custom_result_t (*nov_custom_fn)(void *raw_ctx, uint32_t command);
```

---

### Step 2: ドライバ本体の実装（`driver/<category>/<name>.c`）

`driver/` 配下にソースファイルを作成し、以下の構造で実装します。

#### ① エントリポイント関数（`.text.rx_entry`）
公開するエントリポイント関数には、必ず `__attribute__((section(".text.rx_entry"), used))` を付与します。リンカスクリプト `amd64/nov_driver.ld` により、このセクションがコード領域の先頭付近に配置されます。

#### ② 64バイト固定ヘッダ（`.nov_header`）
ファイルの末尾に `nov_drv_header_t` 型の構造体 `__nov_drv_hdr` を `__attribute__((section(".nov_header"), used))` 付きで定義します。これにより、バイナリの先頭 `0x00` ～ `0x3F` の64バイトにメタデータが配置されます。

| フィールド | 型 | 設定値・説明 |
| :--- | :--- | :--- |
| `magic` | `uint64_t` | 必ず `NOV_DRV_MAGIC` (`0x4E4F5644525601ULL`) を指定 |
| `abi_version` | `uint32_t` | 必ず `NOV_ABI_VERSION` (`0`) を指定 |
| `category` | `uint32_t` | `nov_category_t` の値（例: `NOV_CAT_USER`） |
| `tier` | `uint32_t` | `NOV_TIER_OFFICIAL` / `NOV_TIER_EDUSER` / `NOV_TIER_NTESTED` のいずれか |
| `code_size` | `uint32_t` | **`0` を指定**（ビルド時に `pack_nov.py` が実コードサイズを自動計算して上書き） |
| `rx_offset` | `uint32_t` | **`0` を指定**（ビルド時に `pack_nov.py` がエントリシンボルのオフセットを上書き） |
| `ctx_size` | `uint32_t` | `sizeof(custom_ctx_t)`（コンテキスト不要な場合は `0`） |
| `device_uid` | `uint64_t` | 物理デバイスや I/O ポート・MMIO ベースアドレス等を識別する一意の 64bit ID |
| `name` | `char[24]` | **最大23文字 + NULL終端**のドライバ識別名（24バイト目まで埋まるとロード時に拒否されます） |

#### 完全な実装テンプレート

例: `driver/user/custom.h`
```c:driver/user/custom.h
#include <stdint.h>
#include <stddef.h>
#include "nov_abi.h"
#include "nov_driver_fmt.h"
#include "nov_custom.h"
#include "io.h"
#include "cpu.h"

#define DEFAULT_IO_PORT 0x300

static void hw_init(uint16_t port) {
    arch_port_out8(port + 1, 0x01);
}

__attribute__((section(".text.rx_entry"), used))
nov_custom_result_t nov_custom_entry(void *raw_ctx, uint32_t command) {
    nov_custom_result_t res = {
        .status = NOV_OK,
        ._pad   = 0,
        .data   = 0
    };

    if (!raw_ctx) {
        res.status = NOV_ERR_INVALID_ARG;
        return res;
    }

    custom_ctx_t *ctx = (custom_ctx_t *)raw_ctx;
    uint16_t port = ctx->io_base ? ctx->io_base : DEFAULT_IO_PORT;

    // 初回呼び出し時の遅延初期化
    if (!ctx->initialized) {
        hw_init(port);
        ctx->io_base = port;
        ctx->initialized = 1;
    }

    // ハードウェア操作
    arch_port_out8(port, (uint8_t)(command & 0xFF));
    res.data = arch_port_in8(port + 2);

    return res;
}

__attribute__((section(".nov_header"), used))
const nov_drv_header_t __nov_drv_hdr = {
    .magic       = NOV_DRV_MAGIC,
    .abi_version = NOV_ABI_VERSION,
    .category    = NOV_CAT_USER,
    .tier        = NOV_TIER_NTESTED,
    .code_size   = 0,
    .rx_offset   = 0,
    .ctx_size    = sizeof(custom_ctx_t),
    .device_uid  = 0x0000000000000300ULL,
    .name        = "custom-io-drv"
};
```

> **Note:** `header/nov_drv_define.h` の `NOV_DEFINE_DRIVER(cat_id, dev_uid, drv_name, required_ctx_sz, rx_symbol)` マクロを使用してヘッダ定義を簡略化することも可能です（この場合 `tier` は自動的に `NOV_TIER_NTESTED` に設定されます）。

---

### Step 3: JII バイナリパッチの活用（任意・高度な最適化）

特定の関数だけを CPU 世代（`x86-64-v2` / `v3` / `v4`）に応じて最適化したい場合、`NOV_PATCHABLE` マクロを使用できます（実装例: `driver/irq/timer.c`）。

* `build.sh` は `v2` / `v3` / `v4` ビルド時に `-DNOV_TARGET_V2` を定義してコンパイルします。
* `NOV_PATCHABLE __attribute__((noinline))` を付与した関数は、64バイトアラインされた `.text.nov_patchable` スロット（最大64バイト）に配置され、ロード時に CPU 機能に応じて機械語レベルで差し替えられます。

例: `driver/user/fastdrv.c`
``` c:driver/user/fastdrv.c 
#include "nov_patch.h"

NOV_PATCHABLE __attribute__((noinline))
uint64_t fast_calc_hw(uint64_t val) {
#if defined(NOV_TARGET_V2)
    // x86-64-v2 以上向けの命令を使用した実装 (64バイト以内に収めること)
#else
    // x86-64-v1 向けのフォールバック実装
#endif
}
```

---

## 4. ビルドシステムとブートイメージへの組み込み

ソースファイルを作成しただけではイメージにリンクされません。以下の2ファイルを編集します。

### Step 4: `drvlist` への登録

リポジトリルートの `drvlist` に、コロン（`:`）区切りで1行追加します。

```text
<言語>:<driver/からの相対パス>:<出力ラベル名>:<エントリポイント関数名>
```

例: `drvlist`
```diff text:drvlist
 c:debug/serial_debug.c:serial_debug:nov_serial_write
 c:power/amd64_power.c:power:nov_power_control
 c:display/vga.c:vga:nov_vga_write
 c:irq/timer.c:timer:nov_timer_control
+ c:user/custom_drv.c:custom_drv:nov_custom_entry
```

* **`<言語>`**: 現在は `c` を指定します。
* **`<driver/からの相対パス>`**: `driver/` ディレクトリを起点としたパス。
* **`<出力ラベル名>`**: `build/driver/<出力ラベル名>.nov` のファイル名になります。
* **`<エントリポイント関数名>`**: `.text.rx_entry` に配置したシンボル名。`pack_nov.py` が ELF シンボルテーブルからこの名前を検索し、ヘッダの `rx_offset` を自動設定します。一致しない場合はビルドエラーになります。

### Step 5: カーネルイメージへの埋め込み（`amd64/boot_entry.s`）

`amd64/boot_entry.s` の `embedded_drivers_start:` と `embedded_drivers_end:` の間に、`EMBED_DRIVER` マクロで `<出力ラベル名>` を追加します。

例: `amd64/boot_entry.s`
```diff asm:amd64/boot_entry.s
 embedded_drivers_start:
     EMBED_DRIVER "serial_debug"
     EMBED_DRIVER "power"
     EMBED_DRIVER "vga"
     EMBED_DRIVER "timer"
+    EMBED_DRIVER "custom_drv"
 embedded_drivers_end:
```

これにより、`build/driver/custom_drv.nov` が `.rodata` セクションにバイナリ埋め込みされ、起動時に `amd64_boot_start()` → `nov_boot_and_jump()` によって自動的にロード・検証・テーブル登録されます。

---

## 5. ビルドと動作確認

### 必要なツールチェーン（推奨バージョン）
* `clang` 22
* `ld.lld` 22
* `llvm-objcopy` 22
* `llvm-objdump` 22
* `python3` 3.9 以上
* `qemu-system-x86_64`（テスト実行用）

### ビルドと QEMU 実行コマンド

```bash
# ビルド実行 (build/nov_boot.elf を生成)
./build.sh build

# QEMU 上での起動・動作テスト
./build.sh run

# ビルド成果物の削除
./build.sh clean
```

`./build.sh run` を実行すると、シリアルコンソールにブートローダーの初期化ログが出力されます。ドライバが正常に認識されていれば以下のようなログが表示されます。

```text
Loaded Driver custom-io-drv' [cat=31, tier=3, code=0x101000, mmio=0x0]
```

---

## 6. ペイロード側からのドライバ呼び出し方法

ペイロード（`payload/main.c`）のエントリポイント `kernel_main(uintptr_t nov_mem_end, const nov_table_t *nov)` には、第2引数としてルートポインタテーブル `nov_table_t *nov` が渡されます。

### 呼び出しの基本フロー

1. `nov->magic == NOV_TABLE_MAGIC` を検証する。
2. 対象カテゴリの配列（例: `nov->user`）から `raw` ポインタを取得する（1カテゴリあたり最大15デバイス、末尾番兵は `raw == NULL` または `raw->rx == NULL`）。
3. 必要に応じて `raw->meta.device_uid` や `raw->meta.name` を確認し、目的のデバイスを特定する。
4. `raw->rx` を目的の関数ポインタ型にキャストする。
5. ペイロード側のスタックまたは RW メモリ上にコンテキスト構造体を **ゼロ初期化 (`{0}`)** して確保する（動的サイズで確保する場合は `raw->ctx_size` を参照）。
6. コンテキストのポインタを第1引数に渡して関数を呼び出す。

例: `payload/main.c`
```c:payload/main.c
#include "nov_abi.h"
#include "nov_custom.h"

void call_custom_driver(const nov_table_t *nov) {
    if (!nov || nov->magic != NOV_TABLE_MAGIC || !nov->user) {
        return;
    }

    // カテゴリ配列を走査して目的のドライバを探す
    for (size_t i = 0; nov->user[i].raw != NULL; i++) {
        const nov_raw_dev_t *dev = nov->user[i].raw;
        if (!dev->rx) continue;

        if (dev->meta.device_uid == 0x0000000000000300ULL) {
            nov_custom_fn custom_fn = (nov_custom_fn)dev->rx;

            // RW領域（スタック等）にコンテキストを確保してゼロ初期化
            custom_ctx_t ctx = {0};

            // ドライバ関数を直接呼び出し（初回呼び出し時に内部で初期化される）
            nov_custom_result_t res = custom_fn(&ctx, 0x42);
            if (res.status == NOV_OK) {
                // res.data を利用した処理
            }
            break;
        }
    }
}
```

---

## 7. トラブルシューティング・チェックリスト

ドライバがロードされない、または実行時にクラッシュする場合は以下を確認してください。

* **ロード時に `Invalid magic or ABI version` が出る**
  * `__nov_drv_hdr` に `__attribute__((section(".nov_header"), used))` が付いているか確認してください。`used` がないと LTO 最適化でヘッダが削除されます。
* **ロード時に `Driver name not null-terminated` が出る**
  * `name` フィールドは 24 バイト固定長です。文字列は 23 文字以内に収めてください。
* **`pack_nov.py` で `Entry symbol '...' not found` が出る**
  * `drvlist` の第4フィールドに指定した関数名と、Cソース側の関数名が一致しているか、`static` を付けてシンボルを隠蔽していないか確認してください。
* **実行時にページフォルト（Page Fault）が発生する**
  * ドライバ内にグローバル変数や `static` な書き換え可能変数（例: `static int count = 0;`）が存在しないか確認してください。これらは `R-X` ページに配置されるため書き込み時に即座に例外が発生します。
  * MMIO アドレス（例: `0xB8000` 等）にアクセスする際、該当ページが `amd64/mmu.c` でマッピングされているか確認してください（初期状態では先頭 1GiB が Identity-map されています）。