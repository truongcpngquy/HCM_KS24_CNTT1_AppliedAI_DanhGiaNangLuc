# Bài làm Applied AI

Họ tên:
Mã sinh viên:
Lớp:
Repository:
Công cụ AI đã dùng (ví dụ ChatGPT, Gemini, Claude, Copilot):

## 1. Nhật ký dùng AI (Mục 4.4 – tối thiểu 5 dòng, mỗi dòng đủ 4 cột)

| # | Bạn hỏi / giao việc gì cho AI | AI trả lời / sinh ra gì (tóm tắt) | Bạn giữ, sửa hay bỏ – vì sao | Bạn kiểm chứng bằng cách nào (lệnh, test, kết quả) |
|---|---|---|---|---|
| 1 | Yêu cầu đọc mã nguồn phần tìm kiếm việc làm (`JobRepository`, `JobService`) và nộp hồ sơ (`ApplicationService`) để tìm nguyên nhân lỗi B1, B2, B3 | AI chỉ ra 3 lỗi: `j.skills = :skill` so khớp bằng chính xác (B1), thiếu điều kiện `j.status = 'OPEN'` (B2), và `apply()` không kiểm tra `job.getStatus()` (B3) | Giữ kết quả phân tích vì khớp hoàn toàn với mã nguồn và đặc tả Mục 3.4 | Viết `BugFixVerificationTest` tái hiện cả 3 lỗi, chạy `.\gradlew.bat test` thấy 3 test B1, B2, B3 fail đúng như phản ánh |
| 2 | Giao AI sửa tối thiểu B1, B2 trong `JobRepository` và B3 trong `ApplicationService` | Sửa query JPQL dùng `j.status = 'OPEN'` và `locate(lower(:skill), lower(j.skills)) > 0`; thêm kiểm tra `!"OPEN".equalsIgnoreCase(job.getStatus())` ném `409 JOB_CLOSED` | Giữ sửa đổi vì tối thiểu, đúng đặc tả, dùng `locate` tránh lỗi ký tự đại diện của `like` | Chạy `.\gradlew.bat test`: cả `BugFixVerificationTest` (4/4) và `TuKiemTraTest` (2/2) đều pass |
| 3 | Giao AI thiết kế và cài đặt `PATCH /api/applications/{id}/status` và `GET /api/jobs/{id}/applications?status=` theo đặc tả Mục 4.2.1–4.2.2 | Tạo `UpdateApplicationStatusRequest`, thêm `updateStatus` kiểm tra `ALLOWED_TRANSITIONS` + tự đóng job khi `HIRED`, thêm `listByJob` lọc `status` và sắp xếp `appliedAt, id` | Giữ vì đúng mã lỗi (`400 VALIDATION_FAILED`, `400 BAD_REQUEST`, `404 NOT_FOUND`, `409 INVALID_TRANSITION`) và tận dụng sẵn `findByJobIdOrderByAppliedAtAscIdAsc` | Chạy `FresherFeaturesTest` qua `.\gradlew.bat test` (`updateStatus_*`, `listApplicationsByJob_*` đều pass) |
| 4 | Giao AI làm endpoint thống kê `GET /api/jobs/stats` (Mục 4.2.3) và viết test tự động (Mục 4.2.4) | Tạo `JobStatsResponse`, thêm 2 query `GROUP BY level` trên `JobRepository` và `ApplicationRepository`, ghép kết quả theo đúng thứ tự 4 cấp độ | Giữ vì đếm đúng `openJobs` (chỉ `OPEN`) và `applications` (mọi trạng thái), luôn đủ 4 cấp độ dù bằng 0 | Chạy `.\gradlew.bat test`: `FresherFeaturesTest` (5/5), `BugFixVerificationTest` (4/4), `TuKiemTraTest` (2/2) đều pass |
| 5 |  |  |  |  |

## 2. Lỗi đã sửa (Mục 4.1)

| Lỗi | Nguyên nhân (tệp, dòng) | Cách sửa | Test chứng minh |
|---|---|---|---|
| B1 | `JobRepository.java` dòng 14 dùng `j.skills = :skill` nên chỉ khớp chính xác toàn chuỗi và phân biệt hoa thường | Thay bằng `locate(lower(:skill), lower(j.skills)) > 0` để tìm chuỗi con không phân biệt hoa thường | `BugFixVerificationTest.b1_filterBySkillSubstringCaseInsensitive` (`.\gradlew.bat test` pass) |
| B2 | `JobRepository.java` dòng 13-14 trong query `search` thiếu điều kiện lọc trạng thái `OPEN`, làm trả về cả tin `CLOSED` | Thêm điều kiện `j.status = 'OPEN'` vào mệnh đề `where` của `JobRepository.search` | `BugFixVerificationTest.b2_listJobsOnlyReturnsOpenJobs` (`.\gradlew.bat test` pass) |
| B3 | `ApplicationService.java` dòng 24-30 trong hàm `apply` không kiểm tra trạng thái tin tuyển dụng trước khi tạo hồ sơ | Kiểm tra `!"OPEN".equalsIgnoreCase(job.getStatus())`, ném `BusinessException(HttpStatus.CONFLICT, "JOB_CLOSED", ...)` | `BugFixVerificationTest.b3_applyToClosedJobReturns409JobClosed` (`.\gradlew.bat test` pass) |

## 3. Tính năng AI POST /api/ai/match (Mục 4.3)

### Prompt hệ thống bạn dùng (dán nguyên văn)

### Bạn xử lý thế nào khi mô hình trả sai định dạng, bịa dữ liệu, hoặc dịch vụ lỗi

### Một lần AI (trợ lý lập trình) gợi ý sai và bạn phát hiện ra
