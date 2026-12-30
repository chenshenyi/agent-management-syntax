# agent-management-syntax

Agent Management 的語法上色：一種程式語言一個資料型 extension，不含程式。

- `plugins/lang-*/language.toml`：副檔名、關鍵字、註解與字串的規則（格式見 Agent Management 的 `docs/extensions.md`）。
  規則寫成 `[[rules]]` 的，`plugin.json` 要寫 `"protocol": 4`。
- `plugins/lang-*/plugin.json`：名稱、說明、版本。改了內容就升版本，已安裝的才會提示更新。
- `.agent-management/marketplace.json`：市集清單，新的語言要加在這裡；副檔名不能跟別的語言重疊。

加入 `agent-management-plugins` 市集時，App 會一起加入旁邊的這個 repo。

多數語言的規則匯出自 [synoptic](https://github.com/curlpipe/synoptic) 3.0.2 的內建定義（MIT，授權全文在 `LICENSE-synoptic` 與各定義檔開頭），之後在這裡維護。
