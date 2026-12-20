# ReflexVocab v3 — Quy chuẩn Schema Từ vựng Cambridge (`schemaVersion: "3.2"`)

Tài liệu này mô tả cấu trúc dữ liệu chuẩn dùng chung cho toàn bộ ứng dụng **ReflexVocab v3** (nguồn sự thật duy nhất tại [cambridgeSchema.js](file:///d:/PHAT/ANTIGRAVITY/Game/src_v3/js/core/cambridgeSchema.js)).

---

## 1. Cấu trúc cây dữ liệu & Tách tiến độ SRS

`localStorage` (`reflexvocab_v3_data`) lưu tách biệt **nội dung tĩnh của từ** khỏi **tiến độ học SRS**:

```json
{
  "version": 3,
  "schemaVersion": "3.2",
  "collections": [
    { "id": "col_dest_c1c2", "name": "Destination C1 & C2", "order": 1, "description": "..." }
  ],
  "units": [
    { "id": "unit_dest_c1c2_2", "collectionId": "col_dest_c1c2", "number": 2, "title": "Thinking and learning", "order": 2 }
  ],
  "cards": [ /* Nội dung tĩnh chuẩn Cambridge, liên kết qua unitId */ ],
  "progressByCardId": {
    "c_assess_v": {
      "interval": 3, "ease": 2.62, "reps": 2, "lapses": 0, "dueAt": 0,
      "fastStreak": 1, "avgMs": 3100, "lastMs": 2800,
      "slowCount": 0, "shakyCount": 0, "wrongCount": 0, "history": []
    }
  },
  "scope": { "mode": "collection", "collectionId": "col_dest_c1c2", "unitIds": [] },
  "matchBest": {},
  "settings": {}
}
```

- Thứ tự bài học sắp xếp tự nhiên theo `order` / `number` (`Unit 2` luôn đứng trước `Unit 10`).
- **Không** trộn thông tin Unit vào trường loại kiến thức (`kind`).

---

## 2. Schema 1 thẻ chuẩn Cambridge (Gốc Anh – Anh / UK)

| Trường | Bắt buộc | Kiểu / Enum | Mục đích |
|---|:---:|---|---|
| `term` | Có | `string` | Từ/cụm chuẩn **UK**, sạch ký hiệu (không `sb/sth`, `(v)`, ngoặc). |
| `aliases` | Không | `string[]` | Biến thể chấp nhận khi chấm gõ (vd chính tả **US**: `["analyze"]`). |
| `tts` | Không | `string` | Chuỗi phát âm sạch cho Web Speech API (mặc định suy từ `term`). |
| `pos` | Nên có | Enum `pos` | Từ loại (`noun`, `verb`, `adj`, `adv`, `prep`, `conj`, `pron`, `det`, `phr_v`, `idiom`, `phrase`). |
| `kind` | Nên có | Enum `kind` | Loại kiến thức (`topic_vocab`, `phrasal_verb`, `collocation`, `word_pattern`, `idiom`, `word_formation`, `phrase`). |
| `grammar` | Không | Enum `grammar[]` | Ký hiệu ngữ pháp Cambridge (`[C]`, `[U]`, `[S]`, `[P]`, `[T]`, `[I]`, `[L]`, `[before noun]`, `[after verb]`, `[not gradable]`). |
| `cefr` | Không | Enum `cefr` | `A1`, `A2`, `B1`, `B2`, `C1`, `C2`. |
| `register` | Không | Enum `register` | `neutral`, `formal`, `informal`, `academic`, `literary`, `slang`, `technical`, `humorous`. |
| `ipa` | Không | `{ uk, us }` | Phiên âm IPA chuẩn Cambridge Anh–Anh và Anh–Mỹ. |
| `enDef` | Không | `string` | Định nghĩa tiếng Anh ngắn gọn kiểu Cambridge. |
| `vi` | Có | `string` | Nghĩa tiếng Việt ngắn (khuyến nghị ≤ 45 ký tự) cho gõ nhanh. |
| `viHint` | Không | `string` | Gợi ý phân biệt từ đồng nghĩa chiều Việt → Anh (không lộ đáp án). |
| `nuance` | Không | `string` | Ranh giới nghĩa với các từ dễ nhầm. |
| `pattern` | Không | `{ prompt, answer, aliases? } \| null` | Dành cho **Pattern / Giới từ Blitz** (`prompt` phải chứa `___`). |
| `wordFamily` | Không | `{ word, pos }[]` | Gia đình từ phái sinh (rỗng `[]` với idiom). |
| `cloze` | Không | `{ sentence, base?, answer, aliases? } \| null` | Dành cho **Word Formation / Cloze Blitz** (`sentence` phải chứa `___`). |
| `collocations` | Không | `string[]` | Cụm từ đi kèm tự nhiên. |
| `confusables` | Không | `string[]` | Từ dễ nhầm để nâng cấp thuật toán **Smart Distractors**. |
| `tier` | Không | Enum `tier` | `red` (Mới), `yellow` (Học sâu — mặc định), `green` (Chắc). |

---

## 3. Chốt chặn Dry-Run khi Import JSON

- **Error (chặn lưu):** lỗi cú pháp JSON; thiếu `term` hoặc `vi`; trùng cặp `term + pos` trong cùng file; sai enum (`pos`, `kind`, `cefr`, `register`, `tier`, `grammar`); `pattern` hoặc `cloze` thiếu `___` hay thiếu `answer`.
- **Warning (cảnh báo nhẹ, vẫn cho lưu):** `term`/`tts` dính `sb/sth`, `(v)`, ngoặc; `vi` dài > 45 ký tự; thiếu `ipa.uk` hoặc `cloze` (khi không phải idiom); có `confusables` nhưng thiếu `viHint`/`nuance`.
- **Xử lý trùng thẻ trong Unit đích:**
  1. `skip` — Bỏ qua.
  2. `update-keep-srs` — Cập nhật nội dung từ mới nhưng giữ nguyên 100% tiến độ SRS (`progressByCardId`).
  3. `duplicate` — Tạo bản sao mới.

---

## 4. Gói JSON nhập chuẩn (Từ Gemini Web)

```json
{
  "schemaVersion": "3.2",
  "collection": { "name": "Destination C1 & C2" },
  "unit": { "number": 2, "title": "Thinking and learning" },
  "cards": [ ]
}
```

Nút **"Copy prompt chuẩn Gemini Web"** và **"Xem / Tải JSON mẫu"** ngay trong tab **Kho từ → Nhập JSON / AI** được sinh trực tiếp từ hằng số trong `cambridgeSchema.js`, đảm bảo không bao giờ lệch schema.
