# 自我介紹
- 你的名字:一句話自我介紹

# 12/05進度
更新SD_CARD檔案，自檢，讀取CSV格式
## 說明
- 接上 FatFs（user_diskio.c 呼叫自己寫的 `sd_init` / `sd_read_sector` / `sd_write_sector`），可以用檔案的方式讀寫 SD 卡
  - 建立 TEST.TXT 並讀回，內容正確；用讀卡機在電腦上也看得到
- 記錄器：每秒用 `FA_OPEN_APPEND` 在 LOG.TXT 尾巴加一行 `count,tick`（CSV 格式）
  - 耐久測試：連續記錄約 1 小時 53 分、6345 筆，沒有亂碼、沒有跳號
- SD 卡開機自檢 `sd_selftest()`，回傳 0 = 全過，1~4 = 卡在第幾關：
  1. 掛載：`f_mount`（裡面會呼叫 `sd_init`）
  2. 寫入：建立 SELFTEST.TXT，寫入已知字串 `"SELFTEST123\r\n"`
  3. 讀回：關檔後重新開檔，把內容讀回來（長度必須剛好 13）
  4. 比對：用 `memcmp` 逐字比對寫入和讀回的內容
  - 通過：D2（PA6）亮，開始寫 LOG.TXT；失敗：D3（PA7）亮，不寫檔
- 讀取 CSV：自檢通過後讀 DATA.CSV（電腦上用讀卡機放進去）
  - 用 `strtok` 切行並跳過標題行，再用 `strtol` / `strtof` 把每一欄轉成數字，存進 float 陣列
  - 印 float 需要在 MCU Settings 勾選 `-u _printf_float`
- 開機先等 8 秒，讓電腦重新連上再開始印字

### 預設的DATA.CSV 格式
```
time,alt,temp
0,0.0,25.1
100,1.5,25.0
200,6.2,24.9
300,14.0,24.7
```

### 序列埠輸出格式
- 開機時：
  - `[1] mount: 0`、`[2] write: fr=0 bw=13`、`[3] read: fr=0 br=13`、`[4] compare: OK`：自檢各關結果
  - `SELFTEST PASS` / `SELFTEST FAIL at N`：自檢總結果
  - `CSV fr=0 br=68`：讀 DATA.CSV 的結果（fr = FatFs 錯誤碼，br = 讀到的 byte 數）
  - `rowN: t=... alt=... temp=...`：解析後的每一筆資料
- 之後每秒：`ST=0 mount=0 | fr=0 bw=10 size=89139 | 21,26134`
  - `ST`：自檢結果（0 = 全過）；`mount`：`f_mount` 的錯誤碼
  - `fr`：這一秒寫 LOG.TXT 的結果；`bw`：寫了幾個 byte；`size`：LOG.TXT 目前大小
  - 最後是寫進檔案的那一行 `count,tick`




# 11/23進度
更新SD_CARD檔案
## 說明
- 開啟 USB 虛擬序列埠（CDC），STM32 可以透過 Mini USB 把文字傳到電腦
  （時鐘改用 HSE 8MHz → 168MHz，USB 48MHz）
- 用 VS Code Serial Monitor（COM 埠）查看輸出
- 把 SD 卡程式整理成三個函式：
  - `sd_init()`：初始化 SD 卡（CMD0 → CMD8 → ACMD41 → CMD58）
  - `sd_read_sector(n, buf)`：讀第 n 頁（CMD17）
  - `sd_write_sector(n, buf)`：寫第 n 頁（CMD24）
- 測試：寫入 "Hello SD card from STM32!" 到第 20000 頁，再讀回來，內容正確
- 解讀卡上資料：MBR（第 0 頁）、FAT32 開機磁區（第 8192 頁）、根目錄（第 16384 頁，目前是空的）

### 序列埠輸出格式
- `init=0 write=0 read=0`：全部成功（0 = 成功）
- `init` 不是 0：數字代表卡在第幾步（1=CMD0, 2=CMD8, 3=ACMD41, 4=CMD58）
- 下面接著印出讀到的 512 bytes（hex dump）

## 下一步
- 接上 FatFs（user_diskio.c），用檔案的方式讀寫 test.txt


# 11/16進度
上傳SD_CARD檔案
## 說明
透過SPI跟MicroSD卡溝通，完成初始化，讀出卡上第 0 頁的資料
並且透過LED閃爍呈現結果
### LED 燈號
- D2 + D3 都亮：成功
- 只有 D2：CMD8 或 ACMD41 失敗
- 只有 D3：CMD0 失敗或讀取失敗
---
陳依彤:中央資工大二

張庭瑜:化學系大二
