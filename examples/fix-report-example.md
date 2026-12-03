## Đã fix review — PR #31 (HS-03 portfolio)

Commit: `1adbaf2` (fix chính). Đã merge từ PR #30 (`a6cbd7f`) và kế thừa fix type `59d38a1`.

### HIGH — kéo-thả làm sai thứ tự
- `PortfolioCard.tsx`: `onDragStart` giờ `event.dataTransfer.setData('text/plain', String(index))` + `effectAllowed='move'`. Chrome không còn trả `''` ⇒ không còn `onMove(0, index)`; Firefox có payload thật.
- Test mới `PortfolioPage.test.tsx`: giả lập `dataTransfer`, assert `setData('text/plain','1')` và PUT `/order` body `[2,1]` sau khi drop.

### HIGH — ảnh HR không tải được (phần component)
- Fix gốc ở PR #30 (route + service). Ở đây `AuthenticatedImage.tsx` không còn render `null` khi lỗi: hiện placeholder có nhãn `role="img"` `aria-label="<alt> (không tải được)"` + chữ "Ảnh không tải được", giữ đúng footprint khung ảnh.
- CSS `.hs03-cover-unavailable` dùng token, viền dashed (`--rj-color-border-subtle`).
- Test mới trong `PortfolioPage.test.tsx` xác nhận placeholder hiển thị khi ảnh trả 404.

### MEDIUM — caption không giới hạn độ dài
- `PortfolioController`: thêm `@Validated` trên class + `@Size(max = 255, message = "Chú thích tối đa 255 ký tự")` trên `caption`. `HandlerMethodValidationException` đã có trong `GlobalExceptionHandler` → 400 `VALIDATION_ERROR` (không còn rơi xuống `DataIntegrityViolationException` → 409).

### MEDIUM — `sort_order` trùng sau khi xoá
- `PortfolioProjectRepository`: thêm `@Query("select coalesce(max(p.sortOrder), -1) ...")`.
- `PortfolioService.create`: `findMaxSortOrderByUserId(userId) + 1` thay cho `countByUserId`. Test `createUsesMaxSortOrderPlusOne` xác nhận (max=4 → 5) và không còn gọi `countByUserId`.

### MEDIUM — `reorder` N+1
- `PortfolioService.reorder`: dùng lại một lần đọc `findByUserIdOrderBySortOrderAscIdAsc` (đã `@EntityGraph(media)`) để dựng `Map<Long, PortfolioProject>`; bỏ `requireOwned` trong vòng lặp. Giữ nguyên kiểm tra `size` + set bằng. Không thêm `@Version` cho `PortfolioProject` (thay đổi schema ngoài phạm vi MED này; ghi nhận là cải tiến tương lai).

### MEDIUM — xoá dự án để lại blob
- `PortfolioService.delete`: parse id từ `media.url` dạng `/api/v1/files/{id}` → `fileService.deleteOwned(userId, ids)` sau khi xoá project. URL ngoài (http/https) bỏ qua.
- `CandidateFileRepository`: `deleteAllByUserIdAndIdIn(...)` (scoped theo `user_id`).
- Test mới: `deletePersonalRemovesUploadedMediaFiles` (chỉ xoá id `41`, bỏ URL CDN), `deletePersonalSucceeds` verify `deleteOwned`.

### MEDIUM — validate ngày chạy cả cho IOC
- `PortfolioService.update`: `validateDates` chuyển vào nhánh PERSONAL. IOC bỏ qua ngày, đúng mô tả "verified identity". Test `updateIocIgnoresInvalidDates` + `updatePersonalRejectsInvalidDates`.

### MEDIUM — V34 seed guard có thể làm Flyway fail
- Guard internships đổi thành `NOT EXISTS (... WHERE user_id = 1 AND batch_id = 'IOC-JB-2026-09')`.
- Thêm điều kiện `(seed.source <> 'IOC' OR ioc.id IS NOT NULL)` để dòng IOC không bị insert khi thiếu internship (tránh vi phạm `chk_portfolio_projects_internship`).
- Seed `portfolio_projects` đổi sang guard theo `(user_id, name)` và seed media theo `project_id`, không còn guard toàn bảng.

### LOW — media `sort_order` đếm cả EVIDENCE
- **Đã fix luôn** vì cùng chỗ: `addImage` dùng `(int) imageCount` (chỉ IMAGE) cho `sort_order`.

### LOW — stub trong vòng lặp + thiếu test âm
- **Một phần**: đã thêm test âm/positive cho `create`/`delete`/`update` dates. Vẫn chưa thêm `PortfolioControllerIntegrationTest` (7 route) và test `reorder` với id trùng/người khác — ghi nhận, cần một task riêng.

### LOW — docs/hs03/README.md ghi V27/V28
- **Chưa fix** (ngoài phạm vi HIGH→MED).

### Đã chạy thật
- `JAVA_HOME=/usr/lib/jvm/java-25-openjdk ./mvnw test` → **Tests run: 1560, Failures: 0, Errors: 0** (BUILD SUCCESS).
- `FlywayMigrationIntegrationTest` 4/4, `ProfileSeparationIntegrationTest` 7/7 pass.
- `./mvnw spotless:check` exit 0.
- `npm run lint`, `npm run typecheck`, `npm run build --prefix frontend` exit 0; `vitest run` 55 file pass.
- CI trên SHA `59d38a1`: run push-event pass toàn bộ. Run pull_request-event fail duy nhất job `Docker Compose Config & Build` do Maven Central trả **HTTP 429** (`apache-maven-3.9.16-bin.zip`), không liên quan thay đổi — đã `gh run rerun --failed`, đang chạy lại.

