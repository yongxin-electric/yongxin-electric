# v7.21.42
Correct TECO JNA510-2010-SE3 cover and gallery labels.

# v7.21.40
Homepage SEO and brand metadata; added verified E510-202-SH3 product with six watermarked photos; synchronized TECO category, search, sitemap and footer.

# v7.21.39 — LC1D12M7 photo gallery update (2026-12-01)

Baseline: v7.21.38 Full ZIP.

- The existing Schneider LC1D12M7 AC220V product page is retained (no duplicate product).
- Retained the existing main/front-oblique cover image as image-01.jpg.
- Added two differentiated gallery views: image-02.jpg (rear structure) and image-03.jpg (front-right oblique).
- Excluded LC1D12M7_Image_1500x1500.JPG as a near-duplicate of the existing main image.
- Excluded three LC1D09-named photos due to ambiguous / inconsistent model identity.
- Updated thumbnail labels, gallery navigation, and photo-count displays from 1 to 3.
- Synchronized shared footer version to v7.21.39, with cache-busting JS references.
- No changes to product specifications, search index, product count, sitemap, inquiry links, or Google verification file.

Photo review: supplied screenshot images may be reference renderings; attribution/watermark must not be interpreted as photo ownership.

## v7.21.36 (2026-12-01)
- Repair shared CSS and responsive metadata across all product pages; fix NHD wordmark contrast.
- Full all-product template and search metadata audit.

## v7.21.35 — 2026-11-30
- Trace 11 existing Schneider contactor model pages to TeSys Catalog 2026 (manufacturer model index, no inferred ratings).
- Add ten RIKO photographed product records and linked brand/category pages.
- Add NHD Taiwan brand logo; add unobtrusive site-wide footer version marker.
- Synchronize static discoverability, sitemap, product search and product count.
- Reject cross-model reference photos; preserve SEO, inquiry flow and Search Console verification.

## v7.21.34 (2026-11-26)
- 新增三菱電機 Mitsubishi Electric SD-Q11 DC24V 電磁接觸器商品頁，實物正面標示 Aux. 1a（1NO），不得誤寫成 1A 額定電流。
- 使用本次上傳的五張商品照片，依實際角度排序並加入低干擾「永信電料行」識別，提供可點選相簿。
- 新增 `category-mitsubishi-contactors.html`，同步更新三菱品牌頁、常見品牌計數、自動控制分類、商品搜尋索引（280→281）。
- Sitemap 網址（363→365）加入新商品與分類頁；保留前一版 `sitemap-test.txt`，不修改 Google 所有權驗證檔。
- 商品額定電流、相容替代、價格及庫存沒有照片可驗證，均不自行宣稱。

## v7.21.31 — Schneider cover angles, photo labels and repeated watermark
- Set front-oblique photos as the main covers of LC1D18M7, LC1D32M7, LC1D38M7 and LC1D50AM7 (all AC220V) based on inspection of supplied original images.
- Added actual directional labels under each gallery thumbnail and updated descriptive alt text for all 23 gallery images.
- Regenerated all 23 photographs from the original upload and placed subtle repeated diagonal Yongxin identification throughout the image; unconfirmed-origin references explicitly retain 商品參考圖 labeling.
- Maintained white backgrounds on transparent product images and left all other products unchanged.

## v7.21.30 — Schneider white-background image correction
- Reprocessed all 57 Schneider catalogue images from the original uploaded ZIP, preserving model details and blending alpha transparency onto white, instead of the former black matte.
- Added low-interference 永信電料行 identification to all selected images; uncertain-provenance reference photos are explicitly labeled 商品參考圖 and are not presented as original store photographs.
- Kept all 11 existing products, original image filenames, gallery navigation, brand/category/search associations.

## v7.21.29 — Schneider Electric TeSys contactors
- 新增 11 個 LC1D／LC1K 接觸器頁面與商品圖片；新增施耐德品牌／分類頁，更新搜尋、品牌牆、分類、相關技術文章、Sitemap。
- 對來源不明參考圖不施加實拍浮水印；排除跨型號 LC1D09 共用角度圖片與非商品截圖。
- 特別提醒 LC1K0910M7 20A 不能當作 AC-3 額定；官方 AC-3 規格為 9A。

# v7.21.27 (2026-11-09)

## v7.21.29 — Photoelectric Sensor Technical Article

- 新增技術專欄 #012 `article-photoelectric-sensor-sensing-methods.html`，主題為光電開關對照型、回歸反射型、漫反射型差異與誤動作排查。
- 新增文章主圖 `assets/articles/photoelectric-sensor-sensing-methods/photoelectric-sensor-sensing-methods.png`。
- `technical.html` 新增「感測檢出」分類並將 #012 置頂；首頁最新技術文章同步更新為 #012。
- `category-sensors-detection.html` 新增本篇技術文章入口，建立分類 → 文章內鏈。
- 現有 269 個商品頁未找到光電開關商品，因此不將浮球、溫度感測器等不相干商品強行列為相關商品；文章改連「感測與檢出元件」分類。
- 技術敘述以使用者提供文章為主，並加入 OMRON 官方 Photoelectric Sensors 與 E3FA/E3RA 系列規格頁作參考來源。


- 新增 Google Search Console HTML 驗證檔 `googleeb05c292964b212c.html` 至網站根目錄，檔案內容保持 Google 原始驗證字串不變。
- `tools/apply_canonical.py`、`tools/build_sitemap.py`、`tools/seo_audit.py` 加入 Google 驗證 HTML 排除規則，避免驗證檔被視為一般內容頁。
- 驗證檔不加入 canonical、不納入 Sitemap、不列入一般 SEO_AUDIT；原 349 個公開內容頁 SEO 範圍維持不變。
- 發布前持續要求 SITE_SYNC_AUDIT + SEO_AUDIT 雙重 PASS。

# v7.21.26

- SEO Content Optimization Phase 2：補強 127 個商品頁 meta description。
- 保留既有商品名稱、型號、電壓、容量與頁面原有描述，不新增未驗證規格。
- 統一補入「永信電料行提供型號與規格核對，選用前請確認設備需求與完整型號」的安全 SEO 說明。
- SEO_AUDIT 的 meta description 少於 50 字元 warning 由 127 降為 0。
- 發布前持續要求 SITE_SYNC_AUDIT + SEO_AUDIT 雙重 PASS。

## v7.21.25 (2026-11-09)

