# WordPress Demo (no upstream history)

这是一个用于练手/交付演练的 WordPress 快照仓库：
- 仅保留当前代码快照（不保留 WordPress 上游巨量 Git 历史）
- 适合用 PHPStudy / Nginx + MySQL 本地快速跑通“主题/插件/上线排障”流程

## 本地运行（PHPStudy 思路）

1) PHPStudy 启动 Nginx + MySQL（PHP 7.4/8.2 均可）
2) 站点根目录指向本仓库根目录
3) 新建数据库（建议：`wordpress`，编码 `utf8mb4`）
4) 复制配置：`wp-config-sample.php` → `wp-config.php` 并填 DB 信息
5) 访问站点完成安装

### Nginx 伪静态（固定链接 + /wp-json 必需）

```nginx
location / {
  try_files $uri $uri/ /index.php?$args;
}
```

## Notes
- `wp-config.php`、`wp-content/uploads/` 等本地文件已在 `.gitignore` 排除。
