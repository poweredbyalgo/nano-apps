
**角色**：你是一位精通前端开发的专家。

**任务**：创建一个**单文件 HTML 网页**，用于展示现代化的 Landing Page（着陆页）。

**技术栈要求**：
1.  **Tailwind CSS (No-Build)**：直接通过 CDN `<script src="https://cdn.tailwindcss.com"></script>` 引入。
2.  **Alpine.js**：直接通过 CDN 引入，用于处理页面交互。
3.  **单文件结构**：所有的 HTML 结构、CSS 样式（尽可能使用 Tailwind 类，少量自定义样式写在 `<style>` 中）和 JS 逻辑都必须包含在同一个 `.html` 文件中。

**设计与功能要求**：
1.  **响应式布局**：完美适配移动端和桌面端。
2.  **交互功能**：
    * **移动端导航栏**：使用 Alpine.js (`x-data`, `x-show`, `x-transition`) 实现点击汉堡菜单展开/收起的效果。
    * **动态组件**：包含一个使用 Alpine.js 实现的简单交互组件（例如：FAQ 折叠面板、Tab 选项卡切换或模态框）。
3.  **视觉风格**：设计风格需现代、极简，并在 `<script>` 标签中配置 Tailwind 的自定义颜色扩展，使视觉更协调。
4.  **图标**：使用 Phosphor Icons 或类似的 CDN 图标库。