- SEO 內容優化第一階段：針對 54 個非商品頁補強 meta description，涵蓋首頁、關於我們、聯絡我們、服務項目、技術專欄、常見品牌、品牌頁、分類頁、技術文章與服務實績。
- 不改寫商品規格、庫存、價格或品牌授權資訊；商品頁留待下一階段逐批處理。
- SEO_AUDIT 偏短 meta description warning：181 → 127；剩餘 127 項均為商品頁。
- `tools/seo_audit.py` 與 `tools/site_sync_audit.py` 的報告檔名改為依 `site-config.json` 版本自動產生，避免每版手動改檔名。
- `SITE_SYNC_AUDIT_v7_21_25.md`：PASS；商品頁 269、搜尋索引 269、products.html 顯示 269。
- `SEO_AUDIT_v7_21_25.md`：PASS；349/349 HTML 具有 title、description、單一 H1、圖片 alt、canonical 且全部納入 Sitemap；0 critical issues。

## v7.21.24 (2026-11-09)
- 建立 SEO Infrastructure，新增 `site-config.json` 作為正式網址與版本的集中設定。
- 全站 349 個公開 HTML 加入唯一 canonical；首頁 canonical 指向 GitHub Pages 根網址，其餘頁面指向各自正式 URL。
- 新增 `tools/apply_canonical.py`、`tools/build_sitemap.py`、`tools/seo_audit.py`、`tools/run_release_audits.py`。
- 自動產生 `sitemap.xml`（349 URLs）與 `robots.txt`，供 Google 等搜尋引擎發現站內頁面。
- 修正 Fuji SC-N2、SC-N5A、SC-N7 不同線圈電壓版本的 3 組重複 title／meta description。
- `SITE_SYNC_AUDIT_v7_21_24.md`：PASS；商品頁 269、搜尋索引 269、products.html 顯示 269。
- `SEO_AUDIT_v7_21_24.md`：PASS；349/349 HTML 具有 title、description、單一 H1、圖片 alt、canonical 且全部納入 Sitemap；0 critical issues。另保留 181 項 meta description 偏短之非阻擋式警告，供後續內容優化，不在本版批次改寫。

## v7.21.23 (2026-09-15)
- 新增 `product-panasonic-wk3001-grounded-h-surface-receptacle.html`：Panasonic／National WK3001 接地 H 型明插座商品頁。
- 新增 `category-panasonic-wiring-devices.html`：Panasonic 配線器具／明插座分類頁。
- 新增商品圖資 `assets/products/panasonic-wiring-devices/wk3001/image-01.jpg`～`image-05.jpg`，主圖採正面照並全數加上永信電料行浮水印。
- 更新 `brand-panasonic.html`、`brands.html`、`category-switches-operation.html`、`products.html`、`assets/product-search-index.js`。
- 執行 `tools/site_sync_audit.py` 並產出 `SITE_SYNC_AUDIT_v7_21_23.md`。

## v7.21.22 (2026-09-15)
- 修正 `product-siemens-3rt2018-1bb41-dc24v.html`：刪除第 9 張非商品照片，商品相簿由 9 張改為 8 張。
- 同步更新 `assets/product-search-index.js` 內 3RT2018-1BB41 的商品照片數量。
- 強化 `tools/site_sync_audit.py`：新增商品圖疑似非商品文件的關鍵字檢查輔助機制，並重新產生 `SITE_SYNC_AUDIT_v7_21_22.md`。
- 產出 `UPDATE_DELETE_LIST_v7_21_22.txt`，提醒使用 Update ZIP 時可刪除舊檔 `image-09.jpg`。

## v7.21.20 (2026-09-15)
- 新增 TOCOS `RV24YN 20S` 可變電阻 10 個商品頁：B102 1KΩ、B202 2KΩ、B302 3KΩ、B502 5KΩ、B103 10KΩ、B203 20KΩ、B503 50KΩ、B104 100KΩ、B254 250KΩ、B504 500KΩ。
- 使用者提供的每個阻值版本皆加入 2 張實物照，並共用 RV24YN 20S 尺寸圖；網站版圖片已套用永信電料行低干擾浮水印，阻值面照片固定作為封面主圖。
- 新增 `category-tocos-variable-resistors.html`，並同步更新 `category-switches-operation.html`、`products.html` 的開關與操作元件卡片與數量。
- `assets/product-search-index.js` 已同步收錄 10 個 TOCOS 可變電阻商品；商品搜尋總數更新為 257。
- 新增 `tools/site_sync_audit.py` 同步檢查機制，可檢查商品頁、搜尋索引、分類／入口頁連結與圖片檔是否同步；本版已產出 `SITE_SYNC_AUDIT_v7_21_20.md` 檢查報告。

## v7.21.19 (2026-09-14)
- 補完 `product-fuji-src50-2f-ac220v.html`，加入使用者提供的 3 張 SRC50-2F 3A3B AC220V 黃標實物照片，並套用永信電料行低干擾浮水印。
- 經逐張檢視照片內容後，以正面端子／接點照片作為主圖；其餘保留側面型號與黃標線圈辨識角度。
- 商品頁更新實物照片狀態、3a3b 接點、黃標 AC220V 線圈辨識與照片數量；未直接標示的容量、功耗與動作資料維持不補猜。
- 同步更新 `category-fuji-industrial-relays.html` 商品卡與 `assets/product-search-index.js` 搜尋資料。

## v7.21.18 (2026-09-14)
- 修正 `brands.html` 富士電機品牌卡的舊數量：由「查看 3 個商品」改為實際「查看 24 個商品」。
- 富士品牌頁目前為 24 個商品頁、4 個系列分類；4 代表系列分類數，不是商品頁數。
- 逐一核對常見品牌頁中 16 個已有商品品牌卡與其品牌／分類頁的實際商品頁數；除富士電機外，其餘 15 個品牌數量皆一致，無需修改。

## v7.21.17 (2026-09-14)
- 修正 `product-fuji-sw-1n-sc-1n-ac220v-tr-n2-24-30a.html`：逐張檢視照片內容後，確認 `image-04.jpg` 為完整正面照，改為商品頁封面主圖。
- 補回 5 張商品縮圖文字並依內容重新排序：正面主圖、前斜角、側面銘牌、背面端子、背面結構。
- 同步 `category-fuji-magnetic-starters.html` 與 `assets/product-search-index.js` 的 SW-1N + TR-N2 封面圖。
- 修正商品資料摘要側欄的共用 CSS：原 300px 側欄沿用 190px 標籤欄造成值欄過窄；改為適合側欄的欄寬與換行規則，手機 480px 以下改為單欄排列。

