Dưới đây là kết quả phân tích và đánh giá toàn diện workspace hiện tại (gồm [station-mc](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc), [station-edge](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-edge), [contracts](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/contracts), [docs](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/docs) và [integration](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/integration)), kết hợp kiểm toán mã nguồn và chạy kiểm thử trực tiếp.

---

## 1. Tổng quan Tiến độ & Kiểm chứng Trực tiếp

Hệ thống đã được tái cấu trúc tốt sang mô hình đa project tách biệt (`station-mc/` độc lập repo Git nhánh `mc`, `station-edge/` build độc lập, chia sẻ hợp đồng wire qua `contracts/`).
- **Tiến độ `station-mc`:** Hoàn thành **8/20 phase** (**52/121 bước**: Phases `00`–`06` và `08`), **161/378** ca kiểm thử theo task, **16/51** ca nghiệm thu ([IMPLEMENTATION_PROGRESS.md](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/docs/roadmap/IMPLEMENTATION_PROGRESS.md), [TEST_PROGRESS.md](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/docs/roadmap/testing/TEST_PROGRESS.md)). Các phase sẵn sàng tiếp theo: `07.01`, `09.01`, `14.01`.
- **Tiến độ `station-edge`:** Hoàn thành fixture SIL cho Phase 08 (`E00` ✅, `E02`/`E03` 🟨 SIL, `E01` 🟦, `E04–E09` ⬜) ([station-edge/docs/roadmap.md](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-edge/docs/roadmap.md)).
- **Kết quả chạy kiểm thử thực tế (tất cả đều PASS):**

| Bộ kiểm thử | Lệnh chạy | Kết quả |
|---|---|---|
| Ràng buộc workspace & contract drift | `python3 integration/tests/workspace.py` | **4/4 PASSED** (2.89 s) |
| `station-mc` Unit/SIL | `ctest --test-dir ./station-mc/build/unit -LE meta` | **10/10 PASSED** (1.77 s) |
| `station-mc` Edge build | `ctest --test-dir ./station-mc/build/edge` | **11/11 PASSED** (2.22 s) |
| `station-edge` Unit/SIL | `ctest --test-dir ./station-edge/build/sim` | **2/2 PASSED** (0.04 s) |
| Tích hợp SIL 2 node (mTLS + restart) | `./scripts/run_simulation.sh multi-edge` | **PASSED** (`A` & `B`) |

---

## 2. Đánh giá Kiến trúc, Hợp đồng (`contracts/`) & R4

### Điểm mạnh
- **Tách project và khóa hợp đồng chặt chẽ:** `contracts/CMakeLists.txt` kiểm tra SHA-256 của `hello.proto` và `schedule.proto` ngay lúc configure CMake; [workspace.py](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/integration/tests/workspace.py) còn chủ động làm biến đổi bản sao hợp đồng để xác nhận build lỗi fail-fast.
- **Kỷ luật mã nguồn C++ rất cao (~99% tuân thủ `AGENTS.md`):** Quy ước `a_` cho tham số, `_` cho thành viên và comment khai báo/biến cục bộ được tuân thủ gần như tuyệt đối trên cả hai project.
- **Ranh giới nghiệm thu minh bạch:** Các biên bản phân tách rõ unit/SIL/HIL và ghi thẳng giới hạn chưa có phần cứng hay MAL Consumer thật.

