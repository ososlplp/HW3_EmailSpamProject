# 專題作業三：電子郵件垃圾郵件分類 (Email Spam Classification)

## ✨ 專案概覽

本專案旨在實作一個強健的垃圾郵件分類器，並作為 **OpenSpec 規範驅動開發 (Spec-Driven Development)** 工作流程的實踐案例。

我們基於 Packt 出版社教材的 Chapter 3 基礎，**擴展了資料預處理步驟**、**豐富了模型評估視覺化**，並整合了 **Streamlit 互動式網頁應用程式**作為前端展示。

---

## 🚀 核心功能與技術棧

### 💡 主要特色
* **✅ OpenSpec 流程合規：** 所有開發步驟均透過 AI Coding CLI 結合 OpenSpec 提案、實作、驗證、歸檔流程完成。
* **✅ ML Pipeline 強化：** 實作文本預處理（清洗、分詞）、特徵工程（TF-IDF）與模型訓練。
* **✅ 模型選擇：** 採用 **[Logistic Regression / Naïve Bayes / SVM]** 模型進行分類。
* **✅ Streamlit UI：** 具備互動式文本輸入框，即時預測輸入郵件是否為垃圾郵件。
* **✅ 進階視覺化：** 展示混淆矩陣與 ROC 曲線，提升模型可解釋性。

### ⚙️ 技術棧
| 類別 | 工具/函式庫 |
| :--- | :--- |
| **工作流** | OpenSpec (規範驅動開發), AI Coding CLI (例如 Copilot CLI/Gemini) |
| **核心語言** | Python |
| **資料科學** | Pandas, NumPy, NLTK, Scikit-learn (sklearn) |
| **視覺化** | Matplotlib / Plotly / Seaborn |
| **前端部署** | Streamlit |

---

## 🛠️ 專案設置與運行指南

### 1. 環境準備
請確保您的系統已安裝 Python (建議 3.9+) 和 Git。

```bash
# 複製專案到本地
git clone [https://github.com/kaiiicoding94/HW3_EmailSpamProject.git](https://github.com/kaiiicoding94/HW3_EmailSpamProject.git)
cd HW3_EmailSpamProject

# 建立虛擬環境 (可選，但建議)
python -m venv venv
source venv/bin/activate  # macOS/Linux
# venv\Scripts\activate   # Windows

# 安裝所有依賴套件
pip install -r requirements.txt