## v7.21.16 (2026-09-13)
- 新增技術專欄 #011 `article-contactor-ac1-ac3-utilization-category.html`，說明電磁接觸器 AC-1、AC-3、AC-4、AC-6a、AC-6b 使用類別與負載差異。
- Schneider LC1D18 範例依官方資料列示 AC-3 18A、AC-1 32A，並說明不同工作電壓下的馬達 kW 額定不可直接混用。
- 加入 ABB IEC 使用類別、Schneider LC1D18 與 Siemens SIRIUS／3RT26 官方參考連結。
- `technical.html` 新文章置頂，首頁最新技術文章同步更新為 #011。
- 文章加入 Fuji SC-N4、士林 S-P21、TECO CN-100 商品連結；三個代表商品頁同步加入本篇技術文章，完成雙向關聯。
- 技術專欄總數 10 → 11；商品頁總數維持 247。

## v7.21.15 (2026-09-13)
- 修正 `product-fuji-sc-1n-ac220v.html`：重新檢視照片內容後，確認真正正面照為 `image-01.jpg`，因此將商品頁封面主圖改回正面照。
- 重排 `SC-1N AC220V｜舊版` 的縮圖順序與標示，移除重複的「正面主圖」標語，只保留第一張為正面主圖，其餘恢復為照片 2～5。
- 同步更新 `category-fuji-contactors.html` 與 `assets/product-search-index.js` 的 SC-1N 封面圖，避免分類卡與商品頁再次不一致。

## v7.21.14 (2026-09-13)
- 依使用者指示修正 `SC-1N AC220V` 商品頁封面圖，改用目前頁面中的「照片 3」作為主圖，並同步 `category-fuji-contactors.html` 與 `assets/product-search-index.js`。
- 再次確認並重寫 `SC-N2S AC220V`、`SC-N4 AC220V`、`SC-N5A AC110V`、`SC-N7｜DC100–120V / AC100–127V` 商品頁主圖與縮圖順序，固定以正面照為封面。
- 再次同步 `FMC-0 AC220V` 商品頁主圖、分類卡封面與搜尋索引封面，避免分類頁與商品頁顯示不同照片。
- 強化 `assets/script.js` 的商品相簿切換邏輯，加入 `preventDefault()`、`touchend` 支援與更穩定的主圖切換函式；所有 HTML 之 script 連結統一改為 `assets/script.js?v=7.21.14`，降低瀏覽器快取導致照片無法切換的情況。

## v7.21.13 (2026-09-13)
- 重新固定 7 個 Fuji Electric 接觸器商品頁的正面主圖：SC-1N、SC-N2S、SC-N4、SC-N5A AC110V、SC-N5A AC220V、SC-N7 DC100–120V / AC100–127V、SC-N7 DC200–240V / AC200–250V。
- `SC-N5A AC220V` 與 `SC-N7 DC200–240V / AC200–250V` 各新增 1 張使用者提供的正面照，保留原 5 張照片，因此兩頁各為 6 張相簿；新正面照套用既定永信低干擾浮水印。
- `category-fuji-contactors.html` 與 `assets/product-search-index.js` 同步更新上述商品的正面封面圖。
- `PROJECT_RULES.md` 新增商品照片數量規則：商品相簿無 5 張上限；使用者提供且確認可上站的照片原則上全部納入，只排除重複、失焦、供應鏈／隱私風險或使用權不明照片。
- `README.md` 版本號同步更新為 v7.21.13。

## v7.21.12 (2026-09-13)
- 全站巡檢 36 個分類頁；其中 26 個分類頁含商品卡，共檢查 249 個商品卡圖片實例（248 個獨立圖片來源），所有商品卡圖片檔案均可正常讀取。
- 分類卡圖片 CSS 維持 `object-fit: contain`，未發現因 `cover` 造成的截圖；針對 SC-0、SC-N1、SC-N2 AC110V、SC-N2 AC220V 參考圖內部留白過大問題，重新裁除空白並放大商品主體，分類卡與商品頁主圖同步改善。
- `SC-N5A AC220V` 恢復 v7.21.9 使用者原始實拍主圖，避免使用該商品未明確授權採用的外部參考圖。
- 巡檢 247 個商品頁：同頁「完整型號／產品型號／型號」未發現互相衝突；SEO `<title>` 均可對應產品識別；商品搜尋索引 247 筆標題與商品頁 H1 全數一致。
- 修正 24 個商品頁 Breadcrumb 最後一段未含商品型號的問題：2 頁 Mitsubishi NV100-KC、6 頁 Panasonic TB、15 頁 Shihlin BH、1 頁 Shihlin BLU。
- 新增 `SITE_AUDIT_v7_21_12.md`，記錄本次分類卡圖片與商品頁一致性稽核結果。

## v7.21.11 (2026-09-13)
- 檢查 Fuji 13 個接觸器商品頁的分類卡封面，並將 `category-fuji-contactors.html` 與 `assets/product-search-index.js` 同步為各商品頁目前實際主圖；其中 FMC-0 分類卡改為正面優先，`SRCa3631-2` 的分類卡與搜尋標題同步更新為「白頭 舊型」。
- 批次檢查多張商品照片頁面後，額外修正 7 個士林電機接觸器商品頁主圖角度：`S-P30T`、`S-P40T`、`S-P50T`、`S-P60T`、`S-P80T`、`S-P100T`、`S-P150T`，將商品詳情頁主圖與縮圖順序改為正面照優先。
- `assets/product-search-index.js` 的對應搜尋卡封面一併同步，避免站內搜尋結果仍顯示舊角度照片。
- `README.md` 版本號同步更新為 v7.21.11。

## v7.21.10 (2026-09-13)
- 修正 `assets/script.js` 商品相簿切換邏輯，兼容 `productMainImage` 與 `mainProductImage`，恢復全站商品頁第二張、第三張與其餘縮圖的點擊切換功能。
- 依使用者指定調整 13 個 Fuji Electric 接觸器商品頁封面：FMC-0、SC-0、SC-1N、SC-N1、SC-N2（AC110V／AC220V）、SC-N2S、SC-N4、SC-N5A（AC110V／AC220V）、SC-N7（兩頁）、SRCa3631-2。
- 補齊 `SC-0 AC220V`、`SC-N1 AC220V｜NEO SC`、`SC-N2 AC110V`、`SC-N2 AC220V` 的商品圖庫，各頁現可切換 3 張商品圖。
- 既有多張實拍頁面的封面照片改為正面優先；`SRCa3631-2 AC220V` 頁面標題更新為「SRCa3631-2 AC220V｜白頭 舊型」。
- `README.md` 版本號同步更新為 v7.21.10。

## v7.21.8 (2026-09-12)

