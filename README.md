# page2401/quarto — Quarto 1.11 科学出版基准实测子站

本仓库为 [page2401.github.io](https://page.2401.xyz/) 静态网站生成器多维基准对比平台的 **Quarto (`1.11.9`)** 独立派生子站，线上挂载路径为 <https://page.2401.xyz/quarto/>。

## 锁定工具链（`ssg-lock.json`）

- **Quarto CLI**: `1.11.9`
- **Pandoc**: `3.10.0` (内嵌 AST 编译器，启用 `markdown+alerts` 与 Skylighting 静态词法高亮)
- **Deno**: `2.9.8` (内嵌 TypeScript 运行时)
- **Bootstrap**: `5.3.1` (`cosmo` / `darkly` 双色主题，`$web-font-path: false` 零外部字体请求)
- **KaTeX**: `0.19.1` (纯本地 `vendor/katex/` 闭环)
- **Mermaid**: `11.12.0` (Quarto 内置 `site_libs/quarto-diagram/mermaid.min.js`)

## 本地构建

```bash
quarto render
touch _site/.nojekyll
```
