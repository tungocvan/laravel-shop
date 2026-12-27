# 1. TỔNG QUAN DỰ ÁN & TECH STACK

- Repository: `tungocvan/laravel-shop`; production: `https://tungocvan.com`.
- Snapshot tham chiếu main: `75da1f1d263d60ad29fc5a10a8ab0457f63b80a7`, ngày 2026-12-27. Đây là bản bàn giao có phạm vi audit giới hạn, không thay thế source hoặc module contract.
- Nền tảng quản trị doanh nghiệp đa module, gồm nghiệp vụ dược phẩm, đấu thầu, đối tác, yêu cầu nội bộ, ứng dụng Client/PWA và demo quản lý độc lập.
- PHP ^8.3, Laravel ^12.0, Livewire ^3.6, Blade, Alpine.js, Tailwind ^4.0, Vite ^7.3.6. Phiên bản cài thực tế cần kiểm tra lockfile/runtime.
- Composer: Sanctum ^4.2, Socialite ^5.22, Spatie Permission ^6.23, Dompdf ^3.1, QR Code 5.0.7, Intervention Image ^1.5, Laravel Excel ^3.1.64, FastExcel ^5.7, PHPWord ^1.4, FPDI ^2.0, PDFParser ^2.0; PHPUnit ^11.5.3, Pint ^1.24, Sail ^1.41.
- npm: Axios ^1.11, Laravel Vite Plugin ^2.0, Tailwind Typography ^0.5.19, Concurrently ^9.0.1, Laravel Echo ^2.3, Socket.IO Client ^4.8.3, SortableJS ^1.15.6, dotenv ^17.4.2.
- Production Docker, MariaDB/MySQL-compatible; queue, scheduler, socket overlays. PHPUnit SQLite :memory:, queue sync, cache/session array. WSL Ubuntu là môi trường phối hợp local; phiên bản hiện tại, Redis và payment [CHƯA XÁC NHẬN].

# 2. CẤU TRÚC THƯ MỤC LÕI

- `app/Modules/ModuleRegistry.php`: registry module.
- `app/Dossiers/`: engine hồ sơ dùng chung theo Pharma contract.
- `app/Providers/AppServiceProvider.php`: provider ứng dụng.
- `Modules/ModuleServiceProvider.php`: đăng ký module enabled, config, routes, resources, helpers, migrations, Livewire, Blade components, console.
- `Modules/<Module>/`: namespace PSR-4; provider hỗ trợ config/Config, routes/Routes, resources/Resources, database/migrations hoặc Database/Migrations, Livewire, Console, Helpers, View/Components hoặc Http/Components. Không khẳng định mọi module đều có đủ các thư mục này.
- `bootstrap/app.php`, `bootstrap/providers.php`: bootstrap, middleware, exceptions, providers.
- `routes/web.php`: fallback root; `routes/console.php`: console entry.
- `database/migrations/`: migration core; migration nghiệp vụ ưu tiên module sở hữu.
- `resources/views/`, `app/Http/Controllers/Demo/`: cấu trúc demo legacy theo standard; danh sách file hiện tồn tại [CHƯA XÁC NHẬN].
- `tests/Feature/`, `tests/Unit/`, `Modules/<Module>/Tests/`: kiểm thử theo phạm vi; `docs/modules/<Module>/`: contract/handoff.
- `Modules/Demo/resources/assets/`: asset module Demo đã rehome; `public/demo-assets/`: đường dẫn asset tương thích.

# 3. KIẾN TRÚC & QUY ƯỚC CODE

- Modular monolith, Service Layer theo nghiệp vụ; không duplicate domain logic giữa Admin, Website, ClientPortal. Không áp đặt Repository/DTO/Action pattern khi source chưa yêu cầu.
- PSR-4 App\\ và Modules\\; provider theo `<Module>ServiceProvider`; view namespace module gốc hoặc lowercase; Livewire alias `<module>.<kebab-case-path>`.
- Tách guard web/admin. Spatie middleware `role`, `permission`, `role_or_permission`; `client.application`, `client.feature`; Gate::before cho Super Admin. Không bypass authorization. FormRequest/inline validation, API JSON envelope và naming chi tiết [CHƯA XÁC NHẬN] theo từng feature.
- Admin UI đọc `.codex/standards/ADMIN_UI_STANDARD.md`; reuse layout `Admin::layouts.master` khi phù hợp, class-based Livewire, page Blade làm shell, không query DB trong Blade, pagination hữu hạn, confirmation và chống double-submit. Responsive desktop/tablet/iPhone.
- ClientPortal chỉ adapter/presentation; Auth sở hữu session/logout/linking; domain module không phụ thuộc ClientPortal để boot. Manifest actions đặt tại `features[*].actions`, không đặt ở navigation. PWA hero copy quản trị qua registry/settings, không hardcode Blade.
- Google Drive reuse System/GoogleDriveConnectionService; đọc skill và scheduler guides trước thay đổi, không tạo OAuth riêng.
- HTML demo: audit toàn bộ DOM/JS/data trước chuyển Blade; giữ ID, events, storage keys, export. Standard standalone cũ dùng controller/layout riêng, một GET UI chính, asset `public/demo-assets/{slug}`; Demo module hiện đã rehome nhiều demo, phải audit ownership trước chọn cấu trúc. Không tạo thư mục vật lý trùng URL UI. JSON server chỉ khi duyệt, validate, auth, throttle, chống traversal; không lưu secret phía browser.
- Major refactor: đọc `docs/GITHUB_COLLABORATION_WORKFLOW_REFACTOR_MODULE.md`, `docs/MODULE_REFACTOR_WORKFLOW.md`, MODULE.md và handoff; missing contract hoặc architecture drift phải giải quyết trước implementation. KEEP/REHOME/DELETE/QUARANTINE/DEFER theo evidence.