## v7.21.9 - 2026-09-12
- Unified Fuji Electric contactor, magnetic starter, and industrial relay catalog card layouts with the Shihlin contactor catalog style.
- Limited catalog product image areas to the existing fixed-height card layout so tall contactor, starter, and relay photos no longer dominate the page.
- Kept Fuji model-order and coil-architecture warnings unchanged.
- 新增富士電機 FUJI ELECTRIC 接觸器、磁力起動器與工業繼電器共 21 個商品頁；商品總數 226 → 247。
- 新增 `category-fuji-contactors.html`（13 頁）、`category-fuji-magnetic-starters.html`（5 頁）、`category-fuji-industrial-relays.html`（3 頁），並更新富士品牌頁、自動控制元件與繼電器分類入口。
- 依 Fuji Electric 官方世代資料明確區分 `SC-1N ≠ SC-N1`、`SW-1N ≠ SW-N1`；完整型號字母／數字／連字號與排列順序不得重排或正規化。
- 線圈架構依原廠資料補強：標準 SC-N1～SC-N5A 不採 SUPER MAGNET；SC-N6 以上採 IC-controlled SUPER MAGNET、AC input / DC operated 概念，可接受 AC 或 DC 輸入；本批 SC-N7 另以實物銘牌記錄實際控制電壓範圍。
- 新增技術文章 `article-contactor-coil-architecture-abb-siemens-fuji.html`，比較 ABB AF 電子線圈介面、Siemens SIRIUS 完整尾碼 AC/DC 差異與 Fuji SC／SUPER MAGNET，強調線圈電壓只是替代判斷的一部分。
- 對疑似來自網路／外部網站的 SC-0、SC-N1、單獨 SC-N2 AC110V／AC220V、SRC50-2F 圖片不加永信浮水印、不作為網站實拍；商品頁先使用自製占位圖，待有權利明確的實拍照再補。
- 其餘使用者提供的實拍照片完成供應鏈／隱私檢查並套用永信低干擾浮水印。
- `PROJECT_RULES.md` 新增富士舊新型號與線圈辨識 SOP；商品搜尋索引更新至 247 個商品頁；技術專欄更新至 10 篇。

## v7.21.7 (2026-09-10)
- 啟用 `products.html` 的「感測與檢出元件」分類，新增 `category-sensors-detection.html`。
- 新增陽明電機 FOTEK 不鏽鋼浮球開關分類與 2 個商品頁：TRFS-4-2 L 型側裝式、MR1075-S 直立式；商品總數 224 → 226。
- 本批 4 張使用者提供照片完成供應鏈／隱私檢查並套用永信低干擾浮水印；未使用外部商品圖片。
- FOTEK 現行官方網站可確認液位感測器產品類別，但未查得可直接對應本批完整型號的現行規格頁；因此未自行套用其他廠牌／相近外型的接點容量、SUS 等級、耐溫、牙規等數值。
- `brand-fotek.html` 與 `brands.html` 更新為 27 個 FOTEK 商品頁、2 個系列分類。
- 新增技術文章 `article-kone-siemens-abb-contactor-cross-brand.html`：以 KONE 通力電梯 Siemens → ABB 接觸器替換經驗，說明 OEM 設備替代需核對線圈架構、NO／NC、回授／互鎖與原廠料號。
- 文章採中性描述：保留第一次 NO／NC 對應差異、後續工程人員重新查線仍未恢復等已知經過；不把問題單一歸因於接線、不判定 ABB 故障、不宣稱所有 KONE 都只能使用 Siemens，也不推定最終維修型號。
- `PROJECT_RULES.md` 新增「OEM／安全關聯設備替代料 SOP」與「液位感測器／不鏽鋼浮球開關 SOP」。
- 商品搜尋索引更新至 226 個商品頁；技術專欄更新至 9 篇。

## v7.21.6 (2026-09-09)
- Removed the duplicate relay brand quick-entry panel from `category-automation.html`.
- Moved Panasonic TB time switches into the normal timer category card and linked the sidebar timer entry to the Panasonic timer category.
- Kept IDEC and OMRON access under the existing relay category to avoid duplicate navigation on the same page.

# CHANGELOG

## v7.21.5 (2026-09-09)
- 新增世僖科技 SHIH SHIN SH-AS 系列 AC 疊片型電磁鐵／電吸鐵 15 個實拍規格頁，商品總數由 209 增加至 224。
- 新增 `category-shih-shin-solenoids.html` 與 `brand-shih-shin.html`，同步更新自動控制元件、常見品牌、首頁品牌入口與商品搜尋。
- 本批電吸鐵規格依實物銘牌與世僖科技原廠 AC Laminated Solenoid 規格表交叉核對，包含 AC110／220V、50／60Hz、行程、出力、尺寸與重量。
- 新增「電磁元件線圈／驅動架構查證 SOP」與「電吸鐵／Solenoid 規格查證 SOP」。
- 既有士林 S-P／MSO-P、TECO 接觸器、IDEC RR／RU、OMRON MY／LY／MK 等具線圈商品頁完成線圈／驅動架構欄位回補，共 61 頁。
- 商品圖片均使用實物照片與既定永信低干擾浮水印；未使用外部商品圖片。


## v7.21.4 (2026-09-04)
- 新增服務實績：特殊軍規型接頭客製連接線重製。
- 客戶原線因外力受壓損壞，依原件重新製作；未確認的軍規系列、MIL 規範、針數與腳位不自行推定。
- 新增 6 張實際製作照片並套用既定永信浮水印。
- `case-studies.html`、`category-custom-special.html`、`services.html` 新增案例入口。
- 預留未來軍規接頭商品頁與服務案例雙向連結。

## v7.21.3
- 新增 Panasonic 國際牌 TB 系列 6 個定時開關商品頁與品牌／分類頁。
- 依完整型號區分電源、AC／Quartz 驅動、停電補償與 1a／1c 接點；TB39909NT7S3 保持獨立型號。
- 商品搜尋由 203 增加至 209 個商品頁。

## v7.21.2
- 新增士林電機 BLU 2P 50A 無熔絲斷路器商品頁與 BLU 系列分類。

## v7.21.1
- 實品商品照片禁止標示「商品示意／示意照」。

## v7.21.0
- 新增三菱電機 NV100-KC 3P 75A／100A 漏電斷路器商品頁、分類與品牌頁。
- 建立商品頁與技術專欄的雙向關聯規則。

## v7.20.9
- 新增三菱 NV100 漏電斷路器送電冒火花跳脫技術文章。

## v7.20.8
- 新增 DC 24V 控制電源不穩技術文章；前台取消「每日一則」名稱，統一使用「技術專欄」。

