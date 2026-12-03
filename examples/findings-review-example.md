Review tự động (T022DB0), xếp nặng → nhẹ. Review theo diff tăng dần `816a7d0..6543918` để không đọc trùng các nhánh xếp chồng HS-03/HS-05. Chỉ đọc; không sửa file.

**Đã chạy thật**: `npm run typecheck --prefix frontend` exit 0; `CandidateFileValidatorTest` 6 test + `CandidateProfileHs02Test` 8 test pass (Testcontainers Postgres 18.6).

**Vấn đề chặn merge (cross-PR)**: file `/api/v1/files/{id}` vừa CANDIDATE-only vừa lọc chủ sở hữu. HS-03 (`portfolio_media.url`) và HS-05 (hồ sơ đã duyệt) đều trả URL này cho HR. Sửa ở đây là gọn nhất vì hai PR kia kế thừa — xem 2 inline comment đầu.

**Ngoài diff**: `docs/images/hs-02-*.png` thêm 4 screenshot ~1.9 MB nhị phân.
