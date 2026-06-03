# PrivacyPages

各应用的隐私政策、用户协议等合规文档集中存放仓库，按应用分目录管理，便于 App Store 公开链接与版本维护。

## 目录结构

```
PrivacyPages/
├── README.md
└── petopia/                 # Petopia 应用
    ├── README.md
    ├── privacy-policy.md
    └── technical-support.md
```

## 应用索引

| 应用 | 目录 | 隐私政策 | 技术支持 |
|------|------|----------|----------|
| Petopia | [`petopia/`](./petopia/) | [privacy-policy.md](./petopia/privacy-policy.md) | [technical-support.md](./petopia/technical-support.md) |

## 新增应用

1. 在仓库根目录创建以应用名命名的文件夹（小写，如 `myapp/`）
2. 放入 `privacy-policy.md` 及可选的 `terms-of-service.md` 等
3. 在本 README 的应用索引表中补充一行

## GitHub Pages

可将本仓库启用 GitHub Pages（Source: `main` 分支 / root），公开 URL 格式：

`https://<username>.github.io/PrivacyPages/<app>/privacy-policy`
