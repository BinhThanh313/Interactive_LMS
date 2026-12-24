# Ma trận chức năng

Nhìn một dòng là biết chức năng nằm ở đâu và đã làm tới đâu. Mốc theo [PLANNING](../../planning/PLANNING.md). Trạng thái: chưa làm, đang làm, xong, cắt. **Hiện tất cả đều chưa làm.**

| Chức năng | Ưu tiên | Story | Use case | Màn hình | API | Bảng chính | Test | Mốc |
|---|---|---|---|---|---|---|---|---|
| FR-01 Nhiều video một khóa | Must | US-01 | UC1 | M2 | E07, E10 | course_videos | TC-01, 02 | 2 |
| FR-02 Đọc YouTube qua link | Must | US-01 | UC1 | M2 | E01 | videos | TC-03, 04 | 2 |
| FR-03 File MP4 | Must | US-01 | UC1 | M2 | E01 | videos | TC-05 | 6 |
| FR-04 Nguồn, quyền | Must | US-01 | UC1 | M2 | E01 | videos | TC-02, 04 | 2 |
| FR-05 Khai báo khóa | Must | US-01 | UC1 | M2 | E07, E10 | courses | TC-02 | 2 |
| FR-06 Agent gợi ý video | Must | US-02 | UC1, UC6 | M2, M7 | E05, E06 | source_suggestions | TC-06, 07, 08 | 4 (dòng lệnh), 6 |
| FR-07 Phụ đề có sẵn | Should | US-22 | UC1 | M2 | E01 | transcript_segments | TC-45 | 8 |
| FR-08 Xóa video gốc | Should | US-26 | UC10 | M3 | E04 | videos | TC-46 | 8 |
| FR-09 Lời thoại | Must | US-03 | UC2 | M3 | E03 | transcript_segments | TC-09, 10 | 2 |
| FR-10 Ý chính từng video | Must | US-03 | UC2 | M4 | E09 | key_points | TC-11 | 2 |
| FR-11 Hình từ video gốc | Should | US-25 | UC2 | M4 | E09 | slides | TC-47 | 8 |
| FR-12 Tiến độ, chạy lại | Must | US-03 | UC2 | M3 | E09, E13 | run_steps | TC-10, 12, 13 | 2 |
| FR-13 Gộp ý | Must | US-04a | UC3 | M4 | E09 | course_points | TC-14, 15 | 2 |
| FR-14 Lập đề cương | Must | US-04a | UC3 | M4 | E09, E13 | lessons, objectives | TC-16, 17 | 2 |
| FR-15 Duyệt đề cương | Must | US-04b | UC3 | M4 | E11, E12 | courses, lessons | TC-18, 19, 20 | 2 (dòng lệnh), 6 |
| FR-16 Kịch bản | Must | US-05 | UC4 | M5 | E14, E16 | scenes | TC-21, 22 | 3 |
| FR-17 Câu hỏi | Must | US-06 | UC4 | M5 | E16, E17, E18 | questions | TC-23, 24 | 3 |
| FR-18 Tài liệu | Must | US-06 | UC4 | M5 | E16 | document_sections | TC-25 | 3 |
| FR-19 Video ngắn | Must | US-07a, US-07b | UC4 | M5 | E19, E20 | scenes, lessons | TC-26, 27, 28 | 3 |
| FR-20 Câu hỏi giữa video | Should | US-23 | UC4 | M5, M8 | E16 | questions | TC-34, 48 | 8 |
| FR-21 Thuật ngữ | Should | US-21 | UC10 | M9 | E36 | glossary_terms | TC-49 | 8 |
| FR-40 Bài kiểm tra cuối khóa | Must | US-27 | UC4, UC11 | M10 | E37, E40 | exams, exam_questions | TC-54, 55 | 4 |
| FR-41 Duyệt bài kiểm tra | Must | US-27 | UC4, UC5 | M10 | E38, E39 | exams, reviews | TC-56 | 4 (dòng lệnh), 6 |
| FR-22 Kiểm từng mục | Must | US-09 | UC5 | M5 | E14, E19 | scenes, questions, document_sections | TC-29, 30 | 3 |
| FR-23 Kiểm cả khóa | Must | US-10 | UC5 | M6 | E09, E13 | courses | TC-31 | 4 |
| FR-24 Sửa, sinh lại | Must | US-08 | UC4 | M5 | E15–E19 | scenes, questions | TC-12, 24, 32 | 3 (dòng lệnh), 6 |
| FR-25 Duyệt, phát hành | Must | US-09, US-11 | UC5 | M5, M6 | E21, E22 | reviews | TC-29, 30, 33 | 4 (dòng lệnh), 6 |
| FR-26 Số đo | Should | US-24 | UC5 | M6 | E09 | courses | TC-50 | 8 |
| FR-27 Đóng gói | Must | US-11 | UC5, UC7 | M6 | E22, E26, E27 | course_versions, lesson_versions | TC-33, 35 | 4 |
| FR-28 Phiên bản | Must | US-11 | UC5, UC7 | M6 | E22, E23, E26 | course_versions, lesson_versions | TC-35 | 4 |
| FR-29 Xem thử | Must | US-12 | UC5 | M8 | E20, E26, E27 | Đọc từ gói | TC-34 | 4 |
| FR-30 Ẩn | Should | US-19 | UC10 | M6 | E24 | courses, lessons | TC-44 | 7 |
| FR-31 Tìm khóa để giao | Should | US-20 | UC7 | Không có | E25 | courses, course_versions | TC-44 | 7 |
| FR-32 Tìm trong kho | Should | US-13 | UC8 | Trong WorkSim | E28 | lesson_versions | TC-36, 37 | 7 |
| FR-33 Ngữ cảnh đang học | Should | US-14 | UC8 | Trong WorkSim | E28 | lesson_versions | TC-37, 38 | 7 |
| FR-34 Nhận ticket | Should | US-15 | UC9 | Trong WorkSim | E29 | tickets | TC-39 | 7 |
| FR-35 Gộp ticket | Should | US-15 | UC6, UC9 | M7 | E29, E32 | tickets, ticket_requesters | TC-40 | 7 |
| FR-36 Xử lý ticket | Should | US-16 | UC6 | M7 | E30, E31, E32 | tickets | TC-41 | 7 |
| FR-37 Đoạn trả lời | Should | US-17 | UC5, UC9 | M6 | E22, E33 | tickets | TC-42 | 7 |
| FR-38 Thông báo | Should | US-17 | UC9 | Trong WorkSim | E33 | ticket_events | TC-42 | 7 |
| FR-39 Phản hồi | Should | US-18 | UC9, UC10 | M7 | E34, E35 | ticket_requesters, lesson_reports | TC-43 | 7 |

TC-51, 52, 53 kiểm yêu cầu phi chức năng nên không gắn với chức năng nào. M1 và E08 (danh sách khóa) phục vụ mọi chức năng, làm ở mốc 6. E02 (phát video gốc) phục vụ việc đối chiếu ở M5.
