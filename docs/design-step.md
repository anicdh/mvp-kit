# Bước Design — hướng dẫn dùng Claude Design (MVP Lite)

> Dùng khi feature có **UI đáng kể** và bạn muốn NHÌN tổng quan sản phẩm trước khi code.
> Backend/API hoặc UI tầm thường → bỏ qua bước này, code thẳng.
>
> Công cụ: [Claude Design](https://www.anthropic.com/news/claude-design-anthropic-labs) (prompt-to-prototype, Anthropic Labs).
> Cần gói Claude Pro / Max / Team / Enterprise. Vào: **claude.ai/design**.
> (Enterprise: admin phải bật trong Organization settings trước.)

Luồng tổng quát: **setup design system 1 lần → prompt từng màn hình → refine → handoff sang Claude Code để build.**

---

## Bước 0 — Trước khi bắt đầu

- Đã chạy `/office-hours` xong, có `docs/PRD.md` (mô tả users + features).
- Mở **claude.ai/design**, tạo design mới → nó hiện màn hình **"Set up your design system"**.

---

## Bước 1 — Set up design system (làm 1 lần cho cả dự án)

Đây là bước dạy Claude Design "thương hiệu" của bạn (màu, font, component). Map vào mvp-kit:

**① Company name and blurb** — dán mô tả ngắn. Copy mẫu này rồi thay `[...]`:

```
[Tên dự án]: [1 câu sản phẩm làm gì + cho ai].
Web app React + Shadcn/ui + TailwindCSS. Giao diện gọn, hiện đại, mobile-first.
```

**② Link code** — đây là chỗ để Claude bắt đúng Shadcn + Tailwind của bạn. Hai cách:

- **Link code from your computer** → kéo thả folder **`frontend/`** (KHÔNG cần cả repo — màn hình ghi rõ "attach a frontend-focused subfolder" cho codebase lớn). Nó chỉ copy file chọn lọc, không upload toàn bộ.
- Hoặc **Link code on GitHub** → dán URL repo nếu đã push.

**③ Upload a .fig** — bỏ qua (mvp-kit không dùng Figma). Có file Figma thì thả vào (parse trong browser, không upload).

**④ Add fonts, logos and assets** — thả logo/font nếu có brand riêng; không có thì bỏ qua.

**⑤ Any other notes** — dán các UX rule bắt buộc của mvp-kit để prototype tôn trọng. **Copy nguyên block này:**

```
Tuân thủ các Mandatory Patterns (từ docs/ux-guide.md):
1. Mọi mutation (create/update/delete) → toast thành công + toast lỗi (message dễ đọc, không phải raw error).
2. Action bar luôn dùng khoảng cách: flex gap-2 flex-wrap — nút không dính/đè nhau, wrap trên mobile.
   Nút destructive (Delete) tách riêng khỏi nhóm nút an toàn.
3. Loading = skeleton theo từng section, KHÔNG dùng spinner full màn. Nút đang submit: spinner trong nút + disable.
4. List/table rỗng = empty state có icon + message + nút CTA, không để trống trơn.
5. Table luôn bọc overflow-x-auto trên mobile; ẩn bớt cột phụ ở màn nhỏ (hidden sm:table-cell).
Page padding nhất quán p-4 sm:p-6 lg:p-8. Card grid: grid gap-4 sm:grid-cols-2 lg:grid-cols-3.
Icon dùng lucide-react. Mọi element tương tác dùng Shadcn, không viết raw HTML.
```

→ Bấm tạo design system. Từ giờ mọi prototype tự áp màu/typography/component của bạn.

---

## Bước 2 — Prompt từng màn hình

Vào cuộc hội thoại design, mô tả màn hình cần thiết kế. Nếu muốn bám sát spec, **upload `docs/PRD.md`** (hỗ trợ DOCX/PPTX/XLSX; PRD markdown thì copy nội dung vào prompt).

**Copy mẫu prompt cho 1 màn hình** rồi thay `[...]`:

```
Thiết kế màn hình [tên màn hình, vd "Danh sách đơn hàng"] cho [tên dự án].

Người dùng: [ai dùng màn này].
Mục tiêu: [họ cần làm gì ở đây].

Nội dung chính:
- [thành phần 1, vd: bảng đơn hàng có cột: mã, khách, trạng thái, tổng tiền, ngày tạo, actions]
- [thành phần 2, vd: thanh filter theo trạng thái + ô search]
- [thành phần 3, vd: nút "Tạo đơn" mở dialog]

States cần có: loading (skeleton), empty (chưa có đơn → CTA tạo mới), error.
Responsive: mobile bọc bảng scroll ngang, ẩn cột phụ.
Dùng đúng design system đã set (Shadcn + Tailwind + các Mandatory Patterns).
```

Mẹo: mỗi màn hình một prompt; làm xong màn này rồi sang màn khác trong cùng design để giữ nhất quán.

---

## Bước 3 — Refine

- **Comment inline** vào element cần sửa.
- **Sửa text trực tiếp** trên prototype.
- Dùng **slider/núm chỉnh** (Claude tự tạo) để tinh chỉnh spacing/màu/layout live.
- Bảo Claude **"apply thay đổi này ra toàn bộ design"** để đồng bộ.

Đây là lúc bạn duyệt UX, thử luồng bấm, lấy feedback — TRƯỚC khi viết code.

---

## Bước 4 — Handoff sang Claude Code để build

Khi ưng prototype: Claude Design đóng gói **handoff bundle**. Mang sang session Claude Code của mvp-kit và build thật. **Copy mẫu:**

```
Đây là handoff bundle từ Claude Design cho màn hình [tên].
Build thành code thật trong mvp-kit theo đúng convention:
- Component: feature-based ở frontend/src/features/[tên]/
- Dùng Shadcn ở components/ui, KHÔNG viết raw HTML
- Server state qua React Query, mutation kèm toast + invalidateQueries (xem docs/ux-guide.md Mandatory Patterns)
- Tuân thủ .claude/skills/frontend-ui/SKILL.md
Bám sát layout/spacing/states trong design, đừng tự chế thêm ngoài scope.
```

→ Sau đó vào **vòng lặp lite**: BACKLOG → build → ship → sửa.

---

## Tóm tắt 1 dòng

setup design system (kéo `frontend/` + dán notes) → prompt từng màn (upload PRD nếu cần) → refine bằng comment/slider → handoff bundle → build trong Claude Code.
