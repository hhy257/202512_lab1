# 安全性指南

本項目遵循以下安全性最佳實踐：

## 代碼安全

### 已修複的安全漏洞

1. **CWE-95: 不安全的 `eval()` 使用**
   - ❌ 已移除: 直接使用 `eval()` 函數
   - ✅ 解決方案: 使用正常的函數調用代替

2. **CWE-79: 跨網站腳本攻擊 (XSS)**
   - ❌ 已移除: 使用 `innerHTML` 設置不可信的用戶輸入
   - ✅ 解決方案: 使用 `textContent` 代替

3. **CWE-94: 代碼注入**
   - ❌ 已移除: 在 `setTimeout` 中使用字符串和 `eval()`
   - ✅ 解決方案: 使用回調函數代替

4. **CWE-798: 硬編碼的憑證**
   - ❌ 已移除: 硬編碼的 API 密鑰和數據庫連接字符串
   - ✅ 解決方案: 使用環境變量（若需要）

5. **CWE-1333: 危險的正則表達式 (ReDoS)**
   - ❌ 已修複: 使用容易導致正則表達式拒絕服務的模式
   - ✅ 解決方案: 使用簡單的、不易出現性能問題的正則表達式

## 容器安全

### Dockerfile 安全性增強

- ✅ 使用輕量級 Alpine 基礎映像
- ✅ 定期更新基礎映像和依賴
- ✅ 設置非 root 用戶運行 (nginx)
- ✅ 配置正確的文件權限 (755)
- ✅ 添加健康檢查
- ✅ 暴露非特權端口 (8080)

## Web 服務器安全

### Nginx 配置安全性

- ✅ 禁用服務器版本信息
- ✅ 設置適當的 HTTP 安全標頭
  - `X-Frame-Options: SAMEORIGIN` - 防止點擊劫持
  - `X-Content-Type-Options: nosniff` - 防止 MIME 類型嗅探
  - `X-XSS-Protection: 1; mode=block` - XSS 保護
  - `Referrer-Policy` - 控制引用政策
  - `Permissions-Policy` - 限制瀏覽器功能
  - `Strict-Transport-Security` - 強制 HTTPS
- ✅ 限制 HTTP 方法 (僅允許 GET, HEAD, OPTIONS)
- ✅ 拒絕訪問隱藏文件
- ✅ 設置客戶端上傳大小限制
- ✅ 配置緩存策略

## HTML/JavaScript 安全

### HTML 增強

- ✅ 添加 Content-Security-Policy 元標籤
- ✅ 設置適當的 meta 標籤
- ✅ 使用 `nosniff` 和安全標頭

### JavaScript 最佳實踐

- ✅ 避免使用 `eval()` 和 `Function()` 構造函數
- ✅ 使用 `textContent` 代替 `innerHTML`
- ✅ 驗證和清理用戶輸入
- ✅ 使用安全的 DOM API

## 版本控制安全

### .gitignore 設置

- ✅ 排除環境變量文件 (.env)
- ✅ 排除敏感密鑰和證書
- ✅ 排除日誌文件
- ✅ 排除臨時文件

## CI/CD 安全

本項目使用以下安全掃描工具：

1. **Semgrep** - 源代碼安全掃描 (SAST)
2. **Dependency-Check** - 依賴漏洞檢測 (SCA)
3. **Trivy** - 容器映像掃描
4. **Checkov** - 基礎設施即代碼 (IaC) 檢查
5. **Gitleaks** - Secret 掃描

## 安全更新

- ⚠️ 定期更新依賴和基礎映像
- ⚠️ 監控安全公告和 CVE
- ⚠️ 測試更新後的版本

## 報告安全漏洞

如果發現安全漏洞，請不要在公開的 issue 中報告。請通過郵件或其他私密方式報告。

---

最後更新: 2025-12-20
