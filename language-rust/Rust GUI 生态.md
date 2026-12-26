# Rust GUI 生态

## WebView 混合方案

> 代表：**Tauri、Dioxus Desktop、wry**

- `Tauri（Tauri 2）`：Rust 后端 + Web 前端（HTML/CSS/JS）。前端也可用 Rust 写，支持 `Yew、Leptos、Sycamore、Dioxus`。系统 WebView。<https://tauri.app/>
- `Dioxus`：React 风格组件
- `Native Shell`：简称 NSH
- `Leptos`

## 纯 Rust 自绘方案

> 代表：**egui、Iced、GPUI、Freya、Floem、Cushy**

- `egui / eframe`：立即模式，纯 Rust，自绘
- `Iced`
- `GPUI`：Zed 自研 GPU 渲染框架
- `Freya / Floem / Cushy / Xilem`

## 原生系统控件绑定

> 代表：**gtk-rs、Relm4、WinUI/Windows 绑定、macOS AppKit 绑定**

- `GTK4 / gtk-rs`：Linux 桌面
- `Relm4`

## 嵌入式与工业 UI

> 代表：**Slint、Qt、LVGL 绑定、egui 嵌入式后端**

- `Slint`

## 其他 UI 方案
