# 用 CloudFormation 管 AWS 基礎設施（跟著打實戰課）

這是雲育鏈「雲端必備技能｜跟著打」小課 **[用 CloudFormation 管 AWS 基礎設施](https://learn.cxcxc.io/store/aws-cfn-iac)** 的官方範本與指令儲存庫。

- **操作區域**：東京區 `ap-northeast-1`（台北區不支援 CloudShell，建議固定於東京區練習）
- **操作環境**：AWS 主控台 ＋ AWS CloudShell（僅單元四，已預裝 `cfn-lint 1.58.0`）
- **可視化工具**：CloudFormation 內建 **Template studio**（「在範本工作室中開啟」）

---

## 範本清單（`templates/`）

| 檔案 | 對應單元 | 說明 |
|---|---|---|
| [`templates/v1_s3_vpc.yaml`](./templates/v1_s3_vpc.yaml) | 單元一 | 建立 S3（`PhotoBucket`）＋ 獨立 VPC（`AppVPC`、公私子網路、IGW、安全群組），共 10 項資源 |
| [`templates/v1_versioning.yaml`](./templates/v1_versioning.yaml) | 單元二 | 開啟 `PhotoBucket` 版本控制（Change Set 預覽 `Modify` / `Replacement: False`） |
| [`templates/v2_with_role_ec2.yaml`](./templates/v2_with_role_ec2.yaml) | 單元三～五 | 擴充 SSM 動態 AMI、`AppRole`、`AppInstanceProfile`、`WebInstance`（含驗證網頁） |
| [`templates/v2_typo.yaml`](./templates/v2_typo.yaml) | 單元四 | 靜態檢查示範檔（刻意拼錯 `PublicSubnt`，供 `cfn-lint` 攔截 `E1020`） |

---

## 單元四｜CloudShell `cfn-lint` 靜態檢查指令

> ☁ **CloudShell 為雲端環境（非本機）**。東京區已預裝 `cfn-lint 1.58.0`，無需再執行 `pip install --user`。

```bash
# 1. 確認預裝版本
cfn-lint --version

# 2. 先跑異常版本（預期攔截兩筆 E1020：PublicSubnt 不存在）
cfn-lint v2_typo.yaml

# 3. 再跑正確版本（零錯誤、安靜回到提示符號＝通過）
cfn-lint v2_with_role_ec2.yaml
```

---

## 收尾｜完整 4 步安全清理順序（避免持續計費）

1. **刪除 IaC 產生器暫存範本**：進入 IaC 產生器 → 選 `legacy-site-iac` → 點「刪除」
2. **刪除未受管 S3**：進入 Amazon S3 → 清空（若有檔案）並刪除 `legacy-site-demo-*`
3. **清空並刪除受管 S3**：進入 Amazon S3 → **先清空（含歷史版本）** `course-site-photos-*`
4. **刪除整套堆疊**：回到 CloudFormation → 勾選 `course-site-stack` → 點「刪除堆疊」並輸入名稱確認，等待歸零顯示 **`堆疊 (0)`**

---

## 延伸學習
- 雲育鏈官網：<https://www.cxcxc.io/>
- AWS 架構師系統學習課程：<https://www.cxcxc.io/courses/aws-saa/>
