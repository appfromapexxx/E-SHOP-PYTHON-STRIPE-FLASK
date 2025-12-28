# E-SHOP-PYTHON-STRIPE-FLASK 🛒

一個使用 **Python Flask** 框架打造的電商網站，仿照 Nike 官網風格設計，並整合 **Stripe** 線上付款功能。

## ✨ 功能特色

- 🏠 **首頁展示** - 精美的產品展示頁面
- 📦 **商品列表** - 瀏覽所有商品
- 🛒 **購物車** - 管理您的購物清單
- 💳 **Stripe 付款** - 安全的線上信用卡付款
- ✅ **付款結果頁** - 成功/取消付款提示

## 🚀 快速開始

### 環境需求

- Python 3.9+
- [uv](https://github.com/astral-sh/uv) (推薦) 或 pip

### 安裝步驟 (使用 uv ⚡️)

1. **複製專案**
   ```bash
   git clone https://github.com/appfromape/E-SHOP-PYTHON-STRIPE-FLASK.git
   cd E-SHOP-PYTHON-STRIPE-FLASK
   ```

2. **設定 Stripe API Key**
   
   編輯 `main.py`，將 `stripe.api_key` 替換為您的 Stripe 測試金鑰：
   ```python
   stripe.api_key = "sk_test_your_key_here"
   ```

3. **啟動伺服器 (自動安裝依賴)**
   ```bash
   uv run main.py
   ```

4. **開啟瀏覽器**
   
   前往 [http://127.0.0.1:5000](http://127.0.0.1:5000)

<details>
<summary>📦 傳統安裝方式 (使用 pip)</summary>

```bash
# 建立虛擬環境
python3 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 安裝依賴
pip install flask stripe

# 啟動
python main.py
```

</details>

## 📁 專案結構

```
E-SHOP-PYTHON-STRIPE-FLASK/
├── main.py              # Flask 應用程式主程式
├── static/
│   ├── css/             # 樣式表
│   └── img/             # 圖片資源
├── templates/
│   ├── index.html       # 首頁
│   ├── list.html        # 商品列表頁
│   ├── shopcar.html     # 購物車頁面
│   ├── checkout.html    # 結帳頁面
│   ├── success.html     # 付款成功頁
│   └── cancel.html      # 付款取消頁
└── README.md
```

## 🔗 路由說明

| 路由 | 方法 | 說明 |
|------|------|------|
| `/` | GET | 首頁 |
| `/lists` | GET | 商品列表 |
| `/shopcar` | GET | 購物車 |
| `/checkout` | GET | 結帳頁面 |
| `/create-checkout-session` | POST | 建立 Stripe 付款 Session |

## 📸 專案截圖

### 首頁
![首頁](1.png)

### 商品列表
![商品列表](2.png)

### 購物車
![購物車](3.png)

### 結帳頁面
![結帳頁面](4.png)

## ⚠️ 注意事項

### 🔒 安全性設定

本專案使用**環境變數**管理敏感資訊，請勿將真實金鑰提交到 Git！

1. **複製環境變數範本**
   ```bash
   cp .env.example .env
   ```

2. **編輯 `.env` 填入實際值**
   ```bash
   FLASK_SECRET_KEY=your-random-secret-key
   STRIPE_SECRET_KEY=sk_test_your_actual_key
   ```

3. **產生安全的 Secret Key**
   ```bash
   python -c "import secrets; print(secrets.token_hex(32))"
   ```

### ⚡ 其他注意事項

- 目前使用 Stripe **測試模式**，正式上線請更換為正式 API 金鑰
- `YOUR_DOMAIN` 變數需根據部署環境調整
- `.env` 檔案已被 `.gitignore` 忽略，不會被提交

## 📄 授權

MIT License

---

Made with ❤️ by [appfromape](https://github.com/appfromape)
