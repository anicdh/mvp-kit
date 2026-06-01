# mvp-kit — Quick Reference (MVP Lite Mode)

## Build Loop (no fixed sprints)

```
KICKOFF (once)
  /office-hours         → Chốt scope: users, problem, vài feature chính (timebox)
  design                → CHỈ khi có UI đáng kể (bỏ qua nếu backend/API)
  /plan-eng-review      → Chốt kiến trúc 1 lần (không lặp mỗi vòng)

BUILD LOOP (lặp nhanh)
  agile/BACKLOG.md      → Ghi việc cần làm, ưu tiên "now / next"
  Code thẳng (solo)     → Trên main hoặc 1 nhánh feature đơn giản
  /review               → Code review khi cần
  /qa                   → Browser test khi cần
  /ship                 → Test + push
  Sửa theo feedback     → quay lại đầu loop
```

> Cắt khỏi luồng bắt buộc: 1-tuần/2-tuần sprint, /plan-ceo-review, /product-owner-review,
> /retro + VELOCITY, Standard/Hero Mode. Vẫn gọi tay được khi dự án lớn lên.

## File Ownership (solo)

```
CLAUDE.md              → Bạn (sửa trực tiếp ở lite mode)
agile/BACKLOG.md       → Bạn — "now / next"
agile/sprints/current.md → Bạn — trạng thái việc đang làm
ARCHITECTURE.md        → Bạn (cập nhật khi kiến trúc đổi)
Source code            → Code thẳng; chỉ tách nhánh khi thực sự cần
```

## Task Anatomy (lite — Epic → Task)

```markdown
### TASK-XXX: [title] ⬜
- **Accept when:**
  - [ ] [criterion 1]
  - [ ] [criterion 2]
- **Note:** [cách tiếp cận / phụ thuộc, nếu có]
```

> Lite: không cần `[N pts]` hay `Branch: feat/...`. Code thẳng; chỉ tách nhánh khi thực sự cần.

## gStack Commands Cheat Sheet

> Danh mục lệnh gStack có sẵn. Ở **lite mode**, các lệnh đánh dấu `(full)` KHÔNG thuộc luồng mặc định
> — chỉ gọi tay khi bật lại full mvp-kit.

```
KICKOFF:      /office-hours  /plan-eng-review
DEVELOPING:   /review  /ship  /qa  /qa-only  /careful
REVIEWING:    /design-review  /design-consultation  /cso
DEPLOYING:    /land-and-deploy  /canary  /setup-deploy
MAINTAINING:  /benchmark  /investigate  /document-release
BROWSING:     /browse
UPGRADING:    /gstack-upgrade
(full):       /plan-ceo-review  /product-owner-review  /plan-sprint  /retro  /autoplan
PROTECTING:   /freeze  /guard  /unfreeze
```
