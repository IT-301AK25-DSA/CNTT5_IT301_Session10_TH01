# Phân tích và thiết kế: soạn tin Zalo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem tin nhắn | Lựa chọn menu `"1"` (chuỗi) | `Tin nhắn: <nội dung>`; nếu chưa có từ nào thì `Tin nhắn: (trống)` | Không có lỗi |
| 2. Gõ một từ | Lựa chọn `"2"`, sau đó là một từ (chuỗi) | Bỏ khoảng trắng hai đầu; từ dài 1 đến 20 ký tự, không chứa khoảng trắng được thêm vào cuối. Ghi `("gõ", từ)` vào ngăn xếp hoàn tác, xóa sạch ngăn xếp làm lại. In `Tin nhắn: <nội dung>` | Từ trống, chỉ có khoảng trắng, có khoảng trắng bên trong hoặc dài hơn 20 ký tự: in `Lỗi: Mỗi lần gõ một từ, 1 đến 20 ký tự`; tin nhắn và hai ngăn xếp không đổi |
| 3. Xóa từ cuối | Lựa chọn `"3"` | Lấy từ cuối ra khỏi tin nhắn, ghi `("xóa", từ)` vào ngăn xếp hoàn tác, xóa sạch ngăn xếp làm lại. In `Đã xóa "<từ>". Tin nhắn: <nội dung>` | Tin nhắn trống: in `Lỗi: Tin nhắn đang trống`; hai ngăn xếp không đổi |
| 4. Hoàn tác | Lựa chọn `"4"` | Lấy thao tác trên đỉnh ngăn xếp hoàn tác, làm ngược lại (gõ thì bỏ từ cuối, xóa thì thêm lại từ vào cuối), chuyển thao tác sang ngăn xếp làm lại. In `Đã hoàn tác (<loại> "<từ>"). Tin nhắn: <nội dung>` | Ngăn xếp hoàn tác rỗng: in `Lỗi: Không có thao tác để hoàn tác` (kể cả khi đã hoàn tác hết về `(trống)`) |
| 5. Làm lại | Lựa chọn `"5"` | Lấy thao tác trên đỉnh ngăn xếp làm lại, làm lại thao tác đó, chuyển nó về ngăn xếp hoàn tác. In `Đã làm lại (<loại> "<từ>"). Tin nhắn: <nội dung>` | Ngăn xếp làm lại rỗng (kể cả sau khi vừa gõ/xóa thao tác mới): in `Lỗi: Không có thao tác để làm lại` |
| 6. Thoát | Lựa chọn `"6"` | In `Đã lưu bản nháp. Tạm biệt!` rồi kết thúc chương trình | Không có lỗi |
| Menu sai | Lựa chọn không phải `"1"` đến `"6"` (chuỗi) | — | In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` rồi in lại menu |

Các bẫy dữ liệu:

- **Bẫy 1 — Hoàn tác một lần xóa:** thao tác `("xóa", từ)` khi hoàn tác sẽ `append` từ trở lại cuối `draft.words`, nên từ quay về đúng vị trí cuối tin nhắn.
- **Bẫy 2 — Thao tác mới sau khi hoàn tác:** `type_word` và `delete_word` đều xóa sạch `redo_stack`, nên lần làm lại kế tiếp báo `Lỗi: Không có thao tác để làm lại`.
- **Bẫy 3 — Hoàn tác hết:** khi mọi thao tác đã chuyển sang ngăn xếp làm lại, `words` rỗng nên `text()` trả `(trống)`; hoàn tác tiếp báo `Lỗi: Không có thao tác để hoàn tác`.
- **Bẫy 4 — `peek` không lấy ra:** `peek` chỉ đọc `_items[-1]`, không sửa list, gọi hai lần liên tiếp vẫn cùng phần tử và `size()` không đổi.
- **Bẫy 5 — Nhập sai:** từ không hợp lệ, xóa khi trống, hoàn tác/làm lại khi ngăn xếp rỗng và lựa chọn menu sai đều chỉ in thông báo lỗi, không làm dừng chương trình.

## 2. Luồng chương trình

```plaintext
Bắt đầu:
    draft = Draft()
    với từng từ trong ("Chào", "anh", "Hùng"):
        type_word(draft, từ)        # tin nhắn ban đầu "Chào anh Hùng", ngăn xếp hoàn tác có 3 thao tác gõ