## v7.20.7
- KSS CV-200M 彩色總覽補入黃色 CV-200MYW。

## v7.20.5
- 新增 KSS CV-200M 彩色特殊訂製系列，整理 9 個彩色完整型號。

## v7.20.1
- 強化 `category-automation.html` 的繼電器入口可見度。
- 在主內容新增「繼電器品牌快速入口」，直接顯示 IDEC 和泉電氣與 OMRON 歐姆龍兩張品牌卡。
- IDEC 卡直接連至 `category-idec-relays.html`，使用 RU4S-C-A220 實拍商品主圖與 IDEC Logo；OMRON 卡直接連至 `category-omron-relays.html`。
- 左側自動控制元件側欄在「繼電器與控制繼電器」下新增 IDEC／OMRON 品牌直達連結。
- 保留原「繼電器與控制繼電器」總分類卡，維持品牌分層與後續新增其他繼電器品牌的架構。

## v7.20.0
- 新增 IDEC 和泉電氣商品分類與品牌索引。
- 新增 RR3P-UL AC220V、RR3P-UL DC24V、RU2S-C-A220、RU4S-C-A220、RU4S-C-D24 共 5 個繼電器商品頁。
- 新增 SJ1S-05B 繼電器插座商品頁；依 IDEC 官方資料標示 1 極、標準螺絲端子、2024/06/28 停產，實物額定 12A 250V。
- 本批 30 張實拍照片轉為網站版並加入永信電料行淡綠灰斜向浮水印；外部規格截圖未納入商品照片。
- `category-relays-control-relays.html`、`category-automation.html`、`brands.html`、首頁品牌區同步加入 IDEC 商品入口。
- 商品搜尋索引由 193 增加至 199 個商品頁，並補入 RR／RU 的 3PDT、2PDT、4PDT、8-pin、11-pin、14-pin、AC220-240V、DC24V 等可確認關鍵規格。


## v7.14.1
- 商品搜尋查無結果區改為正式詢價導流：說明網站僅列出部分已整理商品。
- 引導客戶提供品牌、完整型號或產品照片，協助核對規格並確認實際供應狀況、價格與交期。
- 新增聯絡頁與電話 04-2211-3705 按鈕。


## v7.14.0
- `case-studies.html` 新增第一筆正式現場服務實績：2026/08/05 控制箱溫控器更換作業。
- 新增 `case-temperature-controller-replacement-2026-08-05.html`，以獨立案例頁整理雙區電熱控制面板、溫控器背面端子、控制箱內部配線與通電顯示照片。
- 依使用者提供的 `115年/8月5日` 照片資料夾整理 14 張現場照片，全部轉為網站版並套用永信電料行淡綠灰斜向浮水印。
- 案例內容僅記錄使用者確認的「溫控器更換」及照片可辨識資訊；不公開客戶名稱、廠區位置，也不自行推測故障原因或未確認規格。
- `assets/style.css` 新增服務案例卡、案例詳細頁與手機版照片藝廊排版。

## v7.13.1
- 首頁 Hero 區新增明顯的商品型號搜尋欄位。
- 搜尋表單直接導向 products.html?q=關鍵字，沿用 v7.13.0 的全站商品搜尋索引。
- 支援桌面與手機版排版。

## v7.13.0
- `products.html` 新增商品關鍵字搜尋介面，可依品牌、完整型號、系列、商品類型與已確認規格即時搜尋。
- 新增 `assets/product-search-index.js`，由目前 172 個 `product-*.html` 商品頁建立靜態搜尋索引；新增 `assets/product-search.js` 負責比對、排序與結果顯示。
- 搜尋正規化支援大小寫、空格、連字號與常見分隔符差異，方便以 `BH3P32A`、`OMRON DC24V`、`SSR 40A` 等方式查找。
- 搜尋結果顯示商品實拍主圖、品牌、完整型號、產品類型與主要規格，並直接連結商品詳細頁。
- 支援 `products.html?q=關鍵字` 查詢網址，可直接開啟指定搜尋結果。
- `products.html` 的自動控制元件已建立數量由 58 修正為 85 個型號／規格。

## v7.12.0
- 新增「自動控制元件 → 繼電器與控制繼電器」正式分類頁，架構可持續加入其他品牌。
- 新增 OMRON 歐姆龍繼電器分類與品牌商品索引，共 27 個型號／線圈規格。
- 新增 LY、MY、MK／MKS 三組系列列表與 27 個商品詳細頁。
- 共整理 128 張使用者提供的繼電器照片，全部套用永信電料行淡綠灰斜向浮水印；分類封面優先使用商品本體正面或前斜角照片。
- 商品頁依資料夾、完整型號與實拍銘牌整理線圈電壓、AC／DC、接點組數及可確認的接點額定；未確認數值不自行推定。
- 常見品牌與首頁 OMRON Logo 改為可點擊進入 OMRON 商品索引。
- 自動控制元件已建立商品由 58 增加為 85 個型號／規格。

## v7.11.3
- 重整 25 個 FOTEK SSR／HPR 商品詳細頁，將原本偏泛用的「核對重點」改為依實拍銘牌整理的具體規格表。
- 商品頁新增或明確呈現控制輸入、負載輸出、負載電流、控制端子、負載端子，以及散熱／保險絲等銘牌可確認資訊。
- `SSR-F25DA` 依銘牌補入 Rated Load Current 16A、內建 25A 半導體保險絲與 φ10×38 資訊；`SSR-K40DA-H` 補入 90～550VAC、40A max.、Ta<50°C 與散熱器結構。
- 依實拍銘牌更正顯示名稱：`SSR-40LA` 改為 `SCR-40LA`；`SSR-F-25DA` 改為 `SSR-F25DA`。頁面檔名維持既有相對路徑，避免破壞既有連結。
- `SSR-P03DA`、`SSR-P03DD` 現有照片僅能確認型號與端子配置，因此未自行補寫未確認的電壓／電流規格。
- `category-fotek-ssr.html` 商品卡同步顯示可確認的輸入、輸出與電流資料。

## v7.11.2
- 修正 `category-automation.html`：FOTEK 固態繼電器／SCR 功率控制原先只有左側分類入口與數量說明，主內容的 `subcategory-grid` 漏掉正式卡片。
- 新增 FOTEK 主分類卡，使用 `SSR-40DA-H` 實拍商品照片與 FOTEK Logo，連結至 `category-fotek-ssr.html`。
- 自動控制元件頁的描述同步補入固態繼電器 SSR 與 SCR 功率控制，既有 25 個 FOTEK 商品頁未更動。

