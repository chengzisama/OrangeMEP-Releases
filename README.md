# Orange MEP 安装包

本仓库仅用于发布 **Orange MEP** 的安装包和更新说明，不包含源码，源码仓库保持私有。

## 下载

前往 [Releases](../../releases/latest) 下载最新版本。

| 安装包 | 适用版本 |
|---|---|
| `OrangeMep-<版本>-Revit2024.zip` | Revit 2024 |
| `OrangeMep-<版本>-Revit2025.zip` | Revit 2025 |
| `OrangeMep-<版本>.zip` | Revit 2024 + 2025 合并包 |

不确定 Revit 版本时，可直接下载合并包。

## 安装

1. 关闭 Revit。
2. 解压下载的 zip。
3. 将 `OrangeMep.addin` 和 `OrangeMep` 文件夹一起复制到：
   - Revit 2024：`%AppData%\Autodesk\Revit\Addins\2024\`
   - Revit 2025：`%AppData%\Autodesk\Revit\Addins\2025\`
4. 启动 Revit，在 `Orange MEP` 页签中使用。

> 不要只复制 `OrangeMep.addin`，必须同时保留同目录下的 `OrangeMep` 文件夹，否则 Revit 找不到程序集。

## 合并包安装

解压合并包后，将 `2024`、`2025` 两个文件夹复制到：

```text
%AppData%\Autodesk\Revit\Addins\
```

保留年份目录结构，重启 Revit 即可。

## 卸载

删除对应年份目录下的：

```text
OrangeMep.addin
OrangeMep\
```

## 系统要求

- Revit 2024：.NET Framework 4.8
- Revit 2025：.NET 8（Revit 2025 自带运行时）

## 当前版本

`0.1.0`