# 4. LƯỢC ĐỒ CƠ SỞ DỮ LIỆU & ELOQUENT RELATIONSHIPS

- Pharma: `pharma_medicines` → `pharma_medicine_variants` → `pharma_medicine_packages` (Medicine → SKU → package); không merge identity mơ hồ. Tên thuốc không đủ làm khóa giá.
- `pharma_price_lists`, `pharma_price_list_items`: global/customer; draft/active/inactive/archived; customer tham chiếu Partner; `manager_user_id`, `purpose_id`, `source_price_list_id`. Item có declared-price snapshot và `company_sale_price`, `actual_receivable_price`, `invoice_price` độc lập, không âm; company sale không vượt declared snapshot. Customer active → global active → NO_PRICE; không fallback declared price. Draft đã lưu giữ lựa chọn SKU, không tự reset theo source.
- `pharma_drug_bid_awards`, `pharma_drug_bid_award_sources`: Pharma sở hữu kết quả thầu nghiệp vụ; Muasamcong sở hữu acquisition/KQLCNT warehouse.
- `partners`, `partner_source_references`: Partner là master tổ chức/khách hàng; external identity unique `(source, external_id)`; province_code canonical không chứa mã BHXH.
- `pharma_official_import_batches`, `pharma_official_import_rows`: staging; `pharma_official_source_sync_batches`, `pharma_official_source_facilities`: mirror. Mirror identity `(source, external_id)`, raw_payload/payload_hash và source_details/details_hash/details_synced_at tách riêng. Queue QUEUED/RUNNING/COMPLETED/FAILED; chỉ province_complete có chứng minh đầy đủ mới stale unseen rows.
- `client_portal_settings`: core presentation; `client_portal_sync_requests`, `client_portal_public_shares`, `client_portal_price_list_exports`: Muasamcong adapter state theo contract; giữ tên bảng tương thích.
- Dossier engine dùng chung App/Dossiers sở hữu templates/items/instances/attachments/storage state; Pharma sở hữu validation GMP/GPLH, không tạo Medicine identity thứ hai.
- PK/FK chính xác, kiểu cột, index, softDeletes và tên phương thức Eloquent [CHƯA XÁC NHẬN]; phải đọc migrations/models trước sửa schema. Không suy diễn quan hệ vật lý từ quan hệ nghiệp vụ.

# 5. BẢN ĐỒ ROUTES & LUỒNG NGHIỆP VỤ CHÍNH

- Root fallback → ApplicationRootRedirectService::configuredRoute() → named route; non-root fallback 404. Health `/up`.
- ModuleServiceProvider → ModuleRegistry → enabled module → web routes hoặc prefix `/api` + middleware api. API endpoints cụ thể [CHƯA XÁC NHẬN].
- `/my-apps`, `/my-apps/account`, `/my-apps/settings`, `/apps/{application}*`, `/admin/client-apps*`: ClientPortal. PortalController/AccountController, ApplicationRegistry, ApplicationPermissionService, ClientPortalSettingsService; adapter gọi domain service. Middleware application/feature bảo vệ quyền tương ứng.
- `/admin/pharma/**`: Pharma Admin; `/apps/pharma/orders`: client orders; `/admin/pharma/drug-bid-awards`: award workspace; `/admin/pharma/official-facilities/bhxh`: lookup thủ công.
- Official import: XLSX/CSV → staging → validate/normalize → match/dedupe → preview → user chọn rows → Partner + PartnerSourceReference. Không ghi Partner trực tiếp từ upload/mirror.
- BHXH: user nhập CAPTCHA thủ công, chọn tỉnh và partition rõ ràng → một request → snapshot → explicit sync → PersistOfficialSourceSnapshotJob → mirror → staging → Partner. Không OCR/bypass/reuse CAPTCHA hoặc tự động lookup.
- Price List: draft → validate/PriceListManager → approval/activation riêng → resolver cho downstream; PriceListApprovalWorkflow xử lý ba giá độc lập theo handoff. Route/controller method chính xác cần audit.
- Demo: `/demo/quan-ly-dong-phuc-khach-san`, `/demo/quan-ly-thiet-bi-bao-tri`, `/demo/quan-ly-ban-hang-ca-phe`, `/demo/bao-cao-cong-viec-hang-ngay`, `/demo/bao-cao-quan-tri-doanh-nghiep`; module routes/asset allowlist, localStorage, dataset API khi được phép. Giữ URL cũ.

