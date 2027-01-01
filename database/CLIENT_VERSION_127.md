# Đối chiếu gói Windows Thần Long v127 với v126

Bản ghi này mô tả client Windows được kiểm tra trên đĩa. Snapshot v126 trong repo và dữ liệu đã trích xuất từ snapshot đó vẫn có thể tra cứu theo phiên bản gốc. Dùng [bảng so sánh SHA-256](CLIENT_FILE_COMPARISON_V126_V127.csv) để xác định tệp nào còn trùng trước khi áp dụng tài liệu của v126 cho v127.

## Phiên bản và phạm vi

| Trường | Snapshot v126 | Gói Windows v127 |
|---|---|---|
| `GameVersion` trong `Manifest.xml` | 126 | 127 |
| `LauncherVersion` trong `Manifest.xml` | 4 | 5 |
| `Application VerCode` trong `StreamingAssets/Version.xml` | 125 | 123 |
| Unity ProductVersion của EXE game và `UnityPlayer.dll` | Chưa trích từ phiên bản cũ | `6000.6.10f1 (40e81493c67d)` |

Dùng `GameVersion` và SHA-256 để nhận dạng bộ cài Windows. `Application VerCode` là trường riêng trong cấu hình StreamingAssets. Các giá trị hai trường khác nhau trong cả hai bộ cài.

Đã so sánh 39 tệp trong `Game/` và 5 tệp launcher/host ở thư mục gốc. Có 15 tệp trùng SHA-256, 21 tệp thay đổi và 8 tệp mới so với danh mục v126. Phạm vi loại trừ ảnh chụp màn hình và tệp debug. Kích thước và SHA-256 cũ lấy từ [danh mục snapshot v126](https://github.com/ngmthang-g/clinent-game-than-long-DATA-2222/blob/9dbcbe2bf6c83b016dde2a1a9084d40882153d46/database/CLIENT_FILE_MANIFEST_SHA256.csv). Riêng bốn tệp chính dùng thêm đối chiếu Git LFS.

| Tệp | v126, byte | v127, byte |
|---|---:|---:|
| `GameAssembly.dll` | 61.923.328 | 53.705.728 |
| `global-metadata.dat` | 14.747.552 | 16.954.056 |
| `UnityPlayer.dll` | 35.718.568 | 38.838.192 |
| `Thần Long  Mobile.exe` | 667.648 | 667.136 |
| `data.unity3d` | 47.627.199 | 42.855.682 |
| `StreamingAssets/Interface.unity3d` | 578.379 | 1.289.629 |

`Config.unity3d`, `Translations.unity3d` và `UpdateList.xml` trùng SHA-256. `Interface.unity3d`, `Shared`, `Shared_2`, `Logo`, `LoadingResources`, `RuntimeInitializeOnLoads.json` và `ScriptingAssemblies.json` thay đổi. Các tệp mới có `dstorage.dll`, `dstoragecore.dll`, `resources.resource`, `FGMergedPackage.dll` và bốn gói giao diện. Bảng CSV ghi đủ từng đường dẫn và giá trị nhận dạng. So sánh tệp này chưa xác minh nội dung giao diện hoặc hành vi trong phiên chạy game.

## Mốc source tool Windows

`SOURCE_MAP_PORTABLE.zip` do người dùng cung cấp trùng byte với gói `dist/SOURCE_MAP_PORTABLE.zip` tại commit `573fa1b4551349974d4a7c430af9d307b73db77b` của repo tool. SHA-256 gói là `36e9f68c82440f296ec291d856caa97c0e8c0d1ffccd2934269ddc23a2c04cc0`. `VERSION.txt` ghi `12.4.2`. Cây source có 165/172 tệp trùng byte và bảy tệp chỉ khác CRLF/LF. [Commit nguồn](https://github.com/ngmthang-g/3.3-all-new-TEST-Scan-anh-sao-chep/commit/573fa1b4551349974d4a7c430af9d307b73db77b)

## Chẩn đoán tương thích

- **AutoBuff v1.3.1.** Khi kiểm tra tĩnh, timestamp PE và kích thước ảnh PE của `GameAssembly.dll` v127 đều khác giá trị bản tool mong đợi. Source có nhánh dừng với đúng thông báo sai phiên bản trong ảnh. Đây là kết luận cho AutoBuff, đối chiếu từ source tham khảo.
- **Danh sách đen 12.4.2.** Source xác nhận dòng “Đã đọc 0 người chơi. Một số dòng thiếu tên hoặc RoleID” có nghĩa là lượt quét không thu được bản ghi hợp lệ và ít nhất một nhóm có cờ dữ liệu thiếu. Cờ được đặt khi khâu đọc loại bản ghi do không đọc được hoặc không chấp nhận được định danh hay tên. Giao diện hiển thị kết quả quét và quy tắc đã lưu theo hai đường xử lý riêng. [Controller tại commit nguồn](https://github.com/ngmthang-g/3.3-all-new-TEST-Scan-anh-sao-chep/blob/573fa1b4551349974d4a7c430af9d307b73db77b/generated_runtime/controller.cpp#L13748-L13805)
- **Giới hạn bằng chứng.** Lệch phiên bản của AutoBuff đã xác định từ source và tệp trên đĩa. Với Danh sách đen, chưa có bằng chứng phiên chạy cho biết định danh hay tên là trường bị loại trên v127. Kết quả build Windows chỉ xác nhận biên dịch ở commit đã chạy. [Lượt build Windows x64](https://github.com/ngmthang-g/3.3-all-new-TEST-Scan-anh-sao-chep/actions/runs/53144674140)
