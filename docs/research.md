# 科研经历

## 研究方向

开源软件工程与 DevOps：关注开源社区的协作流程、代码评审机制，以及持续集成/持续部署（CI/CD）
在开源项目质量保障中的作用。目前以课程实验与开源项目实践为主，未取得正式科研成果或获奖，
本页只记录已经真实完成的学习与研究训练内容。

## 课程实践与研究训练

### 开源软件开发实践 Lab2：开源软件开发协作流程

**2026 年 11 月**

- 在 Java 编程题「最大整除子集」中定位并修复 6 处缺陷（数组长度少算 1、`maxVal` 误用下标、
  内层循环漏掉 `j = 0`、`maxVal` 记录下标而非元素值、缺少空数组保护、缺少 `null` 保护）。
- 为该题编写 24 个 JUnit 5 单元测试用例，覆盖等价类、边界值、异常输入、特殊输入与回归测试，
  并用位掩码暴力枚举给出独立的最优长度基准，避免「用同一个算法验证自己」。
- 完成 Fork → 分支开发 → Pull Request → 互相评审 → 合并的完整协作流程，并采纳评审人
  （2024113258 孙戴琛）的建议，把「原地排序入参数组」改为在副本上排序，消除方法副作用。

### 开源软件开发实践 Lab3：开源项目贡献

**2026 年 11 月**

- 参与 `DeepSourceCorp/good-first-issue` 项目：发现 `parse_github_url` 对
  `https://evilgithub.com/acme/widget` 这类仿冒域名（以及 `https://example.com/github.com/acme/widget`）
  会错误解析出 owner/repo 的缺陷。
- 提交 Issue（#2866）与 Pull Request（#2867），把基于正则的解析改为结构化校验主机名，
  并补充相应的单元测试。

### 开源软件开发实践 Lab4：开源软件开发中的 DevOps

**2026 年 12 月**

- 实验 2.1：把 Lab2 修复后的程序与单元测试迁移为 Maven 项目，配置 GitHub Actions 工作流，
  验证 push 触发自动构建，并用「人为改错断言」的方式验证 CI 能正确检测测试失败。
- 实验 2.2：使用 MkDocs + Material 构建个人简历静态站点，通过 GitHub Actions 自动部署到
  `gh-pages` 分支并由 GitHub Pages 发布（即本站）。
- 实验 2.3：在 Jenkins 中创建 Freestyle Project，使用 Poll SCM 定时检查 `dev` 分支，
  执行 Maven 测试通过后由 GitHub CLI 自动创建 `dev → main` 的 Pull Request。

## 说明

本页内容均来自已经实际完成的课程实验记录，未虚构论文、专利、竞赛获奖或科研项目。
