ペイロード側からのドライバ呼び出し方法を解説します。

---

ペイロードのエントリポイント `kernel_main(uintptr_t nov_mem_end, const nov_table_t *nov)` には、第2引数としてルートポインタテーブル `nov_table_t *nov` が渡されます。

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