## v7.11.1
- 新增技術文章 `article-ssr-rated-current-heat-dissipation.html`，作為每日一則 #005。
- 文章以 FOTEK SSR-40DA-H 為例，說明 40A 額定值不能脫離散熱條件理解，並整理輸入／輸出、負載特性、OFF 漏電流及故障排查。
- 文章使用網站既有 `SSR-40DA-H` 實拍商品照片，技術專欄卡片同步附圖。
- `technical.html` 新增「固態控制」分類與搜尋關鍵字，`index.html` 最新技術文章入口更新為 #005。
- SSR-40DA-H 的 4～32VDC、90～480VAC、40A max. 與 DC to AC 型式依 FOTEK 官方資料核對；文章另加入斷電、驗電與散熱高溫安全提醒。

## v7.11.0
- 新增陽明電機 FOTEK 固態繼電器／SCR 功率控制分類，共 25 個型號商品頁。
- 新增 FOTEK 品牌商品索引，常見品牌與首頁 FOTEK Logo 改為可進入商品索引。
- 自動控制元件新增 FOTEK 固態繼電器入口，商品總覽已建立數量更新為 58 個型號／規格。
- 本批商品照片全部加入永信電料行淡綠灰斜向重複浮水印。
- 商品規格僅依資料夾名稱與照片可確認資訊整理；其餘均保留規格核對提醒。

## v7.10.1
- `brands.html` 的台式品牌區新增進聯工業 DECA 品牌卡。
- 新增品牌 Logo 檔案 `assets/brand-logos/deca.png`，使用使用者提供的透明 PNG。
- DECA 依英文品牌名稱 A–Z 排列於 CHAO TAI 與 DELTA 之間。
- 目前未建立 DECA 商品頁，品牌卡僅用於品牌辨識，不表示代理或授權關係。

## v7.10.0
- 新增技術文章 `article-start-button-immediate-trip-control-circuit.html`，作為每日一則 #004。
- 文章說明機台按下啟動後立即跳脫時，如何區分控制迴路與主迴路，並檢查按鈕接點、接觸器線圈、自保持配線、控制變壓器與負載側。
- `technical.html` 新增馬達控制文章卡與搜尋關鍵字，`index.html` 最新技術文章入口更新為 #004。
- 保留規格核對與聯絡資訊，並加入斷電、驗電、防止誤送電及不得任意加大保護元件的安全提醒。

## v7.9.9
- 依使用者確認資料，補正士林 BH 3P 32A 的 Icu 為 5 kA（AC 220V）。
- 同步更新 BH 3P 32A 商品頁的摘要規格、銘牌資料表、側欄與核對提醒。
- `category-shihlin-bh-breakers.html` 的 BH 3P 32A 商品卡與系列說明同步更新。
- BH 系列目前 15 個型號均已標示 Icu 5 kA（AC 220V）。

## v7.9.8
- 士林 BH 系列 15 個商品頁的摘要規格、銘牌資料表與側欄新增 Icu 欄位。
- `category-shihlin-bh-breakers.html` 的 15 張商品卡同步新增 Icu，讓客戶進入商品頁前即可核對。
- 依既有背面銘牌照片確認 14 個型號為 Icu 5 kA（AC 220V）。
- BH 3P 32A 現有兩張照片均未含可辨識背面銘牌，因此標示「待銘牌確認」，未由其他 BH 型號推定。
- 新增規則：Icu 必須連同適用電壓標示，並以銘牌或原廠型錄為依據。

## v7.9.7
- 新增技術文章 `article-magnetic-contactor-contact-deterioration.html`，作為每日一則 #003。
- 文章整理電磁接觸器主接點積碳、氧化、燒蝕、線圈電壓異常、三相電流不平衡與積熱電驛核對方向。
- `technical.html` 新增「馬達控制」分類與文章卡片。
- `index.html` 最新技術文章入口更新為每日一則 #003。
- 校正原稿中的品牌排名與誇大描述，並移除未確認的庫存、服務範圍、客製調貨及當天送達宣稱。

## v7.9.6
- 移除 `products.html` 中重複的「僑電 QDQ 保險絲」頂層分類卡。
- 保留 `category-protection.html` 中的 QDQ 保險絲分類卡與側欄入口，維持正確分類層級。
- QDQ 品牌索引、商品分類頁與 16 個既有品項頁均未刪除。

## v7.9.5
- 新增士林電機 MSO-P 系列電磁開關分類頁 `category-shihlin-magnetic-starters.html`，放入「自動控制元件」。
- 新增 14 個 MSO-P 商品頁與 14 個對應商品照片資料夾。
- 依資料夾名稱與商品照片整理完整型號、附 OL、容量與電流標示、控制電壓及可確認的 2a2b 標示。
- 原始共 80 張照片；發現 MSO-P35T 7.5HP／21A 資料夾有 3 張與 10HP／28A 資料夾完全相同，為避免規格混淆，7.5HP／21A 頁面僅使用其 1 張獨立照片；網站實際採用 77 張照片。
- 所有新增商品照片均套用淡綠灰、低透明度、斜向重複的「永信電料行」浮水印。
- 更新 `category-automation.html`、`products.html`、`category-shihlin-contactors.html`、`brand-shihlin-electric.html` 與 `brands.html` 的入口、數量及導流。

## v7.9.4
- 依最新 BH 封面規則，調整 9 個士林 BH 商品頁主圖與分類頁封面，統一改用前斜角本體照片。
- 已調整型號：BH 2P 10A、20A、30A、40A、50A；BH 3P 20A、30A、40A、50A。
- 同步重排上述 9 個商品頁的縮圖順序，商品詳細頁開啟後即以同角度主圖顯示。
- 補充 BH 系列後續新增商品的封面規則：優先使用前斜角本體照片，避免使用型號紙卡。

## v7.9.3
- 累積納入 v7.9.2：士林 BH 分類頁改為與 BHA 相同的整張卡片／照片可點擊版型。
- 士林 BH 分類封面統一使用 `image-01.jpg` 正面角度。
- `category-fuji-illuminated-pushbuttons.html` 改為 BHA 式商品卡，共 3 個商品。
- `category-gulf-motor-capacitors.html` 改為 BHA 式商品卡，共 13 個商品。
- `category-kss-cable-ties.html` 改為 BHA 式商品卡，共 14 個商品。
- `category-qdq-fuses.html` 改為 BHA 式商品卡，共 16 個商品。
- 每張商品卡均可從照片、文字或空白區域直接進入商品詳細頁。

