# Hermes 运行时事实

## 插件

- 启用或停用插件走 `hermes plugins enable <name>` / `hermes plugins disable <name>`，不要直接改 `~/.hermes/config.yaml`。
- 插件重挂：先把插件目录 `ln -s` 回仓库再 `enable`；改代码要 `disable` → `enable` 热载。

## 钩子

- 钩子取参按运行时键名：`post_llm_call` 的响应参数名为 `assistant_response`。

## 技能

- stock 技能升级会被覆盖：本地判据不要写进 stock 技能，正本放 `local` 的自建技能里。
- stock 技能超线只记不动手。
