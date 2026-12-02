# VTC Core

Bộ tiện ích dùng chung: Process, UI, UnbiasedTime, GuideMask, pool nội bộ và một số công cụ Editor.

Từ 2.0.0, EventManager, FSM, WeightedRandomizer, Extensions và Utils nằm ở các package riêng
(xem bảng dưới). Namespace và tên class không đổi.

## Cài đặt

Unity ▸ **Window ▸ Package Manager ▸ + ▸ Add package from git URL**:

```
https://github.com/vtcong2299/VTC_Core-Naba-.git
```

> **Các package phụ thuộc dưới đây được tự cài**, không cần làm gì thêm:
>
> | Package | Dùng cho |
> |---|---|
> | [VTC Singleton](https://github.com/vtcong2299/VTC_Singleton) | `Singleton<T>` cho phần UI |
> | [VTC Extensions](https://github.com/vtcong2299/VTC_Extensions) | Extensions và Utils |
> | [VTC Event](https://github.com/vtcong2299/VTC_Event) | EventManager |
> | [VTC FSM](https://github.com/vtcong2299/VTC_FSM) | Máy trạng thái |
> | [VTC Weighted Randomizer](https://github.com/vtcong2299/VTC_WeightedRandomizer) | Random có trọng số |

### Bắt buộc phải có sẵn trong project

| Thư viện | Vì sao | Cài ở đâu |
|---|---|---|
| **uGUI + TextMeshPro** (`com.unity.ugui`) | `Graphic`, `Image`, `Button`, `TMP_Text` | **tự cài** (khai báo trong `package.json`) |
| **Odin Inspector** | 6 file dùng `Sirenix.OdinInspector` không có `#if` bảo vệ | [Asset Store](https://assetstore.unity.com/packages/tools/utilities/odin-inspector-and-serializer-89041) (trả phí) |
| **DOTween** | 4 file trong `vtcong.ui.runtime` dùng `DG.Tweening` không có `#if` bảo vệ | [Asset Store](https://assetstore.unity.com/packages/tools/animation/dotween-hotween-v2-27676) (bản free đủ dùng) |

Thiếu Odin hoặc DOTween thì package **không biên dịch được**. Hai thư viện này không phải
package UPM nên không khai báo được trong `package.json` — phải tự cài trước.

## Cập nhật

Mỗi lần mở Unity Editor, package kiểm tra tất cả các package `com.vtcong.*` đang cài qua git URL:

- Bản thấp hơn 1.1.0 được tự nâng lên bản mới nhất, không cần thao tác.
- Có bản mới hơn trên GitHub thì hiện hộp thoại: **Cập nhật**, **Để sau** (hỏi lại lần mở sau) hoặc **Bỏ qua bản này**.
- Cài bằng git URL **không gắn tag** (`...git`, không phải `...git#v1.1.0`). URL có tag thì nút
  **Update** của Package Manager chỉ tải lại đúng tag đó. Project đang ghim tag sẽ được bỏ tag khi
  bấm **Cập nhật** trong hộp thoại trên.

Không chạy trong batchmode (CI). Mất mạng thì bỏ qua, không báo lỗi.

## Assembly

| Assembly | Nội dung |
|---|---|
| `vtcong.core.runtime` | Process, UnbiasedTime, GuideMask, pool nội bộ |
| `vtcong.core.editor` | Công cụ Editor: AnimatorHashGenerator, toolbar extender, tiện ích |
| `vtcong.ui.runtime` | UIManager, Quick Engine |
| `vtcong.ui.editor` | Trình vẽ inspector cho UI |

## Dependency được cài tự động thế nào

Unity Package Manager **không** phân giải được git URL khai báo trong trường
`dependencies` của `package.json` — chỉ `manifest.json` của project mới nhận git URL.

Nên mỗi package `com.vtcong.*` khai báo phụ thuộc trong trường riêng `vtcongDependencies`
của `package.json` (tên package, git URL, tên assembly runtime), và kèm một assembly Editor nhỏ
(`*.bootstrap`) chạy lúc editor khởi động. `VtcongDependencyInstaller` trong đó đọc trường này
ở mọi package `com.vtcong.*` đã cài, rồi gọi `Client.AddAndRemove` một lần cho các package còn
thiếu. Phụ thuộc bắc cầu được cài ở lần reload tiếp theo. Assembly bootstrap cố ý không tham
chiếu tới assembly nào khác, để khi đang thiếu phụ thuộc nó vẫn biên dịch được và chạy để sửa.

Package phụ thuộc được coi là đã có nếu nó đã cài qua Package Manager hoặc assembly runtime của
nó đã được nạp, nên nếu bạn để package đó nằm thẳng trong `Assets/` thì nó sẽ không cài trùng.

Muốn khai báo tay thì thêm vào `Packages/manifest.json`:

```json
{
  "dependencies": {
    "com.vtcong.singleton": "https://github.com/vtcong2299/VTC_Singleton.git",
    "com.vtcong.extensions": "https://github.com/vtcong2299/VTC_Extensions.git",
    "com.vtcong.event": "https://github.com/vtcong2299/VTC_Event.git",
    "com.vtcong.fsm": "https://github.com/vtcong2299/VTC_FSM.git",
    "com.vtcong.weightedrandomizer": "https://github.com/vtcong2299/VTC_WeightedRandomizer.git",
    "com.vtcong.core": "https://github.com/vtcong2299/VTC_Core-Naba-.git"
  }
}
```
