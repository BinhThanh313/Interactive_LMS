# Ma trận chức năng

Nhìn một dòng là biết chức năng nằm ở đâu và đã làm tới đâu. Mốc theo [PLANNING](../../planning/PLANNING.md). Trạng thái: chưa làm, đang làm, xong, cắt.

| Chức năng | Ưu tiên | Story | Use case | Màn hình | API | Bảng chính | Test | Mốc | Trạng thái |
|---|---|---|---|---|---|---|---|---|---|
| FR-01 Tải video | Must | US-01 | UC1 | M1 | E01 | videos | TC-01, 02, 03 | 4 | Chưa làm |
| FR-02 Nguồn, quyền | Must | US-01 | UC1 | M1 | E01 | videos | TC-02 | 2 | Chưa làm |
| FR-03 Phòng ban, vai trò, thời lượng | Must | US-01 | UC1 | M1 | E03 | lessons | TC-01 | 2 | Chưa làm |
| FR-04 Phụ đề có sẵn | Should | US-11 | UC1 | M1 | E01 | transcript_segments | TC-26 | 7 | Chưa làm |
| FR-05 Đọc YouTube qua link | Must | US-01 | UC1, UC9 | M1 | E01 | videos | TC-41, 51 | 2 | Chưa làm |
| FR-06 Lời thoại | Must | US-02 | UC2 | M3, M4 | E06 | transcript_segments | TC-04, 05, 38 | 2 | Chưa làm |
| FR-07 Ý chính | Must | US-03 | UC2 | M4 | E05, E09 | key_points | TC-07 | 2 | Chưa làm |
| FR-08 Tiến độ, chạy lại | Must | US-02 | UC2 | M3 | E05, E07 | lesson_steps | TC-06, 32 | 2 | Chưa làm |
| FR-09 Hình từ video gốc | Should | US-15 | UC2 | M4 | E05 | slides | TC-30 | 7 | Chưa làm |
| FR-10 Mục tiêu | Must | US-03 | UC3 | M4 | E08 | objectives | TC-08, 09 | 2 | Chưa làm |
| FR-11 Chọn ý | Must | US-03 | UC3 | M4 | E09, E07 | key_points | TC-08 | 2 | Chưa làm |
| FR-12 Kịch bản | Must | US-04 | UC3 | M4 | E10, E07 | scenes, scene_sources | TC-10, 11 | 2 | Chưa làm |
| FR-13 Thuật ngữ | Should | US-10 | UC7 | M7 | E19 | glossary_terms | TC-25 | 7 | Chưa làm |
| FR-14 Video mới | Must | US-05a, US-05b | UC3 | M4 | E07, E20 | scenes, lessons | TC-12, 13, 14, 15, 34 | 3 | Chưa làm |
| FR-15 Câu hỏi | Must | US-06 | UC3 | M4 | E11, E22, E23 | questions, question_sources | TC-16, 17, 36 | 2 | Chưa làm |
| FR-16 Tài liệu | Must | US-06 | UC3 | M4 | E12 | document_sections, section_sources | TC-21 | 2 | Chưa làm |
| FR-17 Câu hỏi giữa video | Should | US-12 | UC3 | M4 | E11 | questions | TC-27 | 7 | Chưa làm |
| FR-18 Tình huống | Cắt | Không có | Không có | Không có | Không có | Không có | Không có | Không có | Cắt: WorkSim làm |
| FR-19 Kiểm nguồn | Must | US-07 | UC4, UC5 | M4, M5 | E05, E14 | scenes, questions, document_sections | TC-18, 19 | 2 | Chưa làm |
| FR-20 Duyệt, trả lại | Must | US-07, US-21 | UC5, UC10 | M5 | E02, E15 | reviews | TC-19, 20 | 4 | Chưa làm |
| FR-21 Sinh lại một mục | Should | US-09 | UC3 | M4 | E13 | scenes, questions | TC-24 | 7 | Chưa làm |
| FR-22 Số đo | Should | US-13 | UC3 | M4 | E05 | lessons | TC-28 | 7 | Chưa làm |
| FR-23 Đóng gói | Must | US-08 | UC5, UC6 | M6 | E16, E17 | lesson_packages | TC-21, 23 | 3 | Chưa làm |
| FR-24 Phiên bản | Must | US-08 | UC5, UC6 | M6 | E16, E21 | lesson_packages, reviews | TC-22, 35 | 4 | Chưa làm |
| FR-25 Tìm bài để giao | Should | US-14 | UC6 | Không có | E18 | lessons, lesson_skills, lesson_packages | TC-29 | 4 | Chưa làm |
| FR-26 Gửi duyệt | Must | US-07 | UC4 | M4 | E14 | lessons | TC-18, 20, 33 | 4 | Chưa làm |
| FR-27 Xóa video gốc | Should | US-16 | UC8 | M4, M6 | E24 | videos, transcript_segments | TC-37 | 7 | Chưa làm |
| FR-28 Tìm trong kho | Should | US-17 | UC9 | Trong WorkSim | E25 | lesson_answers, lesson_skills | TC-39, 40 | 6 | Chưa làm |
| FR-29 Agent tìm nguồn | Must | US-18a | UC9 | Trong WorkSim | E26, E27 | lesson_requests | TC-42, 43, 52, 53 | 3 (dòng lệnh), 6 (API) | Chưa làm |
| FR-30 Sinh bài theo yêu cầu | Should | US-18b | UC9 | Trong WorkSim | E26, E27 | lesson_requests, lesson_steps | TC-44, 45 | 6 | Chưa làm |
| FR-31 Nhiều video một bài | Should | US-19 | UC1, UC3 | M1, M4 | E03, E09 | lesson_videos, key_points | TC-46, 47 | 7 | Chưa làm |
| FR-32 Lưu bài tự hỏi | Should | US-18b | UC9 | M8 | E27 | lessons, lesson_packages | TC-44, 45 | 6 | Chưa làm |
| FR-33 Báo sai, ẩn bài | Should | US-20, US-21 | UC9, UC10 | M8 | E28, E29 | lesson_reports, lessons | TC-48, 49 | 6 | Chưa làm |
| FR-34 Kỹ năng, câu hỏi trả lời được | Must | US-01 | UC1, UC3 | M1, M4 | E03, E05 | lesson_skills, lesson_answers | TC-50 | 2 | Chưa làm |

M2 và E04 (danh sách bài) phục vụ mọi chức năng, làm ở mốc 4.
