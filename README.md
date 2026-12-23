# Humanizer Pro Skills (`humanizer-pro` & `humanize-vietnamese-pro`)

Bộ **2 Agent Skills** chuẩn hóa giúp biên tập và khử dấu hiệu văn AI / văn dịch máy cho **tiếng Anh** và **tiếng Việt** mà không làm sai lệch sự thật, trích dẫn, công thức LaTeX, mã nguồn hay giọng văn gốc của người viết.

*A pair of prompt-engineered agent skills for removing AI-writing tells and translationese from **English** and **Vietnamese** prose—built on a 3-pass Adversarial Self-Refine workflow, syntax/burstiness diversity, zero-expansion word-count control, Unicode artifact hygiene, and an optional 0–100 AI-ness audit scorecard.*

---

## Tổng quan & Nguồn nền tảng

Thay vì chỉ thay từ đồng nghĩa hay liệt kê một vài từ cấm, hai skill này kết hợp:
- **Triết lý tôn trọng giọng văn & bảo vệ dữ kiện** từ [`blader/humanizer`](https://github.com/blader/humanizer) (v5.0.0, MIT).
- **Biến thiên cú pháp, kiểm soát burstiness & khóa số từ (Zero-Expansion)** tham khảo từ [`Turnitout-Humanizer`](https://github.com/AhmadHassan-BTed/Turnitout-Humanizer).
- **Dữ liệu nghiên cứu NLP & ngôn ngữ học uy tín:**
  - *Kobak et al. (2025), Science Advances* — cụm đồng xuất hiện của từ tạo giọng (*co-occurrence clusters*) và vùng nóng diễn giải (*Mở bài / Thảo luận / Kết luận*).
  - *ACL / EMNLP (2025–2026)* — tính phẳng của cây diễn ngôn (*discourse tree flatness*) và liên kết quá tường minh (*over-explicit cohesion*).
  - *Wikipedia: Signs of AI writing (`WP:AISIGNS`)* — mẫu *False Ranges*, *Rule of Three*, *Negative Parallelism* và dịch chuyển dấu câu.
  - *ViDetect (`arXiv:2405.03206`), VietBinoculars (`arXiv:2509.26189`), VietAIDetector & VLSP* — đặc trưng phát hiện văn AI tiếng Việt.
  - *Madaan et al., Self-Refine* — kỹ thuật kiểm chứng phản biện (*Adversarial Verification*) để phá thiên kiến tự khen (*self-bias*) của LLM.
  - Ngôn ngữ học hậu biên tập dịch máy Anh–Việt — **Bộ tứ dịch máy**: `một cách`, `việc`, `được/bị`, danh từ hóa `sự/quá trình/tính` + `tiến hành/thực hiện`.

---

## Cấu trúc thư mục

```text
humanizer-pro-skills/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    ├── humanizer-pro/                 # Skill tiếng Anh (v1.0.0)
    │   ├── SKILL.md                   # Quy trình lõi, khóa bảo vệ, ma trận chế độ (~7 KB)
    │   └── references/
    │       └── patterns.md            # 29 mẫu AI-isms, bảng biến thiên cú pháp & thang điểm 0–100
    └── humanize-vietnamese-pro/       # Skill tiếng Việt (v1.0.0)
        ├── SKILL.md                   # Quy trình lõi tiếng Việt, xưng hô, 4 văn phong (~10 KB)
        └── references/
            └── patterns.md            # 29 mẫu AI & dịch máy tiếng Việt, thang điểm 0–100
```

> Thiết kế mô-đun (*Progressive Disclosure*): `SKILL.md` giữ gọn sắc để LLM tuân thủ cao và tiết kiệm token; `references/patterns.md` chỉ được nạp khi biên tập sâu (`deep`), `zero-expansion`, `học thuật`, hoặc `audit`.

---

## Kiến trúc 3 bước: Adversarial Self-Refine

```mermaid
flowchart TD
    In["Bản nháp + (tùy chọn) Bài mẫu / Chế độ / Protected Terms"] --> P1
    subgraph Core["SKILL.md"]
        P1["Bước 1: Private Audit<br/>- Xác định người đọc, giọng văn, xưng hô<br/>- Khóa Quotes, Số liệu, LaTeX, Code, Protected Terms<br/>- Soi vùng nóng diễn giải & cụm đồng xuất hiện"]
        P2["Bước 2: 3-Layer Rewrite<br/>- Lớp 1: Xóa sáo ngữ / Bộ tứ dịch máy (VN) / Hán-Việt lệch<br/>- Lớp 2: Biến thiên cú pháp (6 phép biến đổi) + Burstiness + Giảm từ nối lộ<br/>- Lớp 3: Dọn Unicode ẩn & định dạng trang trí"]
        P3["Bước 3: Adversarial Verification<br/>- Phá self-bias: giả định bản nháp vẫn còn dấu AI<br/>- Kiểm tra 0 sai lệch sự thật, nguyên vẹn khóa bảo vệ & số từ"]
    end
    Ref["references/patterns.md<br/>(29 mẫu + Bảng cú pháp + Thang điểm 0–100)"] -. nạp khi cần .-> P1
    Ref -. nạp khi cần .-> P2
    P1 --> P2 --> P3 --> Out{"Chế độ đầu ra?"}
    Out -->|Mặc định: clean| Clean["Chỉ xuất văn bản sạch sẵn sàng copy-paste"]
    Out -->|audit / review / chấm điểm| Report["Văn bản sạch + Điểm AI-ness 0–100<br/>+ Lỗi đã sửa + Gợi ý chèn chất liệu sống"]
```

---

## Điểm nổi bật của từng skill

### 1. `humanizer-pro` (Tiếng Anh)
- **Khóa bảo vệ ưu tiên tuyệt đối:** Chép nguyên văn trích dẫn trực tiếp, giữ nguyên số liệu, trích dẫn học thuật (APA/Harvard/IEEE/`\cite{}`), code block, YAML, URL, công thức LaTeX (`$...$`, `$$...$$`), và danh sách `Protected Terms`.
- **Dọn ký tự ẩn Unicode (thuần chỉ dẫn, không cần cài Python):**
  - **Xóa bỏ:** `U+200B`–`U+200F`, `U+FEFF`, `U+00AD`, `U+2060`.
  - **Thay bằng dấu cách thường (` `):** `U+202F` (narrow no-break space) và `U+00A0` (NBSP) để tránh dính chữ.
- **29 mẫu dấu hiệu AI (nhóm A–G):** Bao gồm 26 mẫu chuẩn từ `blader/humanizer` v5.0.0 cộng 3 mẫu bổ sung từ nghiên cứu:
  - **#27 False Ranges** (*"From solo freelancers to global enterprises..."*)
  - **#28 Sandwich Structure & Artificial Both-Sidesism**
  - **#29 Over-Explicit Cohesion & Flat Punctuation**
- **6 phép biến đổi cú pháp & Burstiness:** Clause Split, Sentence Fusion, Voice Inversion, Topicalization, Information Reordering, Nominalization/Verbalization.

### 2. `humanize-vietnamese-pro` (Tiếng Việt)
Bao gồm toàn bộ kiến trúc của `humanizer-pro`, đồng thời tối ưu chuyên sâu cho đặc trưng tiếng Việt:
- **Bảo toàn xưng hô & vùng miền:** Giữ nguyên cặp xưng hô sẵn có (*tôi/bạn, mình/bạn, em/anh-chị, chúng tôi/quý khách*); mặc định tiếng Việt phổ thông tự nhiên, trung tính.
- **Bộ tứ dịch máy Anh–Việt (nhóm B, #10):**

| Lỗi dịch máy / AI | Nguyên nhân từ tiếng Anh | Ví dụ lỗi | Sửa tự nhiên |
|---|---|---|---|
| `một cách + tính từ` | Dịch trạng từ đuôi `-ly` | Hoàn thành dự án *một cách xuất sắc* | Hoàn thành xuất sắc dự án |
| `việc + động từ` | Danh hóa mệnh đề (`The ...ing`) | *Việc* áp dụng công nghệ giúp tăng năng suất | Áp dụng công nghệ giúp tăng năng suất |
| `được / bị` vô tri | Dịch cứng bị động `be + V3` | Cuốn sách này *được* viết bởi tác giả X | Tác giả X viết cuốn sách này |
| Danh từ hóa `sự / quá trình / tính` + `tiến hành / thực hiện` | Dịch hậu tố `-tion / -ment / -ity` | *Tiến hành sự đánh giá* về *quá trình phát triển* | Đánh giá dự án phát triển ra sao |

- **Lược đại từ tự nhiên & cân bằng Hán-Việt / Thuần Việt (#29):** Giảm lặp đại từ giả (*nó, họ, bạn, điều này*), tiết chế từ Hán-Việt sách vở trong văn đời thường.
- **4 chế độ văn phong tiếng Việt:**
  - `công sở / email` — đi thẳng vào quyết định/yêu cầu ở câu đầu, bỏ sáo ngữ hành chính.
  - `báo chí / blog` — động từ chủ động, chi tiết cụ thể, phá mở bài *"Trong bối cảnh hiện nay..."*.
  - `mạng xã hội` — giọng tự nhiên (Facebook/Threads/LinkedIn), bỏ gạch đầu dòng sáo rỗng và câu chốt đạo lý.
  - `học thuật` — đảo chiều lập luận (không chỉ thay từ đồng nghĩa), tập trung vùng nóng (*Mở đầu, Tổng quan, Bàn luận*), bảo toàn tuyệt đối thuật ngữ và trích dẫn.

---

## Ma trận chế độ (Mode Matrix)

| Trục | Tùy chọn | Hành vi |
|---|---|---|
| **Cường độ** | `light` | Kỹ thuật, pháp lý, hành chính — ít xê dịch nhất |
| | `balanced` *(mặc định)* | Gọt sáo ngữ, phá nhịp đều, giữ mạch đoạn gốc |
| | `deep` | Biên tập sâu, phá cấu trúc bánh kẹp, đảo lập luận |
| **Độ dài** | `natural` *(mặc định)* | Không ép số chữ |
| | `zero-expansion` | Khóa số từ **±5% hoặc 1:1** (tắt chêm từ nối, mệnh đề giải thích, câu chuyển đoạn) |
| **Đầu ra** | `clean` *(mặc định)* | Chỉ xuất văn bản sạch, sẵn sàng copy-paste |
| | `audit` | Kèm **Điểm AI-ness 0–100 (Trước → Sau)** + danh sách lỗi đã sửa + **1–2 gợi ý chèn chất liệu sống** (không tự bịa) |

---

## Thang điểm AI-ness (0–100, chế độ `audit`)

Điểm càng thấp càng tự nhiên. Tổng 5 tiêu chí (mỗi tiêu chí 0–20 điểm):
1. **Dẫn dắt & Sáo ngữ** (*Staging & Rhetorical Clichés*) — 0–20
2. **Nhịp điệu, Burstiness & Cấu trúc** (*Rhythm, Burstiness & Syntax*) — 0–20
3. **Thổi phồng & Dịch máy / Đồng xuất hiện từ AI** — 0–20
4. **Định dạng & Tàn dư chatbot / Unicode ẩn** — 0–20
5. **Giọng văn, Xưng hô & Đối tượng đọc** — 0–20

**Phân loại:** `0–15` Tự nhiên như người viết · `16–35` Nhẹ dấu AI · `36–65` Rõ dấu AI · `66–100` Đậm đặc văn AI.

---

## Cài đặt & Sử dụng

### Cài đặt nhanh
Sao chép một hoặc cả hai thư mục trong `skills/` vào thư mục skills của công cụ bạn dùng:
- **Antigravity / Codex / dùng chung:** `~/.agents/skills/` (Windows: `C:\Users\<Ten>\.agents\skills\`)
- **Claude Code:** `~/.claude/skills/`
- **Cursor:** `.cursor/skills/` hoặc thư mục skills cấu hình sẵn

```bash
git clone https://github.com/<your-username>/humanizer-pro-skills.git
cp -r humanizer-pro-skills/skills/humanizer-pro ~/.agents/skills/
cp -r humanizer-pro-skills/skills/humanize-vietnamese-pro ~/.agents/skills/
```

**Windows PowerShell:**
```powershell
git clone https://github.com/<your-username>/humanizer-pro-skills.git
Copy-Item -Recurse "humanizer-pro-skills\skills\humanizer-pro" "$env:USERPROFILE\.agents\skills\"
Copy-Item -Recurse "humanizer-pro-skills\skills\humanize-vietnamese-pro" "$env:USERPROFILE\.agents\skills\"
```

### Ví dụ prompt sử dụng
- **Chế độ mặc định (`clean`):**
  > Dùng `humanize-vietnamese-pro` viết lại đoạn này cho tự nhiên: [dán văn bản]
- **Chấm điểm & giải thích (`audit`):**
  > Dùng `humanize-vietnamese-pro` ở chế độ `audit`, văn phong `công sở / email`: [dán email]
- **Khóa số từ cho luận văn / bài nộp (`zero-expansion` + `học thuật`):**
  > Dùng `humanizer-pro` mode `zero-expansion`, intensity `light`, Protected Terms: `Transformer, BLEU, PhoGPT`: [paste paragraph]

---

## Giấy phép & Ghi công

Phát hành theo giấy phép **MIT** (xem [LICENSE](LICENSE)).

**Tham khảo & ghi công:**
- [`blader/humanizer`](https://github.com/blader/humanizer) (v5.0.0, MIT License)
- [`Turnitout-Humanizer`](https://github.com/AhmadHassan-BTed/Turnitout-Humanizer)
- Kobak et al. (2025), *"Delving into LLM-assisted writing in biomedical publications through excess vocabulary"*, *Science Advances*
- *ViDetect* (`arXiv:2405.03206`), *VietBinoculars* (`arXiv:2509.26189`), *VietAIDetector* & VLSP
- Wikipedia: *Signs of AI writing* (`WP:AISIGNS`)
- Madaan et al., *Self-Refine*
