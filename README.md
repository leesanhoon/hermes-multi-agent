# Hermes Multi-Agent Profiles

Lead (Claude) + Worker (DeepSeek) profiles với file-based task queue cho multi-agent coordination.

## Quick Start — Trên máy mới

### Cách 1: Restore từ backup (nhanh nhất)

> Yêu cầu: có file `.tar.gz` từ máy cũ (tạo bằng `python hermes-backup/backup-hermes.py`)

```bash
# 1. Cài Hermes
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash

# 2. Clone repo + restore
git clone https://github.com/leesanhoon/hermes-multi-agent.git
cd hermes-multi-agent
python hermes-backup/restore-hermes.py <đường-dẫn-tới-file-backup>.tar.gz

# 3. Kiểm tra
hermes profile list
hermes --profile lead chat -q "What model?" --quiet   # → Claude Sonnet 4
hermes --profile worker chat -q "What model?" --quiet  # → DeepSeek V4 Flash
```

### Cách 2: Setup thủ công (không cần backup)

```bash
# Clone repo
git clone https://github.com/leesanhoon/hermes-multi-agent.git
cd hermes-multi-agent

# Tạo lead profile
hermes profile create lead
hermes --profile lead config set model.default "anthropic/claude-sonnet-4"
hermes --profile lead config set model.provider "openrouter"
hermes --profile lead config set agent.max_turns 120
hermes --profile lead config set agent.reasoning_effort "high"
echo "OPENROUTER_API_KEY=sk-or-..." >> ~/AppData/Local/hermes/profiles/lead/.env

# Tạo worker profile
hermes profile create worker
hermes --profile worker config set model.default "deepseek/deepseek-v4-flash"
hermes --profile worker config set model.provider "openrouter"
hermes --profile worker config set agent.max_turns 40
hermes --profile worker config set agent.reasoning_effort "low"
echo "OPENROUTER_API_KEY=sk-or-..." >> ~/AppData/Local/hermes/profiles/worker/.env

# Copy SOUL.md (tùy chọn - định nghĩa behavior cho từng profile)
cp hermes-backup/lead-SOUL.md ~/AppData/Local/hermes/profiles/lead/SOUL.md
cp hermes-backup/worker-SOUL.md ~/AppData/Local/hermes/profiles/worker/SOUL.md
```

---

## Cấu trúc repo

```
hermes-multi-agent/
├── AGENTS.md                          # Giao thức task queue (lead ↔ worker)
├── hermes-backup/
│   ├── backup-hermes.py               # Script backup (chạy 1 lệnh)
│   ├── restore-hermes.py              # Script restore (chạy 1 lệnh)
│   └── README.md                      # Hướng dẫn backup/restore chi tiết
└── tasks/
    ├── README.md                      # Hướng dẫn task queue
    └── .examples/add-retry/           # Task mẫu
        ├── plan.md                    # [Lead] Kiến trúc
        └── task.md                    # [Lead] Task cho worker
```

## Cách dùng workflow

```bash
# Lead: lên plan + review
lead
# hoặc: hermes --profile lead -s claude-code

# Worker: thực thi task
worker
# hoặc: hermes --profile worker
```

Cả 2 giao tiếp qua thư mục `tasks/<task-id>/`:
| File | Ai viết | Mục đích |
|------|---------|----------|
| `plan.md` | Lead | Kiến trúc & kế hoạch |
| `task.md` | Lead | Task cụ thể cho worker |
| `result.md` | Worker | Kết quả thực thi |
| `review.md` | Lead | APPROVED hoặc ISSUES |
| `blocked.md` | Worker | Bị kẹt, cần hướng dẫn |
| `done.md` | Lead | Hoàn tất ✅ |

## Backup & Restore

Chi tiết: [hermes-backup/README.md](hermes-backup/README.md)
