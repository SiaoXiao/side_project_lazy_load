<h1 align="center">Lazy Load懶加載</h1>
<p align="center">
  <img src="https://img.shields.io/badge/node-v18.16.0-yellowgreen" >
  <img src="https://img.shields.io/badge/npm-v9.5.1-blue" >
  <img src="https://img.shields.io/badge/vue-v3.5.48-green">
  <img src="https://img.shields.io/badge/vite-v6.4.6-yellow">
  <img src="https://img.shields.io/badge/tailwindcss-v3.3.5-blue" >
</p>

![This is the demo page](./preview.jpg)

![This is the demo page](./preview_2.jpg)

<h2>
<a href="https://side-project-lazy-load.vercel.app/">
 demo here
</a>
</h2>


## 📄 Description

This project uses Vite as the build tool, Vue3 as the front-end framework, and TailwindCSS as the CSS framework to create an Lazy Load page. Through this project, developers can learn how to use Vue3 and TailwindCSS to quickly build web applications with a professional look and feel.


## 📋 Project Structure

1. Home page: show the Lazy Load.

## 🚀 Features

- The page is developed with Vue.js framework.
- The page is use Tailwind CSS framework.
- Build tool use Vite.
- There is no database required.


## 📦 Setup & Development Server

1. Run `npm i` or `npm install` to install the Node.js dependencies.
2. Run `npm run dev` to run server. Server is listening on localhost:3000.
3. Open `http://localhost:8080/` in your browser.

## 🔒 異動紀錄

### 2026-12-24：安全性重大更新

**原因**

GitHub Dependabot 在本專案偵測到 126 則安全警示，其中 3 則為嚴重等級。

**更新內容**

| 項目 | 更新前 | 更新後 |
| --- | --- | --- |
| vite | 4.5.0 | 6.4.6 |
| @vitejs/plugin-vue | 4.4.1 | 5.2.4 |
| vue | 3.3.8 | 3.5.48 |

其他有漏洞的間接相依套件也一併更新到修補版本。

**結果**：更新後 `npm audit` 回報 0 個漏洞，打包成功，主要頁面與更新前比對顯示正常。

### 2026-12-24：倉庫由公開改為私人

**評估原因**

GitHub Dependabot 在本專案偵測到安全漏洞（以下為通知中列出的部分），因此在更新完成前，先將倉庫改為私人。

| 套件 | 嚴重程度 | CVE | 風險 |
| --- | --- | --- | --- |
| vite | 嚴重 | CVE-2026-140097 | 開發伺服器對網路開放時，可能被遠端執行程式碼 |
| cross-spawn | 高 | CVE-2026-137197 | 在 Windows 上可能被注入指令 |

**解決做法**

| 套件 | 做法 |
| --- | --- |
| vite | 目前為 4.x，需升級到 6.4.6 以上，並將 @vitejs/plugin-vue 一併升級到支援 Vite 6 的版本 |
| cross-spawn | 間接相依套件，需更新到 7.1.1 以上；若無法直接更新，在 package.json 用 overrides 指定版本 |

更新後執行 npm run dev 與 npm run build 確認功能正常。修復完成前，不要用 --host 將開發伺服器開放到網路上。

**狀態**：已完成。漏洞已於同日修復，見上方「安全性重大更新」。
