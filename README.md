# my-library

```text
【基本功能選單】
列出所有書籍:[1], 依類別查詢書籍:[2], 依書號查詢書籍:[3]
【進階功能選單】
新增書籍:[4], 刪除書籍:[5], 修改書籍:[6]
【其它功能選單】
登出:[0]
----------------
請選擇功能? 3
----------------
請輸入想查詢的書號: 40157
----------------
書號為 40157 的館藏書資訊: 
* 書名: 小王子, 書類型: 文學小說, 書語言: zh, 書狀態: 在館藏, 借書日期: , 還書日期: 
```

## I. 專題簡介

使用 Python 實作圖書館管理系統，提供書籍的新增、刪除、修改、查詢以及管理者登入功能，並採用 JSON 檔案來儲存和讀取書籍資料。

## II. 技術與工具

* Python 3：只使用標準函式庫，不需安裝其他套件。
* `json`：讀取與寫入書籍資料。
* `random`：隨機產生書號。
* `datetime`：產生借書日期與還書日期。

## III. 功能說明

### i. 功能總覽

| 功能 | 說明 | 對應方法 |
|---|---|---|
| 登入 | 驗證帳號與密碼，最多可嘗試 3 次 | `Admin.login()` |
| 忘記密碼 | 輸入學號進行身分驗證，通過後顯示密碼 | `Admin.query_pwd()` |
| 列出所有書籍 | 依類別分組列出館藏書籍 | `Books.list_all()` |
| 依類別查詢 | 列出指定類別的書籍 | `Books.query_type()` |
| 依書號查詢 | 顯示指定書號的書籍資訊 | `Books.query_bn()` |
| 新增書籍 | 設定書籍屬性，並自動產生書號 | `Books.add()` |
| 刪除書籍 | 刪除指定書號的書籍 | `Books.delete()` |
| 修改書籍 | 更新書籍狀態（借閱或歸還）及日期 | `Books.revise()` |

### ii. 檔案結構

```text
my-library
├─ portal.py       # 主程式，作為系統入口並具備功能選單
├─ admin.py        # 提供管理者帳號與密碼驗證相關功能
├─ books.py        # 定義書籍物件
├─ funs.py         # 實作書籍管理功能（新增、刪除、修改和查詢等）
└─ library.json    # 儲存圖書館書籍資料
```

### iii. 實作說明

#### 1. 書籍屬性

`books.py` 定義 `Book` 類別，包含以下屬性：

| 屬性 | 說明 | 內容 |
|---|---|---|
| `bn` | 書號 | 由 `random_book_num()` 隨機產生的 5 位數字 |
| `tl` | 書名 | 使用者輸入的文字 |
| `typ` | 書類型 | 文學小說、藝術設計、人文社科、自然科普、電腦資訊 |
| `lang` | 書語言 | `zh`、`en` |
| `stat` | 書狀態 | 在館藏、已外借 |
| `b_date` | 借書日期 | 格式為 `%Y-%m-%d(%a)`，在館藏時為空字串 |
| `r_date` | 還書日期 | 借書日期的 1 週後，格式同上，在館藏時為空字串 |

#### 2. 書籍資料格式

`library.json` 以串列儲存所有書籍，每一本書是一個物件：

```json
[
  {
    "bn": "56026",
    "tl": "Do Androids Dream of Electric Sheep?",
    "typ": "文學小說",
    "lang": "en",
    "stat": "已外借",
    "b_date": "2022-10-12(Wed)",
    "r_date": "2022-10-19(Wed)"
  }
]
```

#### 3. 讀寫 JSON 檔案

建立 `Books` 物件時，會初始化用於儲存書籍資料的字典 `book_list`，並呼叫 `read_json()` 將 JSON 檔案的內容存入串列 `json_list`。`json_list` 中的每一個元素，都是一本以字典型態儲存的書。

```python
def __init__(self):
    self.book_list = {}  # 初始化儲存書籍的字典 book_list
    self.json_list = self.read_json()  # 初始化儲存 json 檔案內容的串列
```

`read_json()` 從 `library.json` 讀取資料並回傳：

```python
def read_json(self):
    with open('library.json', 'r', encoding='utf-8') as f:  # 開啟並讀取 utf-8 編碼檔案
        book_json = json.load(f)  # 將 json 檔案內容載入
    return book_json
```

`write_json()` 使用 UTF-8 編碼寫入 `library.json`：

```python
def write_json(self):
    with open('library.json', 'w', encoding='utf-8') as f:  # 開啟並寫入 utf-8 編碼檔案
        # ensure_ascii = False: 讓 json 檔案中的中文正常顯示, indent = 2: json 檔案內容縮排 2 個字元
        f.write(json.dumps(self.json_list, ensure_ascii = False, indent = 2))
```

## IV. 安裝與使用

### i. 系統需求

* Python 3.6 或以上版本。

### ii. 安裝與執行

1. 下載此專案，並進入專案資料夾。
2. 執行程式：

    ```bash
    python portal.py
    ```

### iii. 操作說明

1. 在首頁輸入 `1` 登入，或輸入 `2` 查詢密碼。輸入其他內容會結束程式。
2. 使用預設的管理員帳號登入：
    * 帳號：`lucas`
    * 密碼：`123456`
3. 依照選單輸入功能編號，輸入 `0` 登出。

若連續三次輸入錯誤的帳號或密碼，系統會結束程式。
