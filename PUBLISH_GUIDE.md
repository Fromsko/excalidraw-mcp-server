# NPM 包发布指南

## 📦 包信息

- **包名**: `@fromsko/excalidraw-mcp-server`
- **版本**: `1.0.0`
- **原作者**: [@yctimlin](https://github.com/yctimlin)
- **维护者**: [@fromsko](https://github.com/fromsko)

## ✅ 发布前检查清单

### 1. 基础检查

- [x] 项目构建成功 (`npm run build`)
- [x] 包含 LICENSE 文件（保留原作者版权）
- [x] 更新了 README.md（添加 fork 信息）
- [x] 创建了 .npmignore 文件
- [x] 包名更新为 `@fromsko/excalidraw-mcp-server`

### 2. package.json 检查

- [x] 正确的包名和版本
- [x] 保留原作者信息
- [x] 添加维护者信息
- [x] 更新仓库地址
- [x] 正确的 bin 配置

### 3. 文件结构检查

- [x] `dist/` 目录包含编译后的文件
- [x] `src/` 目录包含源代码
- [x] 前端构建文件在 `dist/frontend/`

## 🚀 发布步骤

### 步骤 1: 最终验证

```bash
# 检查包内容
npm pack --dry-run

# 运行类型检查
npm run type-check

# 测试构建
npm run build
```

### 步骤 2: 登录 NPM

```bash
# 登录到 NPM (如果还未登录)
npm login

# 验证登录状态
npm whoami
```

### 步骤 3: 发布包

```bash
# 发布到 NPM
npm publish

# 或者如果是第一次发布 scoped package
npm publish --access public
```

### 步骤 4: 验证发布

```bash
# 检查包是否成功发布
npm view @fromsko/excalidraw-mcp-server

# 测试安装
npm install -g @fromsko/excalidraw-mcp-server
```

## 📝 发布说明

这是对 [@yctimlin/mcp_excalidraw](https://github.com/yctimlin/mcp_excalidraw) 项目的 fork 版本，主要变更：

### 🔄 变更内容

1. **包名变更**: `mcp-excalidraw-server` → `@fromsko/excalidraw-mcp-server`
2. **维护者**: 添加 @fromsko 作为包维护者
3. **仓库**: 指向新的 fork 仓库
4. **版本重置**: 从 1.0.0 开始
5. **文档更新**: 添加 fork 信息和致谢

### ⚖️ 许可证和致谢

- 遵循原项目的 MIT 许可证
- 保留原作者 @yctimlin 的版权信息
- 在 README 中明确标注这是一个 fork 版本
- 添加了贡献者信息

### 🎯 使用方式

```bash
# 全局安装
npm install -g @fromsko/excalidraw-mcp-server

# 或直接运行
npx @fromsko/excalidraw-mcp-server
```

### 🔧 Claude Desktop 配置

```json
{
	"mcpServers": {
		"excalidraw": {
			"command": "npx",
			"args": ["-y", "@fromsko/excalidraw-mcp-server"]
		}
	}
}
```

## ⚠️ 注意事项

1. **版权尊重**: 确保遵循原项目的 MIT 许可证
2. **更新维护**: 定期同步原项目的更新
3. **用户告知**: 在文档中明确这是 fork 版本
4. **功能兼容**: 保持与原项目的 API 兼容性

## 🔄 后续维护

### 同步原项目更新

```bash
# 添加原项目为 upstream
git remote add upstream https://github.com/yctimlin/mcp_excalidraw.git

# 获取原项目更新
git fetch upstream

# 合并更新
git merge upstream/main
```

### 版本管理

- 遵循语义化版本控制
- 重大更新时更新 README
- 保持与原项目的功能兼容性
