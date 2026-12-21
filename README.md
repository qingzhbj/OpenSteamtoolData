# OpenSteamtoolData

OpenSteamTool 的运行时数据仓库（pattern 签名表 + IPC 方法表），由 qingzhbj 维护。

客户端按被劫持 DLL 的 **SHA-256** 取对应文件，因此文件名为 `<sha256>.toml`，目录即 `channel/component`。

## 目录结构

```
pattern/
  steamclient/<sha256 of steamclient64.dll>.toml
  steamui/    <sha256 of steamui.dll>.toml
ipc/
  steamclient/<sha256 of steamclient64.dll>.toml
```

- `pattern` — 每个 Steam build 的函数地址索引（`rva` 优先，`sig` 字节签名备用）。
- `ipc` — IPC 接口/方法定义。

## 客户端取数 URL

```
https://raw.githubusercontent.com/qingzhbj/OpenSteamtoolData/main/{channel}/{component}/{sha256}.toml
https://cdn.jsdelivr.net/gh/qingzhbj/OpenSteamtoolData@main/{channel}/{component}/{sha256}.toml
```

`{channel}` = `pattern` 或 `ipc`；`{component}` = `steamclient` 或 `steamui`；`{sha256}` 为对应 DLL 文件的 SHA-256。

## Steam 更新后如何维护

1. 对新的 `steamclient64.dll` / `steamui.dll` 计算 SHA-256：
   ```
   sha256sum steamclient64.dll
   sha256sum steamui.dll
   ```
2. 以该 SHA-256 为文件名，补上对应 `pattern/...`、`ipc/...` 的 `<sha256>.toml`（每个条目须含 `rva` 或 `sig`）。
3. 提交并推送到 `main`。

## 当前覆盖的 build

| component | DLL SHA-256 |
| --- | --- |
| steamclient | `ab7eded105e9c88bcd7a45fb34fc52a339ac99142725c53265ae98bf49f4d6b5` |
| steamui | `b14ff6e7b5b28e64c18cbbd71a8e23cdbf0c6cf9fd4b35f5e1cdd792e3c9af21` |
