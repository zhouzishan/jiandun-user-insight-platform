# 用户洞察平台 GitHub Pages 发布版

这是可部署到 GitHub Pages 的前端版本，适合让公司同事通过公网链接访问。

## 当前能力

- 支持公网访问：上传到 GitHub Pages 后，公司同事可以通过 `github.io` 链接打开。
- 支持共享数据：当前页面已连接共享数据接口 `https://planning-fat-examples-dual.trycloudflare.com/api/state`。
- 支持多人协作：同事在页面中新增品类、产品、导入问卷、删除问卷、生成洞察后，数据会写入同一套共享状态。
- 支持 Excel / CSV 导入、品类与产品管理、问卷管理、字段映射、用户洞察报告、报告导出。

## 重要说明

当前共享数据接口来自本机运行的 Cloudflare 临时隧道。只有在这台电脑保持以下服务运行时，其他人才能正常同步数据：

- `shared-server.js`
- `cloudflared.exe`

如果要长期给公司使用，建议把共享后端部署到 Render、Railway、Cloudflare Worker、Supabase 或公司服务器，再把 `index.html` 里的 `SHARED_STATE_ENDPOINT` 改成稳定后端地址。

## GitHub Pages 部署步骤

1. 在 GitHub 新建公开仓库，例如 `user-insight-platform`。
2. 上传本目录下所有文件到仓库根目录：
   - `index.html`
   - `.nojekyll`
   - `README.md`
   - `assets/xlsx.full.min.js`
3. 进入仓库 `Settings` -> `Pages`。
4. Source 选择 `Deploy from a branch`。
5. Branch 选择 `main`，目录选择 `/root`。
6. 保存后等待 1-3 分钟。
7. 打开 `https://你的GitHub用户名.github.io/user-insight-platform/`。

## 后端接口

当前前端读写接口：

```text
https://planning-fat-examples-dual.trycloudflare.com/api/state
```

健康检查接口：

```text
https://planning-fat-examples-dual.trycloudflare.com/api/health
```
