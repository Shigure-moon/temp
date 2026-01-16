# 将 temp 项目上传到 GitHub 指南

## ✅ 准备工作检查

您的项目已经准备好了！

- ✅ `CMakeLists.txt` - 存在
- ✅ `.github/workflows/ci.yml` - 已配置
- ✅ Qt 版本: 6.4.0
- ✅ 项目名称: temp

## 📤 上传步骤

### 方法一：如果是新项目（首次上传）

#### 1. 进入项目目录

```bash
cd /home/shigure/MyCppProject/temp
```

#### 2. 初始化 Git 仓库（如果还没有）

```bash
# 检查是否已有 Git 仓库
git status

# 如果没有，初始化仓库
git init
```

#### 3. 添加文件到 Git

```bash
# 添加所有文件（包括配置文件）
git add .

# 或只添加特定文件
git add CMakeLists.txt src/ include/ ui/ resources/ .github/
```

#### 4. 提交代码

```bash
git commit -m "初始提交: temp Qt 项目 + GitHub Actions CI/CD 配置"
```

#### 5. 在 GitHub 上创建新仓库

1. 登录 GitHub
2. 点击右上角 "+" → "New repository"
3. 仓库名称: `temp` (或您想要的名称)
4. **不要**勾选 "Initialize this repository with a README"
5. 点击 "Create repository"

#### 6. 连接并推送代码

```bash
# 添加远程仓库（将 YOUR_USERNAME 替换为您的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/temp.git

# 或使用 SSH（如果已配置 SSH 密钥）
# git remote add origin git@github.com:YOUR_USERNAME/temp.git

# 推送代码
git branch -M main
git push -u origin main
```

### 方法二：如果项目已有 Git 仓库

#### 1. 进入项目目录

```bash
cd /home/shigure/MyCppProject/temp
```

#### 2. 添加配置文件

```bash
# 添加 GitHub Actions 配置文件
git add .github/workflows/ci.yml

# 提交
git commit -m "添加 GitHub Actions CI/CD 配置 (Qt 6.4.0)"
```

#### 3. 推送到 GitHub

```bash
git push
```

## 🎯 验证上传

### 1. 检查 GitHub 仓库

- 进入您的 GitHub 仓库页面
- 确认 `.github/workflows/ci.yml` 文件存在

### 2. 检查 Actions 是否触发

1. 在 GitHub 仓库页面点击 **"Actions"** 标签页
2. 应该能看到一个新的 workflow run（如果已推送代码）
3. 点击运行记录查看构建进度

### 3. 查看构建结果

- **绿色 ✓**: 构建成功
- **红色 ✗**: 构建失败（点击查看错误日志）

## 📝 重要提示

### ✅ 确保提交了这些文件

```bash
# 必需文件
CMakeLists.txt          # CMake 配置文件
.github/workflows/ci.yml # GitHub Actions 配置

# 项目文件
src/                    # 源代码
include/                # 头文件
ui/                     # UI 文件
resources/              # 资源文件
translations/           # 翻译文件（如果有）
```

### ❌ 不要提交这些文件

```bash
# 已在 .gitignore 中的文件会自动忽略
build/                  # 构建输出目录
*.o, *.a, *.so         # 编译产物
.vscode/settings.json  # IDE 配置（某些设置）
```

## 🔍 检查清单

上传前请确认：

- [ ] `.github/workflows/ci.yml` 文件存在
- [ ] `CMakeLists.txt` 文件存在
- [ ] 项目可以本地构建（测试: `cmake -B build -S . && cmake --build build`）
- [ ] Git 仓库已初始化
- [ ] 文件已提交到 Git
- [ ] 已连接到 GitHub 远程仓库
- [ ] 代码已推送到 GitHub

## 🚀 上传后会发生什么？

1. **自动触发构建**: 每次 `push` 代码时会自动触发构建
2. **多平台构建**: 在 Windows、macOS、Ubuntu 三个平台上并行构建
3. **构建产物**: 如果构建成功，可以在 Actions 页面下载构建产物
4. **构建日志**: 查看每个平台的详细构建日志

## ❓ 常见问题

### Q: 构建失败怎么办？

A: 
1. 点击失败的构建任务
2. 查看错误日志
3. 常见原因：
   - CMakeLists.txt 配置错误
   - 缺少必需的 Qt 模块
   - 源代码编译错误

### Q: 如何修改触发条件？

A: 编辑 `.github/workflows/ci.yml` 文件的 `on:` 部分

### Q: 如何只构建特定平台？

A: 编辑 `.github/workflows/ci.yml`，在 `matrix:` 的 `os:` 和 `host:` 中删除不需要的平台

### Q: 如何下载构建产物？

A: 在 GitHub Actions 页面：
1. 点击成功的 workflow run
2. 在底部找到 "Artifacts" 部分
3. 下载对应的平台构建产物

---

**提示**: 首次推送后，GitHub Actions 会自动开始构建。您可以在仓库的 "Actions" 标签页查看构建进度。
