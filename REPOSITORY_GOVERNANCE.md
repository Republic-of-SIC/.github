# 仓库治理清单

## Branch protection

对内部代码仓库的默认分支建议启用：

- 禁止直接 push 和强制推送。
- 必须通过 Pull Request 合并。
- 至少一名维护者审核。
- 要求仓库对应的 CI 检查通过。
- 新提交后要求重新审核。
- 合并后自动删除已合并分支。

## Security

在仓库 Settings 中确认：

- Dependency graph 和 Dependabot alerts 已开启。
- Secret scanning 与 push protection 已开启。
- 私有漏洞报告或 Security Advisories 已开启。
- Actions 的默认 GITHUB_TOKEN 权限保持只读，工作流按需提升。
- 公开仓库不包含内部地址、认证材料、个人数据或运行时凭据。

## Release

内部服务发布时使用版本 Tag，并维护 CHANGELOG。生产部署应关联明确的 commit 或 release，不直接依赖可变分支。

## Ownership

CODEOWNERS 应指向组织指定的维护者或 GitHub Team，并按代码、文档和基础设施范围细分负责人。
