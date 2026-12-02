# Changelog

Tất cả thay đổi đáng chú ý của VTC Core được ghi ở đây.
Định dạng theo [Keep a Changelog](https://keepachangelog.com/vi/1.1.0/),
đánh số theo [Semantic Versioning](https://semver.org/lang/vi/).

## [4.0.0] - 2026-12-02

### Removed
- Thư mục `_Orther`. `BigNumberExtension`, `BotPoint`, `SC_FPSCounter` chuyển sang VTC Extensions,
  `ReplaceTMPFont` chuyển sang VTC UI (GUID giữ nguyên).
- `CameraFoward`. Dùng `Vtcong.Extensions.CameraForward` trong VTC Extensions.

## [3.0.0] - 2026-12-02

### Changed
- Tách phần UI (`vtcong.ui.runtime`, `vtcong.ui.editor`) và GuideMask ra package VTC UI. Tên
  assembly, namespace, tên class và GUID của script giữ nguyên. VTC UI được tự cài khi cập nhật Core.
- Core không còn cần DOTween.

### Fixed
- Bộ tự cập nhật lấy git URL từ chính package đã cài thay cho danh sách ghi cứng, nên nhận ra mọi
  package `com.vtcong.*` cài qua GitHub, kể cả package mới như VTC UI.

## [2.0.0] - 2026-12-02

### Changed
- Tách EventManager, FSM, WeightedRandomizer, Extensions và Utils ra các package riêng: VTC Event,
  VTC FSM, VTC Weighted Randomizer, VTC Extensions. Namespace, tên class và GUID của script giữ
  nguyên. Bốn package này được tự cài khi cập nhật Core.
- Assembly `vtcong.core.runtime` không còn chứa các module trên. Assembly definition nào đang tham
  chiếu `vtcong.core.runtime` để dùng chúng phải thêm `vtcong.extensions.runtime`,
  `vtcong.event.runtime`, `vtcong.fsm.runtime` hoặc `vtcong.weightedrandomizer.runtime`.

### Added
- `VtcongDependencyInstaller` trong Bootstrap: mỗi lần mở Editor đọc trường `vtcongDependencies`
  trong `package.json` của mọi package `com.vtcong.*` đã cài và tự cài package phụ thuộc còn thiếu
  qua git URL. Bỏ qua package đã nằm sẵn trong `Assets/`.
- Bộ tự cập nhật biết thêm VTC Extensions, VTC Event, VTC FSM và VTC Weighted Randomizer.

### Removed
- `CoreDependencyInstaller`, thay bằng `VtcongDependencyInstaller`.

## [1.1.1] - 2026-10-26

### Fixed
- Bộ tự cập nhật nâng bản cũ bằng git URL không gắn tag. Trước đó URL bị ghim `#v1.1.0` nên nút
  Update của Package Manager chỉ tải lại đúng bản 1.1.0.
- Bộ tự cập nhật không còn nhận nhầm `package.json` cũ trong cache của GitHub ngay sau khi phát hành.

## [1.1.0] - 2026-10-26

### Added
- Tự kiểm tra cập nhật mỗi lần mở Editor cho mọi package `com.vtcong.*` cài qua git URL.
  Bản thấp hơn 1.1.0 được tự nâng lên 1.1.0; bản mới hơn thì hỏi người dùng trước khi cập nhật.

## [1.0.3] - 2026-10-26

### Fixed
- Tạo GUID mới cho toàn bộ file `.meta` của package.
  GUID cũ trùng với bản code gốc, nên ở project đã có sẵn bản đó Unity bỏ qua asset của package
  ("conflicts with ... The asset will be ignored") và các class trong package bị mất.

## [1.0.2] - 2026-09-22

### Fixed
- Khai báo `com.unity.ugui` trong `dependencies` của `package.json`.
  Project không có sẵn ugui (chỉ có module built-in `com.unity.modules.ui`) thì assembly
  `UnityEngine.UI` không tồn tại, nên tham chiếu thêm ở 1.0.1 vẫn không phân giải được và
  lỗi `Graphic could not be found` còn nguyên. Khác với git URL, package registry khai báo
  trong `dependencies` thì UPM tự cài được.

## [1.0.1] - 2026-09-22

### Fixed
- Thêm tham chiếu `UnityEngine.UI` vào 4 asmdef. Trước đó code dùng `Graphic`, `Image`,
  `Button`... mà chỉ khai báo `Unity.TextMeshPro`; trong project dev nó biên dịch được
  nhờ tham chiếu bắc cầu, nhưng cài sang project khác thì lỗi
  `CS0246: The type or namespace name 'Graphic' could not be found`.
- Gỡ `using UnityEditor;` thừa trong `NumberConverter.cs` — assembly runtime mà dùng
  namespace editor thì build player sẽ lỗi.
- Gỡ `using Unity.VisualScripting;` thừa trong `EditorExtension.cs`; extension
  `IsNullOrEmpty(this string)` đã có sẵn trong `Vtcong.Extensions`.

### Changed
- README ghi rõ Odin Inspector và DOTween là phụ thuộc bắt buộc.

## [1.0.0] - 2026-09-21

### Added
- Phát hành đầu tiên dưới dạng package UPM độc lập.
