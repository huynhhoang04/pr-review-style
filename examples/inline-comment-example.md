**HIGH** — `GET /api/v1/files/{id}` chỉ cho `hasRole('CANDIDATE')`.

`RoutePolicyRegistry` cũng khai báo đúng role này, nên HR gọi sẽ bị chặn ở filter chain (403) trước cả khi vào controller.

→ HR mở portfolio công khai (`GET /api/v1/profiles/{userId}/portfolio`) nhận `media[].url = /api/v1/files/{id}` nhưng không tải được ảnh; `AuthenticatedImage` nuốt lỗi và render rỗng. Đúng luồng đọc chéo của HS-03/HS-05 bị hỏng.

Cần: cho phép HR khi file thuộc hồ sơ đã công khai (`CandidatePublicService.isProfilePublic(ownerUserId)`), và thêm route `HR` vào registry cho `/api/v1/files/{id}`.