## v7.9.1
- 新增技術文章 `article-pt100-k-thermocouple-mismatch.html`，作為每日一則 #002。
- 文章說明 PT100 與 K 型熱電偶的訊號原理、接線、輸入設定與故障排查順序。
- `technical.html` 新增「溫控測溫」分類與第二張文章卡片。
- `index.html` 的最新技術文章入口更新為每日一則 #002。
- 依網站資料原則，未刊載未確認的庫存數量、即時交期、當天快遞或品牌優劣宣稱。

## v7.9.0
- 建立品牌商品索引架構，點選常見品牌頁中已有商品的品牌卡，可查看該品牌全部已建立產品線。
- 新增 `brand-shihlin-electric.html`，分列 S-P 接觸器、BHA 小型斷路器、BH 無熔絲斷路器。
- 新增 `brand-teco.html`，分列交流接觸器與 L510s 變頻器。
- 新增 KSS、GULF、QDQ、MEAN WELL、FUJI ELECTRIC 品牌商品頁。
- 首頁中已有商品的品牌 Logo 同步連結至品牌商品索引。
- 新增品牌商品頁響應式版型與鍵盤焦點樣式。

## v7.8.1
- 首頁新增明緯 MEAN WELL 電源供應器商品入口，連結至 14 個型號的系列頁。
- 首頁台式品牌列的明緯 Logo 改為直接導向明緯商品分類。
- 常見品牌頁的明緯卡片改為可點擊商品卡，新增「已有商品頁」及「查看 14 個型號」導流。
- 調整首頁商品知識卡為桌面四欄、平板兩欄、手機單欄。

## v7.8.0
- 新增「電源與變壓器」分類頁 `category-power-supplies.html`。
- 新增「明緯電源供應器」系列頁 `category-mean-well-power-supplies.html`。
- 新增 14 個明緯 MEAN WELL 電源供應器商品頁與對應商品照片資料夾。
- 共整理 57 張商品照片，並依規則套用永信電料行淡綠灰斜向浮水印。
- 商品主圖優先採用前斜角照片；若該型號沒有前斜角照片，則改用正面照片。
- 更新 `products.html`，將「電源與變壓器」改為已建立分類入口卡片。

## v7.7.3
- 累積修正商品總覽頁，移除士林 BH 無熔絲斷路器的重複外層卡片。
- BH 系列僅保留於「配電與保護元件」分類內。
- 常見品牌頁於台式、日式、歐規各分區內，改按英文名稱 A–Z 排列。

## v7.7.2
- 統一士林 BH 無熔絲斷路器分類頁卡片封面視圖，改以本體照片為主。
- 補齊 BH 3P 32A 分類封面用圖，避免列表視圖不一致。

## v7.7.1
- 移除商品總覽頁中重複的士林 BH 無熔絲斷路器獨立卡片。
- BH 系列入口保留於「配電與保護元件」分類頁，分類層級恢復一致。

## v7.7.0
- 新增士林電機 BH 無熔絲斷路器分類頁 `category-shihlin-bh-breakers.html`。
- 新增 15 個 BH 系列商品頁與對應商品照片資料夾。
- 配電與保護元件頁 `category-protection.html` 改為顯示 BH 系列入口卡片。
- `products.html` 新增士林 BH 無熔絲斷路器卡片，並更新保護元件已建立數量。
- 更新海灣電氣與僑電企業 Logo 為純 Logo 版，並修正首頁與品牌頁結構、放大顯示。
- `assets/style.css` 新增 BH 分類卡片樣式與 GULF／QDQ Logo 專用顯示尺寸。

## v7.6.0
- 新增僑電企業 QDQ 品牌 Logo。
- 新增僑電 QDQ 保險絲與保險絲座分類頁。
- 新增 CT-10、E16 系列保險絲與 CT-FB101LA 保險絲座商品頁。

## v7.14.2（士林電機品牌頁 BH 卡片封面更新）
- 將 `brand-shihlin-electric.html` 中「BH 無熔絲斷路器」系列卡片所使用的封面圖，更新為使用者指定的新版 2P 10A 商品照片。
- 更新檔案：`assets/products/shihlin-bh/bh-2p-10a/image-02.jpg`
- 其餘版面、文案與連結維持不變。

## v7.15.0（LINE SEIKI 計數器／長度計數器）
- 新增 `category-counters-length-counters.html`，作為自動控制元件下的計數器品牌層級分類。
- 新增 `category-line-seiki-counters.html` 與 `brand-line-seiki.html`。
- 新增 5 個 LINE SEIKI 商品頁：MCF-6X AC110V、MCF-6X AC220V、MCF-6XUL DC24V、MWC 3:1-5(I)、RY1-3:10-5(I) YP。
- 原始 22 張照片比對後發現 2 組跨 MCF 電壓版本的完全相同照片；為避免混淆，網站實際採用 18 張不重複照片，全部套用永信電料行淡綠灰斜向浮水印。
- MCF 系列工作電壓只依資料夾與實拍銘牌填寫；MWC／RY 未確認的計數比、尺寸、安裝數值不自行推定。
- RY1 完整型號以本體銘牌 `RY1-3:10-5(I) YP` 為優先，包裝可見 `RY1-3:10-5(I)`；未使用無法由本體確認的額外字樣。
- 更新 `category-automation.html`、`products.html`、`brands.html`、`index.html` 與商品搜尋索引。
- 自動控制元件已建立數量由 85 更新為 90 個型號／規格；全站商品搜尋頁數由 172 增至 177。
- 固定交付規則新增：網站更新包完成時，回覆必須附「建議 Commit Summary」。

## v7.16.0（客製感溫棒／大圓頭溫度感測器）
- 啟用「溫控與量測」大分類，新增 `category-temperature-measurement.html`。
- 新增 `product-custom-temperature-probe.html`：客製感溫棒，採一張實際成品照片與客製規格確認表。
- 新增 `product-custom-connection-head-temperature-sensor.html`：客製大圓頭／接線頭型溫度感測器。
- 兩張網站商品照均加入永信電料行淡綠灰低透明度斜向浮水印，不建立訂製供應商的品牌頁或品牌索引。
- 客製規格欄位以「需求確認」方式呈現，包含 K-Type／J-Type／Pt100 等感溫需求、探棒尺寸、螺牙、線長／接線與使用條件；未確認的固定數值不自行推定。
- 新增客製品訂購提醒：訂單確認並進入製作後，除規格不符、瑕疵或依法得主張之情形外，原則上不接受任意取消或退換；完成後請依約取貨／收貨。
- 搜尋索引新增兩項客製溫度感測商品，總數 177 → 179；同步修正商品搜尋區塊原先殘留的 172 舊計數。