# 6. CÁC MODULE ĐÃ HOÀN THÀNH & ĐANG ỔN ĐỊNH

- Contract xác nhận ClientPortal active; Auth, Partner, Pharma, Muasamcong có ownership rõ. Demo transitional. Không đủ bằng chứng xác nhận tất cả module đã hoàn thành hoặc đang chạy ổn production.
- Bảo vệ Medicine/SKU identity, Price List v2, Partner master, KQLCNT warehouse, Auth guards, ClientPortal adapter boundary, Demo storage/URL/DOM contracts.
- Handoff ghi nhận một số batch Demo và Pharma từng TEST/UI PASS; đây là evidence lịch sử, không phải PASS cho main hiện tại. PR #386 có ghi nhận merge readiness, không suy ra trạng thái merge từ handoff.

# 7. TRẠNG THÁI HIỆN TẠI, BUG ĐÃ BIẾT & NỢ KỸ THUẬT

- Pharma handoff 2026-11-13: optional module migration core từng chạy khi bảng `pharma_medicine_excel_profiles` chưa tồn tại; fix guard và migration Pharma-owned cho owner_guard 64 ký tự. Test `tests/Feature/Pharma/OptionalExcelProfileMigrationContractTest.php`.
- Docker test target riêng, compose.test.yaml, dev dependencies, SQLite memory, không mount host .env; handoff ghi warning thiếu .env trong test image, đã thêm file rỗng riêng target test, retest pending tại checkpoint đó.
- Price list approval ba giá, audit before/after; test `tests/Feature/ClientApps/PharmaPriceListApprovalThreePricesContractTest.php`.
- ClientPortal permission catalog từng thiếu 13 product actions và 4 KQLCNT actions do đặt dưới navigation thay vì features; test `PharmaWebRoleActionCatalogContractTest.php`, `PharmaKqlcntWebRolePermissionCatalogTest.php` trong tests/Feature/ClientApps. Không tự grant quyền.
- Demo rehome theo phase, một số JS tự dựng sidebar nên defer Blade sidebar; asset route có nguy cơ stale static files bypass Laravel. Incident Nginx 301→403 do thư mục public trùng route. Không xóa untracked.
- Production incident lịch sử: ONLY_FULL_GROUP_BY tại DrugBidAwardService::getResultGroupsPaginated() và DrugBidAward/Index.php::dashboardMetrics(); docs ghi PR #217/#218 đã fix. OPcache validate_timestamps từng Off; không tự reload.
- Baseline Pharma lịch sử 231 passed/1940 assertions với PHP 8.4.24, SQLite 3.45.1; SQLite 3.43.2 từng thiếu CONCAT(). Không coi là kết quả hiện tại.
- Branch/PR đang mở, file thay đổi gần nhất toàn repo, bug chưa đóng và trạng thái production hiện tại [CHƯA XÁC NHẬN]. Handoff có thể stale; đối chiếu GitHub trước tiếp tục.

# 8. LỘ TRÌNH TIẾP THEO (NEXT STEPS)

- Thứ tự đề xuất, chưa phải roadmap được phê duyệt: (1) xác minh main/PR/handoff của module được chọn; (2) xác minh focused tests và acceptance còn pending; (3) xử lý drift/bug có bằng chứng; (4) regression liên quan và UI; (5) cập nhật handoff, PR review, xin phép merge; (6) post-merge acceptance. Production enablement là phê duyệt riêng.
- Không tự đặt MR/phase hoặc ưu tiên module mới. Nếu chưa xác định next authorized step, ghi NOT DETERMINED. Tiếp tục chat bằng `Áp dụng docs/chuyen_chat.md`, `Module: <Module>`, `Mục tiêu hiện tại: HANDOFF`.

# 9. CÁC FILE XƯƠNG SỐNG CẦN GIỮ NGUYÊN THAM CHIẾU

