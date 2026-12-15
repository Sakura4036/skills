# Sakura4036 的 Skills

这里收录我自己写的小工具，每个技能都可以单独安装。编码工作流 [`$vibe`](https://github.com/Sakura4036/vibe-skills) 在独立仓库维护。

## [html-deck](skills/html-deck/SKILL.md)

为技术分享、培训和科普制作 HTML 幻灯片。用方向键逐步放映，讲者可以在单独的窗口查看备注。内置 12 页浏览器缓存示例，可直接试讲。

```sh
npx skills add Sakura4036/skills --global --agent codex --skill html-deck
```

安装后可以这样用：

```text
$html-deck 给刚学前端的同学讲浏览器缓存。用两次打开同一张首页的例子，解释第二次还要不要下载。
```

想先试讲示例，可以在仓库根目录运行以下命令，再打开 `tests/cases/demo/index.html` 或启动 Claude Code 的 `html-deck-demo` 预览。

```sh
python3 skills/html-deck/scripts/new_deck.py tests/cases/demo
```

## 安装整个集合

Codex：

```sh
codex plugin marketplace add Sakura4036/skills
codex plugin add sakura-skills@sakura-skills
```

Claude Code：

```text
/plugin marketplace add Sakura4036/skills
/plugin install sakura-skills@sakura-skills
```

[MIT 许可](LICENSE) · [来源与版本](docs/third-party-skills.md)
