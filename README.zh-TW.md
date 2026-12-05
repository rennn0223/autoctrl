[English](README.md) | 繁體中文

# AutoCtrl

**Automation 2026（自動化展）展示專用**的自然語言 ROS2 小車控制器。

AutoCtrl 在 NVIDIA DGX Spark 上執行，透過 ROS2 與 Zenoh bridge 控制 WHEELTEC 小車。專案獨立於 JenAI，未來也能由 JenAI 透過 `/autoctrl/command` 呼叫。

![AutoCtrl PixPet](assets/pixpet-dachshund.png)

## 產品特色

- 聽懂繁體中文與常用英文的前進、後退、左轉、右轉與停止命令
- 以自然語言唯讀查詢 ROS topics、odom 目前位置、電池電壓與虛實同動誤差
- 內建具官方來源的 ROS 2 教學 RAG，可解釋 QoS、tf2、Domain ID、Zenoh 與 Isaac Sim bridge
- 常見命令使用確定性快速路徑，其他自然語言交由本地 `qwen3.6:35b` 判讀
- 未指定距離或角度時持續移動，直到收到停止命令
- 支援阿克曼轉向、指定距離與指定角度
- Codex 風格繁體中文 CLI 與高保真 PixPet 啟動畫面
- 啟動時自動執行 `/doctor`；小車尚未開啟仍可進入 CLI，並可隨時手動重查
- 輸入 `/` 可用上下鍵選擇 slash 指令，平常可用上下鍵叫回歷史命令
- 支援 `/exit` 發布零速度並安全離開 CLI
- 單按 `Ctrl-C` 發布零速度並安全退出
- 機器人 namespace 預設為 `/small`，可透過 ROS2 parameters 配合其他部署調整
- 以 Skill Registry、允許策略與外部 provider 擴充能力，並可用 `/skills` 檢視
- 透過 ROS2 topic 與 parameters 保留後續整合能力

## 系統角色

```text
自然語言
   ↓
AutoCtrl（DGX Spark + Qwen）
   ↓
ROS2 / Zenoh bridge
   ↓
WHEELTEC 小車
```

LLM 只負責理解命令並產生結構化移動意圖或唯讀狀態查詢；實際速度發布、里程判斷、ROS 資料讀取與停止流程由確定性程式控制。

## Automation 2026 展示狀態

目前展示版的控制功能與 CLI 已鎖定。程式無法解析命令時不會產生運動，退出時會發布零速度。展場操作前仍應先架高車輪或確保周圍淨空，再依序測試停止、前進、後退與轉向。

部署需求、環境設定、小車端準備、一鍵啟動、ROS2 topics、參數調整與測試方式請參閱：

**[Automation 2026 設定與操作手冊](docs/SETUP.md)**

ROS 2 教學問答的範圍、來源與安全邊界見 **[ROS 2 知識 RAG](docs/ROS2_KNOWLEDGE_RAG.md)**；外部能力套件見 **[外部 Skill 擴充](docs/EXTERNAL_SKILLS.md)**。

同一個 `autoctrl` 指令會預先建立 Isaac Sim 虛實通道，將命令同步送往實車與 `/sim` 虛擬車，並以 `/twin` 顯示相對位移與朝向誤差。設定方式請參閱 **[虛實同動模式](docs/DIGITAL_TWIN.md)**。

## 論文與可重現性

Automation 2026 reference artifact：

- [評估重現指南](docs/EVALUATION.md)
- [Guarded Hybrid 設計規格](docs/GUARD_DESIGN.md)
- [完整可重現性與證據限制](docs/REPRODUCIBILITY.md)
- [Isaac Sim 語意到動作整合評估](docs/ISAAC_EVALUATION.md)
- [320 句雙語評估語料](tests/corpus/commands_320.csv)
- [Automation 2026 正式 benchmark CSV、逐句預測與 metadata](artifacts/automation2026-eval-v1)
- [Isaac Sim 60-trial 語意到動作 reference artifact](artifacts/isaac-semantic-60-v1)
- [MacBook 論文工作交接](docs/MACBOOK_HANDOFF.md)

正式 benchmark 只測文字解析，不匯入 ROS、不建立 publisher，也不發布 `/cmd_vel`。

## 授權

Copyright 2026 rennn0223

本專案採用 [Apache License 2.0](LICENSE) 授權。