1. `docs/GITHUB_COLLABORATION_WORKFLOW.md`
2. `docs/chuyen_chat.md`
3. `docs/PRODUCTION_DEBUG_PROMPT.md`
4. `.codex/standards/ADMIN_UI_STANDARD.md`
5. `Modules/ModuleServiceProvider.php`
6. `bootstrap/app.php`
7. `bootstrap/providers.php`
8. `routes/web.php`
9. `docs/modules/<Module>/MODULE.md`
10. `docs/modules/<Module>/COLLABORATION_HANDOFF.md`

Đọc thêm theo task: ClientPortal/PWA_AI_WORKFLOW.md dưới docs/modules; docs/PWA_EXTERNAL_FILE_HANDOFF.md; docs/HTML_DEMO_STANDARD.md; docs/HTML_DEMO_BLADE_WORKFLOW.md; docs/DOCKER_DEVELOPMENT_TESTING.md; docs/GOOGLE_DRIVE_AND_SCHEDULER_REUSE_GUIDE.md; docs/GOOGLE_DRIVE_SCHEDULER_PROMPT_GUIDE.md; .codex/skills/google-drive-upload/SKILL.md.

Source `routes/web.php` (bỏ dòng trống cuối):

```php
<?php

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;
use Modules\System\Services\ApplicationRootRedirectService;

// All Demo UI, dataset, asset and menu routes are registered by Modules/Demo.

Route::fallback(function (Request $request) {
    if ($request->path() === '/') {
        $routeName = app(ApplicationRootRedirectService::class)->configuredRoute();

        return redirect()->route($routeName);
    }

    abort(404);
});
```

Service/Controller mẫu đầy đủ [CHƯA XÁC NHẬN]; không tạo source giả. Nguồn snapshot: composer.json, package.json, phpunit.xml, bootstrap/app.php, bootstrap/providers.php, routes/web.php, Modules/ModuleServiceProvider.php, workflow, production prompt, chuyen_chat, HTML standard, MODULE.md/handoff của Pharma, ClientPortal, Demo (một số tài liệu dài chỉ audit phần trích). Không có lịch sử chat đầy đủ.

# 10. QUY TRÌNH DEBUG & TEST TRONG DỰ ÁN

- Đọc main mới nhất, source/tests/handoff, audit read-only, root cause, plan và phê duyệt thay đổi lớn; branch riêng từ main, không Git worktree/force push. Batch code/tests/docs; không sửa main trực tiếp.
- Local commands tham khảo: `git fetch origin`, `git switch <branch>`, `git pull --ff-only`, `git status --short`, `php artisan test <focused-test-path>`, `php artisan test Modules/<Module>/Tests`, `php artisan route:list`, `php artisan migrate:status`, `php artisan module:migration-status Pharma`, `npm run build`. Chỉ migrate/seed/cache mutation khi xác nhận môi trường và phạm vi; seed đặc thù [CHƯA XÁC NHẬN].
- Focused FAIL → dừng, phân loại source/test/runtime/database/cache/permission. Focused PASS → regression đúng scope theo canonical workflow; cross-module khi dependency bị ảnh hưởng; full suite chỉ khi có lý do hệ thống. chuyen_chat có hướng dẫn module regression sau merge, đối chiếu canonical gate trước áp dụng.
- Docker test tham khảo từ handoff: `docker compose -p laravel-app-dev -f compose.yaml -f compose.test.yaml --profile test run --rm --no-deps test ...`; đọc guide trước build/run. Không cài dev dependencies vào production.
- UI acceptance do user xác nhận, desktop/tablet/iPhone, CRUD, permissions, loading/error, refresh, console, overflow, localStorage/import/export nếu có. Không đổi UI chỉ để test PASS.
- Git tracked clean, cập nhật handoff, PR review, refresh handoff, merge chỉ khi user đồng ý; đồng bộ main và xác minh commit. Không tự deploy.
- Production: đọc docs/PRODUCTION_DEBUG_PROMPT.md từ main và docs/production-tnv.md khi TNV, cùng production operations/runtime/guardrails. Chọn project trước; không áp dụng TNV cho NTD. TNV Artisan qua `./run-docker-artisan.sh` từ host project theo docs. Phân biệt host/image/container/mount. Read-only checkpoint, đúng số lệnh, chờ output; log theo thời điểm, xác định root cause trước mutation. Không tự restart/rebuild/migrate, sửa Nginx/.env/SQL mode, xóa volume/untracked, reset hard hoặc clean. Mọi mutation cần phê duyệt, rollback và verify HTTP/UI/log/health. Không chứa hoặc dump secrets.
- Tài liệu này không xác nhận test/UI PASS mới, không xác nhận deployment; dùng source hiện tại làm nguồn chuẩn.