Lặp:
    show_menu()
    choice = nhập "Chọn chức năng (1-6): " (bỏ khoảng trắng hai đầu)
    Nếu choice == "1": in "Tin nhắn: " + draft.text()
    Nếu choice == "2":
        text = nhập "Từ: "
        thử: type_word(draft, text); in "Tin nhắn: " + draft.text()
        lỗi ValueError: in "Lỗi: " + thông báo lỗi
    Nếu choice == "3":
        thử: từ = delete_word(draft); in 'Đã xóa "<từ>". Tin nhắn: ' + draft.text()
        lỗi ValueError: in "Lỗi: " + thông báo lỗi
    Nếu choice == "4":
        thử: (loại, từ) = undo(draft); in 'Đã hoàn tác (<loại> "<từ>"). Tin nhắn: ' + draft.text()
        lỗi ValueError: in "Lỗi: " + thông báo lỗi
    Nếu choice == "5":
        thử: (loại, từ) = redo(draft); in 'Đã làm lại (<loại> "<từ>"). Tin nhắn: ' + draft.text()
        lỗi ValueError: in "Lỗi: " + thông báo lỗi
    Nếu choice == "6":
        in "Đã lưu bản nháp. Tạm biệt!"
        dừng lặp
    Ngược lại:
        in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6."
```

Luồng nghiệp vụ của các hàm:

- `ArrayStack.push(value)`: `append(value)` vào cuối `_items` (đỉnh).
- `ArrayStack.pop()`: nếu rỗng báo `IndexError("ngăn xếp rỗng")`, ngược lại `pop()` phần tử cuối.
- `ArrayStack.peek()`: nếu rỗng báo `IndexError("ngăn xếp rỗng")`, ngược lại trả `_items[-1]`.
- `type_word(draft, text)`: `word = text.strip()`; kiểm tra `1 <= len(word) <= 20` và không có ký tự khoảng trắng; `append(word)` vào `words`; đẩy `("gõ", word)` vào `undo_stack`; xóa sạch `redo_stack`; trả `word`.
- `delete_word(draft)`: nếu `words` rỗng báo `ValueError("Tin nhắn đang trống")`; ngược lại `pop()` từ cuối, đẩy `("xóa", word)` vào `undo_stack`, xóa sạch `redo_stack`; trả `word`.
- `undo(draft)`: nếu `undo_stack` rỗng báo `ValueError("Không có thao tác để hoàn tác")`; lấy thao tác từ `undo_stack`; nếu là `"gõ"` thì bỏ từ cuối `words`, nếu là `"xóa"` thì thêm lại từ vào cuối `words`; đẩy thao tác sang `redo_stack`; trả thao tác.
- `redo(draft)`: nếu `redo_stack` rỗng báo `ValueError("Không có thao tác để làm lại")`; lấy thao tác từ `redo_stack`; nếu là `"gõ"` thì thêm lại từ vào cuối `words`, nếu là `"xóa"` thì bỏ từ cuối `words`; đẩy thao tác về `undo_stack`; trả thao tác.

## 3. Hai ngăn xếp sau từng thao tác

Ngăn xếp ghi từ **đáy -> đỉnh**; thao tác có dạng `(loại, từ)`.

| Thao tác | Tin nhắn | Ngăn xếp hoàn tác (đáy -> đỉnh) | Ngăn xếp làm lại (đáy -> đỉnh) |
|---|---|---|---|
| Khởi tạo chương trình | `Chào anh Hùng` | `[("gõ", "Chào"), ("gõ", "anh"), ("gõ", "Hùng")]` | `[]` |
| `1` — Xem tin nhắn | `Chào anh Hùng` | `[("gõ", "Chào"), ("gõ", "anh"), ("gõ", "Hùng")]` | `[]` |
| `3` — Xóa từ cuối | `Chào anh` | `[("gõ", "Chào"), ("gõ", "anh"), ("gõ", "Hùng"), ("xóa", "Hùng")]` | `[]` |
| `2` — Gõ `Lan` | `Chào anh Lan` | `[("gõ", "Chào"), ("gõ", "anh"), ("gõ", "Hùng"), ("xóa", "Hùng"), ("gõ", "Lan")]` | `[]` |
| `4` — Hoàn tác | `Chào anh` | `[("gõ", "Chào"), ("gõ", "anh"), ("gõ", "Hùng"), ("xóa", "Hùng")]` | `[("gõ", "Lan")]` |

## 4. Đỉnh ở cuối hay ở đầu list

Đỉnh ngăn xếp nên ở **cuối list** vì các thao tác ngăn xếp chỉ chạm tới một đầu của list:

| Cách đặt đỉnh | `push` | `pop` | Giải thích |
|---|---|---|---|
| Đỉnh ở cuối list | `append(x)` — **O(1)** khấu trừ | `pop()` — **O(1)** | Thêm/lấy phần tử cuối không phải dịch chuyển phần tử nào khác |
| Đỉnh ở đầu list | `insert(0, x)` — **O(n)** | `pop(0)` — **O(n)** | Mỗi lần thêm/lấy phải dịch chuyển toàn bộ `n` phần tử còn lại |

Với đỉnh ở cuối list, `peek()` đọc `_items[-1]` cũng là O(1), còn `is_empty()` và `size()` là O(1). Vì vậy ngăn xếp cài bằng list với đỉnh ở cuối cho các thao tác chính `push`, `pop`, `peek` đều O(1), đáp ứng yêu cầu của đề.