### Lỗ hổng Kiến trúc & Hợp đồng cần xử lý
1. **[Cao] Opaque JSON-in-Protobuf & thiếu hợp đồng wire cho Phase 09–15:**
   - [schedule.proto](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/contracts/proto/station/edge/v1/schedule.proto#L14-L52) nhét toàn bộ JSON UTF-8 vào trường `bytes` (`payload`, `body`, `evidence`), vô hiệu hóa cơ chế kiểm soát tương thích theo field-number của Protobuf.
   - [hello.proto](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/contracts/proto/station/edge/v1/hello.proto#L4-L17) thiếu `appliedRevision` và `appliedImageHash` mà [r4_coordination.md](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/docs/design/r4_coordination.md#L162) (R4.06) yêu cầu; đồng thời lệch tên trường `generation` so với `controllerGeneration` trong `authority_spec.md`.
   - Chưa có file `.proto` cho truyền I/Q (`iq_transfer_spec.md`), telemetry/snapshot (`GetSnapshot`, `AckEvents`, `StreamEdgeTelemetry`), `PAUSED_EDGE_BUSY`, `High-Wind Auto-Stow`, `WGS84`, hay `metricSessionId`.
2. **[Cao] Độ vênh giữa thiết kế R4 Core và triển khai hiện tại:**
   - [r4_coordination.md](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/docs/design/r4_coordination.md#L21-L55) yêu cầu các bảng điều phối riêng (`delivery_intent`, `attempt_members`, `run_guard`), nhưng hiện chỉ có [001_station.sql](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/db/migrations/001_station.sql) và Phase 04B/08 đang dùng chồng chéo `command_outbox` (gây ra lỗi Critical bên dưới).
   - Cơ chế 2 file SQLite (`station_mc.db` + `history.db` của P06-01) chưa có quy ước thứ tự crash-recovery liên DB khi bước sang Phase 12/14.
   - `Engine` chưa được nối với `edge_link` hay `EventLoop` (chưa có lớp triển khai `engine::IEdgeNodeClient`).
3. **[Cao] Toàn bộ câu hỏi hợp đồng công khai `Q1–Q9` chưa được phía Trung tâm xác nhận:** Theo [open_contract_questions.md](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/docs/design/contracts/open_contract_questions.md#L3-L16), mọi quyết định `Q1–Q9` hiện mới là đề xuất đơn phương phía MC — đây là điểm nghẽn lớn nhất cho Phase 07 (`101105` ở Op 2/6, khóa retry Op 10, `FineTime` CDS) và Phase 14 (`fileName`, giới hạn 8/16 MiB).
4. **[Trung bình] Tài liệu LaTeX và tài liệu workspace bị lệch so với code hiện tại:**
   - [station_mc_design.tex](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/docs/design/components/station-mc-latex/station_mc_design.tex) (24/12) và [station_mc_software_architecture.tex](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/docs/design/components/station-mc-latex/station_mc_software_architecture.tex) (25/12) chưa phản ánh R4, `contracts/` v1.3.0, `station-edge/`, `04B`, `06`, `08.02–06` và `history.db`.
   - [001-workspace.md](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/docs/decisions/001-workspace.md#L3) vẫn ghi thư mục gốc chưa có Git repo; [contracts/CHANGELOG.md](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/contracts/CHANGELOG.md#L7-L17) xếp thứ tự `1.3.0` nằm giữa `1.0.0` và `1.2.0`.

---

## 3. Kiểm toán Mã nguồn Triển khai (`station-mc` & `station-edge`)

### A. Lỗi Nghiêm trọng & Mức Cao trong `station-mc/` (Phases 01–06, 08)

| Mức độ | Vấn đề | Vị trí mã nguồn | Tác động |
|---|---|---|---|
| **CRITICAL** | **Phân mảnh state machine của `command_outbox` giữa Phase 03, 04 và 08** | [outbox.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/store/outbox.cpp#L44), [execution.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/store/execution.cpp#L58), [commands.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/edge_link/commands.cpp#L58-L139), [reports.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/store/reports.cpp#L10) | `edge::stop()` chuyển trạng thái sang `'STOP_RELEASED'` / `'STOP_MOVED'`, nhưng `Store::finish()` và `Store::purge()` chỉ chấp nhận `('APPLIED','REJECTED','ARCHIVED')`. Mọi run bị dừng qua Phase 08 sẽ **không bao giờ `finish()` hoặc `purge()` được**. |
| **HIGH** | **Rò rỉ `source_bindings` khi dừng tác vụ production** | [reports.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/store/reports.cpp#L4-L26), [stop.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/engine/stop.cpp#L4-L21), [state.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/engine/state.cpp#L99) | `Engine::complete()` gọi `db_.release()`, nhưng `Store::finish()` và `detail::close_run()` không giải phóng `source_bindings.released_ns`. Các run `IMAGE_PRODUCTION`/`PARAMETER_PRODUCTION` bị stop sẽ **khóa vĩnh viễn** `Store::purge()` và `Store::collect()` (thu gom I/Q). |
| **HIGH** | **`ForceStart`/`Resume`/`Replay` đặt `status = 'RUNNING'` trước khi gửi/nhận ACK từ Edge** | [force_start.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/engine/force_start.cpp#L175-L192), [stop.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/engine/stop.cpp#L19-L24) | Vi phạm `AGENTS.md` §7 (kết luận trạng thái thực khi mới ghi ở MC). Nếu `Engine::deliver()` thất bại, run vẫn hiện `RUNNING` và không thể hủy cục bộ (`stop.cpp:20` chỉ cho hủy cục bộ khi `SCHEDULED`). |
| **HIGH** | **`Repository::grant()` từ chối giao `ANTENNA_PROGRAM` sau `Replay`/`ForceStart`/`Resume` nếu `uncertainty_ns_ > 0`** | [force_start.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/engine/force_start.cpp#L69), [execution.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/store/execution.cpp#L292-L298) | `start_ns_` được đặt đúng bằng `now_ + required_ns_`, nhưng `grant()` kiểm tra `now_ + required_ns_ > start_ns_ - uncertainty_ns_` và không miễn trừ cho `Program` dù là `immediate`. Chỉ cần `uncertainty_ns_ > 0` hoặc trôi 1 ns là `grant()` trả rỗng vĩnh viễn. |
| **HIGH** | **`Registry::allow()` chặn `Resume` (Op 6) khi run tạm dừng vẫn giữ lock phần cứng** | [pause.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/engine/pause.cpp#L42-L45), [guard.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/resources/guard.cpp#L45) | Khi `paused(..., a_released=false)`, thiết bị vẫn nằm trong `state.occupied_`. Lúc `Resume`, `guard.cpp:45` từ chối vô điều kiện mọi resource đang trong `occupied_` → luôn báo `101105 RESOURCE_BUSY`. |
| **HIGH** | **`Engine::progress()` từ chối mọi cập nhật khi `a_total == 0`** | [state.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/engine/state.cpp#L131) | Kiểm tra `a_current > a_total` mà thiếu `a_total != 0`, mâu thuẫn với [activity.hpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/include/station_mc/domain/activity.hpp#L132) (quy định `total_ == 0` là không rõ tổng). |
| **HIGH** | **Deadlock vĩnh viễn ở `Store::reports()` khi hàng đợi báo cáo > 16 MiB** | [reports.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/store/reports.cpp#L47-L61) | Đọc toàn bộ `FINISHED` trong 1 transaction và ném ngoại lệ rollback toàn bộ khi tổng > 16 MiB thay vì phân trang/cắt batch → không bao giờ xả được hàng đợi báo cáo. |
| **HIGH** | **gRPC deadline dùng `std::chrono::system_clock::now()`** | [transport.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/edge_link/transport.cpp#L52) | Dễ treo hoặc timeout sớm khi UTC hệ thống nhảy đột ngột (dù Phase 01 đã xử lý UTC jump ở `SystemClock`). Cần đổi sang `gpr_now(GPR_CLOCK_MONOTONIC)`. |

*Các lỗi mức Trung bình/Thấp đáng chú ý khác trong `station-mc/`:*
- `orbit::decimal()` ([history.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/orbit/history.cpp#L22-L36)) không trim khoảng trắng đầu chuỗi → lỗi với NORAD ID `< 10000` hoặc epoch `< 100` có space-padding chuẩn CelesTrak.
- `curl_global_init()` ([fetch.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/orbit/fetch.cpp#L25)) gọi lười bên trong luồng `std::async` (không thread-safe theo tài liệu libcurl).
- `resources::capture()` ([quota.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/resources/quota.cpp#L79-L81)) throw ngoại lệ nếu dung lượng ghi I/Q vượt ước lượng dù chỉ 1 byte; `Store::dispatch()` ([outbox.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/store/outbox.cpp#L32-L33)) chưa hỗ trợ tài nguyên `RF:` dùng chung giữa nhiều node như `Repository::validate()`.
- `edge::settle()` ([transport.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/edge_link/transport.cpp#L105-L117)) bỏ qua giá trị trả về của `rebuild()`/`resnapshot()`; `edge::event()` ([events.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/edge_link/events.cpp#L80-L106)) chưa giới hạn kích thước buffer sự kiện out-of-order.
- `file_hash()` ([assets.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/src/store/assets.cpp#L64-L68)) không retry `EINTR`; `parse_result()`/`parse_versions()` chưa bọc `nlohmann::json::exception` thành `domain::InvalidActivity`; `InvalidActivity::code` ([activity.hpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/include/station_mc/domain/activity.hpp#L17)) thiếu hậu tố `_`.

### B. Đánh giá `station-edge/` (SIL Fixture `edge-agent-sim`)
Triển khai hiện tại (~740 LOC) làm tốt các bất biến SIL của Phase 08 (xác minh SHA-256, commit nguyên tử, tombstone fence, Active Guard khi `PREPARING`, idempotent `STOP`, CAS `elect()`), nhưng có 4 thiếu sót lớn cần sửa trước Phase 09:
1. **[Cao] Lệch fencing `controllerGeneration`:** `Receiver::elect()` cập nhật động `owner`/`generation` trong DB, nhưng `stage()` và `apply()` ([schedule.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-edge/src/schedule.cpp#L36-L37)), `allowed()` ([policy.hpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-edge/src/policy.hpp#L8-L9)) và `Observe()` ([agent.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-edge/src/agent.cpp#L94)) vẫn **hardcode `"mc"` và `7`**. Sau handover hợp lệ, chủ mới sẽ bị `SyncSchedule`/`Exchange` từ chối.
2. **[Cao] Hardcode `boot = "boot"` và `agent = "session"`:** ([agent.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-edge/src/agent.cpp#L48-L49)) Khởi động lại không sinh `bootId` mới → chưa kiểm thử được phân tách con trỏ sự kiện qua các lần boot và trạng thái `RECOVERING`.
3. **[Cao] Chưa bật SQLite WAL & schema chuẩn hóa:** [schedule.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-edge/src/schedule.cpp#L142-L189) thiếu `PRAGMA journal_mode=WAL` và `busy_timeout`, dồn toàn bộ trạng thái (kể cả mảng `events` tăng vô hạn) vào 1 dòng JSON duy nhất.
4. **[Trung bình] `SimAgent::Observe()` gom mọi lỗi về `UNAVAILABLE`:** ([agent.cpp](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-edge/src/agent.cpp#L100-L101)) Không phân biệt lỗi quyền (`PERMISSION_DENIED`), sai con trỏ/lệnh (`INVALID_ARGUMENT`) với lỗi tạm thời (`UNAVAILABLE`), và cờ `sync_limit_`/`operations_`/`decisions_` đang là biến toàn cục trên server thay vì theo từng phiên.

---

## 4. Đánh giá Roadmap, Testing & Mức độ Sẵn sàng (Phases 07, 09, 14)

- **Xung đột vị trí mã nguồn trong Roadmap Phase 09–11 & 15:** [09_edge_agent.md](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/station-mc/docs/roadmap/phases/09_edge_agent.md#L23-L28) vẫn chỉ định viết mã Edge vào `station-mc/edge/agent/*.cpp`, mâu thuẫn trực tiếp với nguyên tắc tách project sang `station-edge/src/` trong `AGENTS.md` §7. Cần cập nhật tài liệu roadmap trước khi chạy `09.01`.
- **Khoảng trống hạ tầng kiểm thử tích hợp (`HARNESSES.md`):**
  - Hiện tại **0/6 harness** trong [HARNESSES.md](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/docs/integration/HARNESSES.md) được triển khai (chưa có Clock Coordinator liên tiến trình, MAL Fault Proxy, ACU/MCU SIL, RF/IQ Generator, Network Fault Proxy, Storage Fault Harness).
  - [hello.py](file:///home/nvt/Workspace/station/utils/nvt/synodus/synodus-mc/integration/tests/hello.py) mới gọi tuần tự binary test `Transport.Mutual` cho từng node và chỉ test dừng êm qua đóng `stdin`, chưa chạy MC thực song song nhiều node hay tiêm `SIGKILL` giữa transaction.
- **Thiếu kiểm duyệt độc lập:** Toàn bộ biên bản nghiệm thu `04B`, `05`, `06`, `08.06` đều tự triển khai và tự kiểm tra, chưa có vòng review độc lập.
- **Rủi ro chính khi bước vào 3 phase tiếp theo:**
  - **Phase 07 (MAL):** Bị chặn nghiệm thu tương tác thực nếu chưa chốt `Q1–Q9` với Trung tâm và chưa có MAL Fault Proxy để thử rớt `RESPONSE` sau commit (`M09`, `R4.10D`).
  - **Phase 09 (Edge Agent):** Cần chuyển đổi lớn từ `edge-agent-sim` sang Agent vận hành thật (WAL schema chuẩn hóa, OS single-owner lock, `bootId` động, `RECOVERING` reconciliation, timer LEO `+60 s`, Clock Coordinator cho bài test offline 48h).
  - **Phase 14 (ProductRetrieve):** Chỉ bước `14.01` (hợp đồng + migration `002_product_catalog.sql`) làm được ngay; `14.02–14.06` phụ thuộc chuỗi dài `07` + `09 → 11 → 12 → 13` và cần xác nhận `Q3`/`Q9`.

---

## 5. Danh sách Hành động Ưu tiên (Đề xuất trước Phase 07 / 09 / 14)

1. **P0 (Sửa ngay trước khi tích hợp Engine ↔ Edge):**
   - Hợp nhất state machine của `command_outbox` giữa `store/`, `engine/` và `edge_link/` để `edge::stop()` không khóa `Store::finish()`/`Store::purge()`, đồng thời xây adapter `engine::IEdgeNodeClient` nối `Engine` với `edge_link`.
   - Giải phóng `source_bindings` trong `Store::finish()` / `detail::close_run()`.
   - Không chuyển `activity_runs.status` sang `'RUNNING'` trong `detail::control()` trước khi Edge xác nhận.
2. **P1 (Củng cố ổn định trước Phase 07 & 09):**
   - Sửa 5 lỗi logic mức Cao: `Repository::grant()` cho `ANTENNA_PROGRAM` khi `uncertainty_ns_ > 0`; `Registry::allow()` cho `Resume` giữ lock; `Engine::progress()` với `a_total == 0`; phân trang/batch cho `Store::reports()` tránh deadlock >16 MiB; đổi gRPC deadline sang `GPR_CLOCK_MONOTONIC`.
   - Sửa `station-edge`: bỏ hardcode `"mc"`/`7`/`"boot"`, bật SQLite WAL + `busy_timeout`, chuẩn hóa mã lỗi gRPC trong `Observe`.
   - Chốt đường dẫn mã nguồn Phase 09–11 & 15 về `station-edge/src/` trong các file roadmap của `station-mc`.
   - Gửi và chốt `Q1–Q9` với phía Trung tâm song song với `07.01` và `14.01`.
3. **P2 (Vệ sinh kỹ thuật & Hạ tầng test):**
   - Xây dựng tối thiểu **MAL Fault Proxy** (trước `07.03`) và **Clock Coordinator + test `SIGKILL`** (trước `09.03`).
   - Sửa các lỗi mức Trung bình/Thấp (`orbit::decimal()` space-padding, `curl_global_init()`, `EINTR` ở `file_hash()`, giới hạn buffer `edge_events`, `InvalidActivity::code_`) và đồng bộ lại 2 tài liệu LaTeX cùng `contracts/CHANGELOG.md`.

Bạn có muốn tôi bắt đầu triển khai gói sửa lỗi **P0 + P1** trên `station-mc/` và `station-edge/` (theo đúng quy trình TDD RED → GREEN và cập nhật báo cáo thay đổi thiết kế nếu cần) không?
