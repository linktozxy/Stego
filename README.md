# 工业数据提交截图工具

一个专为工业项目设计的网页截图工具，用于在数据提交前自动截取完整页面截图，支持长页面自动滚动拼接，便于合规性检验。

## 功能特点

- ✅ **完整页面截图**：自动截取整个网页内容，包括需要滚动查看的部分
- ✅ **长页面智能拼接**：自动处理长页面，生成完整的拼接图片
- ✅ **多页面支持**：可同时截取多个关联页面
- ✅ **即时预览**：截图后立即显示预览效果
- ✅ **一键下载**：支持将截图保存为 PNG 格式
- ✅ **提交前自动截图**：在数据提交时自动触发截图流程
- ✅ **操作状态追踪**：实时显示操作状态和历史记录
- ✅ **纯前端实现**：无需后端服务器，直接集成到现有项目

## 技术栈

- **核心库**: [dom-to-image-more](https://github.com/1904labs/dom-to-image-more) (MIT 许可证)
- **纯 HTML/CSS/JavaScript**: 无框架依赖，易于集成
- **响应式设计**: 适配各种屏幕尺寸

## 快速开始

### 方法一：直接打开 HTML 文件

```bash
# 直接在浏览器中打开 index.html 文件即可使用
open index.html  # macOS
start index.html  # Windows
xdg-open index.html  # Linux
```

### 方法二：使用本地服务器（推荐）

```bash
# 安装依赖
npm install

# 启动本地服务器
npm start

# 访问 http://localhost:8080
```

## 使用方法

1. **填写数据表单**：输入项目名称、选择数据类型、填写描述等信息
2. **选择截图范围**：勾选需要截图的页面（支持多页面）
3. **执行截图**：
   - 点击"📷 截取屏幕"按钮手动截图
   - 或点击"✅ 截图并提交数据"自动截图后提交
4. **预览和下载**：在预览区查看截图，可点击下载保存

## 集成到现有项目

### 步骤 1：引入库文件

在您的 HTML 页面中添加：

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/dom-to-image-more/3.4.0/dom-to-image-more.min.js"></script>
```

### 步骤 2：添加截图函数

```javascript
async function capturePageScreenshot() {
    const node = document.querySelector('body'); // 或指定其他容器
    
    const blob = await domtoimage.toBlob(node, {
        bgcolor: '#ffffff',
        quality: 1.0
    });
    
    // 下载到本地
    const link = document.createElement('a');
    link.download = `screenshot_${Date.now()}.png`;
    link.href = URL.createObjectURL(blob);
    link.click();
    
    return blob;
}
```

### 步骤 3：在提交按钮上绑定

```javascript
document.getElementById('submitBtn').addEventListener('click', async () => {
    // 先截图
    await capturePageScreenshot();
    
    // 再提交数据
    submitFormData();
});
```

## 高级配置

### 自定义截图区域

```javascript
// 只截取特定区域
const node = document.querySelector('#specific-section');
const blob = await domtoimage.toBlob(node, options);
```

### 调整图片质量

```javascript
const blob = await domtoimage.toBlob(node, {
    quality: 0.95, // 0.0 - 1.0，默认 1.0
    bgcolor: '#ffffff'
});
```

### 处理跨域图片

如果页面包含跨域图片，需要确保图片服务器允许 CORS：

```
Access-Control-Allow-Origin: *
```

## 合规性检验集成

### 上传截图到服务器

```javascript
async function uploadScreenshot(blob, submissionId) {
    const formData = new FormData();
    formData.append('screenshot', blob, `screenshot_${submissionId}.png`);
    formData.append('submissionId', submissionId);
    
    const response = await fetch('/api/upload-screenshot', {
        method: 'POST',
        body: formData
    });
    
    return await response.json();
}
```

### 添加元数据

```javascript
screenshotHistory.push({
    timestamp: new Date().toISOString(),
    operator: currentUser,
    projectName: projectName,
    dataType: dataType,
    submissionId: generateSubmissionId(),
    screenshotBlob: blob
});
```

## 浏览器兼容性

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Edge 79+
- ✅ Safari 12+
- ⚠️ IE 不支持（需要使用现代浏览器）

## 许可证

本项目采用 MIT 许可证，允许商业使用和修改。

核心依赖库 [dom-to-image-more](https://github.com/1904labs/dom-to-image-more) 同样采用 MIT 许可证。

## 注意事项

1. **性能优化**：对于非常大的页面，截图可能需要几秒钟时间
2. **内存限制**：超大页面可能受浏览器内存限制
3. **跨域资源**：确保所有图片等资源允许跨域访问
4. **动态内容**：加载中的内容可能无法正确捕获，建议等待页面完全加载后再截图

## 技术支持

如需定制开发或技术支持，请联系开发团队。

---

**版本**: 1.0.0  
**更新日期**: 2024  
**适用场景**: 工业数据提交、合规性检验、审计追踪