## v7.17.0（NKK Switches 搖頭開關／翹板開關）
- 啟用「開關與操作元件」正式分類，新增 NKK Switches 品牌層級。
- 新增 10 個 NKK 商品頁：S-39、S-43、S-302T、S-303T、S-308T、S-332、S-333T、S-338T、SW-3006A、SW-3008A。
- 10 個商品依「搖頭開關 8 型號／翹板開關 2 型號」分組，商品卡與詳情頁均可整張點擊導覽。
- 僅採用使用者提供壓縮檔中的 34 張 LINE_ALBUM 實拍照片；壓縮檔內外部參考圖不作為網站商品照片。全部實拍圖重新套用永信電料行淡綠灰斜向浮水印。
- 規格以實物銘牌為主，整理極數、端子數、ON/OFF 動作、125VAC／250VAC 銘牌額定與端子形式；並以 NKK 原廠資料交叉核對。
- `products.html` 的「開關與操作元件」由未建置改為可點擊正式分類；NKK 常見品牌卡與首頁 Logo 改為商品索引入口。
- 商品搜尋索引由 179 增至 189 個商品頁。
- `PROJECT_RULES.md` 補入客製品來電／親臨門市、舊品樣品核對與未確認規格不得宣稱可製作等固定規則。

## v7.17.1（NKK 搖頭開關段位／復歸資訊）
- NKK 8 個搖頭開關商品頁的產品摘要由 5 格補成 6 格，新增「段位／復歸」欄位。
- S-302T、S-332：固定二段；S-303T、S-333T、S-43：固定三段。
- S-308T、S-338T：三段｜雙復歸；S-39：三段｜單復歸。
- 復歸判定依 NKK 原廠切換位置表示法；括號 `(ON)` 表示瞬時／復歸位置。
- 同步更新 `assets/product-search-index.js`，新增固定二段、固定三段、單復歸、雙復歸等搜尋字詞。

## v7.18.0（台達 DELTA PLC＋客製／特殊規格服務入口）
- 啟用 `products.html` 原「PLC 與人機介面」分類，新增 `category-plc-hmi.html` 與 `category-delta-plc.html`。
- 新增台達品牌頁 `brand-delta.html`，常見品牌與首頁 Delta Logo 改為可直接進入商品索引。
- 新增 4 個台達 DVP 商品詳細頁：DVP12SA211T、DVP14SS211R、DVP60ES200T、DVP16SP11R。
- PLC 規格依本批實物銘牌與台達官方 DVP 系列型錄／系列資料交叉核對；完整整理 I/O、電源、輸出型式、記憶體、通訊、主要高速功能與尺寸。
- DVP16SP11R 明確標示為 24VDC 2W 供電的 16 點 I/O 擴充模組，避免將 AC 負載電壓誤認為模組供電。
- 本批網站採用 16 張對應商品圖片並加入永信電料行浮水印；DVP60ES200R 圖片未用於 DVP60ES200T 商品頁。
- 商品搜尋索引由 189 更新為 193 個商品頁。
- 新增 `category-custom-special.html` 作為「永信客製／特殊規格服務」集中入口；客製感溫棒與接線頭型溫度感測器仍保留於「溫控與量測」功能分類。
- `services.html` 新增「客製／特殊規格協助」，並保留來電／攜帶舊品或樣品親臨門市、規格確認與客製品訂購提醒。

## v7.18.1（每日一則 #006｜溫控器 PV／感溫輸入異常排查）
- 新增 `article-temperature-controller-pv-ll-hh-sensor-error.html`。
- 主題聚焦 PV 顯示 LL、HH、Sensor Error、s.err 或其他感溫異常時的測溫訊號鏈排查；與 #002「PT100／K 型混用」區分，本篇範圍擴及感測器斷路、端子、Input Type、Pt100 三線、熱電偶極性、補償導線與高溫配線。
- 技術敘述依 OMRON 官方技術指南、FAQ 與安全注意事項交叉核對；明確提醒不同品牌／型號錯誤代碼及端子定義不同。
- `technical.html` 新增 #006 並置頂；首頁最新技術文章同步指向 #006。
- 相關入口連至客製感溫棒與每日一則 #002，方便由故障排查延伸至規格核對。

## v7.19.0（全站商品規格完整化｜第一階段）
- 以 v7.18.1 為基準，保留既有商品分類、照片與商品內容，不刪除原資料。
- 193 個商品頁全部新增「規格補充與原廠核對」區塊。
- 依品牌／系列重新核對官方產品頁、規格書、型錄或操作手冊；完整型號可確認者補入主要電氣／機械規格。
- 對僅能確認系列共通資料或舊型號的商品，明確標記來源層級，不以相近型號推定。
- 商品搜尋索引改為同時收錄原有規格表、關鍵規格摘要與新增的原廠核對內容。
- products.html 增加規格搜尋說明，強調搜尋結果不等於跨品牌可直接替代。
- 新增 SPEC_AUDIT_v7_19_0.md，記錄各品牌本次規格核對方式與限制。


## v7.19.1
- 將全站 193 個商品詳細頁的公開區塊標題「規格補充與原廠核對」統一改為「詳細規格」。
- 原廠資料、實物資料、系列共通資料的核對層級與內容維持不變；僅調整客戶端顯示名稱，使商品頁更自然、簡潔。

## v7.21.37 — Unified product layout and Schneider category (2026-12-01)
# 永信電料行 v7.21.37 修正說明

基準：v7.21.36 Full ZIP。

- 統一 291 個商品頁上方右欄的重點規格卡版型，其中 32 頁原使用 `spec-table`，轉換為與 OMRON 相同的 `product-key-specs`。原始規格文字、型號與來源提醒均保留。
- 施耐德電磁接觸器分類頁採用與 OMRON 繼電器分類相同的左側導覽／右側分系列商品卡布局，11 個既有商品連結全部保留。
- 1052 個泛用的「主圖／照片 n」縮圖標籤改為「商品主圖／補充視角 n」。對角度已有查證的標籤維持原有「正面／側面／背面／銘牌」名稱。尚未逐張確認的照片不虛構拍攝視角。
- 以 CSS 加強手機版兩欄規格卡及文字換行。
- 同步版本號 v7.21.37，不更改產品的實際技術規格、圖檔、詢價連結、Canonical 與 Google 驗證檔。



## v7.21.38 — Clean public product specifications and customer-facing copy (2026-12-01)
- Audit 291 product pages and remove internal folder/upload qualifiers.
- Standardize Schneider public-facing specification cards and manufacturer notes.
- Preserve catalog evidence, gallery assets, product URLs, inquiry links and SEO infrastructure.

## v7.21.41
Add TECO inverter and FOTEK timer catalog entries.
