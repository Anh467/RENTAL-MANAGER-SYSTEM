# TroHub - Quan ly phong tro da nha (React + .NET 10)

Ung dung web quan ly nhieu phong tro cung luc, toi uu cho chu tro non-tech:

- Tao hoa don thang tu dong (tien phong, dien, nuoc, phi khac)
- Gui thong bao qua Zalo theo huong an toan chinh sach
- Tu dong tao QR thanh toan theo hoa don
- Doi soat giao dich de biet da thanh toan hay chua

## 1. Muc tieu san pham

- Dung duoc tren dien thoai cho chu tro
- Giam thao tac thu cong moi thang
- Khong can dev can thiep van hanh tung chu tro
- Co lo trinh tu MVP chi phi thap den ban tu dong hoan toan

## 2. Stack ky thuat

### Frontend

- React 19
- TypeScript
- Vite
- TailwindCSS (hoac MUI neu can admin-heavy)
- TanStack Query
- React Router

### Backend

- .NET 10 (ASP.NET Core Web API)
- EF Core 10
- PostgreSQL (khuyen nghi) hoac SQL Server
- Hangfire/Quartz cho job dinh ky
- Serilog cho logging

### Ha tang

- Docker + Docker Compose (local)
- Deploy: Render/Fly.io/Azure/App Service
- Object storage (neu luu anh QR): S3-compatible

### Tich hop ngoai

- Zalo:
  - MVP: ban tu dong (copy noi dung + mo Zalo de gui)
  - Nhanh cap: OA API/ZNS (theo chinh sach Zalo)
- Thanh toan:
  - VietQR dong do he thong tao
  - Ho tro QR ngan hang rieng do chu tro upload (optional)

## 3. Mo hinh trien khai de toi uu chi phi

### Giai doan MVP (khuyen nghi de vao thi truong nhanh)

- Chu tro tu nhap thong tin phong + nguoi thue
- He thong tao hoa don va QR tung phong
- He thong tao mau tin nhan Zalo san
- Chu tro bam "Copy" va gui tren Zalo ca nhan
- Doi soat thanh toan bang import sao ke CSV

Ket qua:

- Chi phi van hanh rat thap
- Khong vi pham chinh sach nen tang
- Non-tech van dung de

### Giai doan tu dong hoa cao

- Chuyen sang Zalo OA API/ZNS
- Nhan webhook giao dich tu doi tac/ngan hang
- Tu dong update trang thai thanh toan real-time

## 4. Kien truc tong quan

```text
React Web (chu tro) --> ASP.NET Core API --> PostgreSQL
                                                         |                |
                                                         |                --> Billing + Payment data
                                                         |
                                                         --> Job Scheduler (tao hoa don thang)
                                                         --> Message Template Engine (Zalo text)
                                                         --> QR Generator (VietQR)
                                                         --> Reconciliation Engine (CSV/API webhook)
```

## 5. Nhom tinh nang chinh

### 5.1 Quan ly tai san cho thue

- Quan ly nhieu nha tro
- Moi nha tro co nhieu phong
- Moi phong co thong tin gia, trang thai, nguoi thue

### 5.2 Quan ly nguoi thue

- Ho ten, so dien thoai, CCCD (optional)
- Ngay vao o, ngay ket thuc hop dong
- Muc coc

### 5.3 Chot so va tinh hoa don

- Chot chi so dien, nuoc theo thang
- Tinh tong tien theo cong thuc cau hinh
- Tao invoice code duy nhat

### 5.4 Gui thong bao

- Sinh noi dung thong bao day du
- Ban tu dong qua Zalo ca nhan
- San sang chuyen sang OA/ZNS sau nay

### 5.5 QR thanh toan

- Tu dong sinh QR co so tien + noi dung chuyen khoan
- Noi dung chua ma hoa don de doi soat
- Optional: chu tro upload QR ngan hang rieng

### 5.6 Doi soat thanh toan

- Mode A: import CSV sao ke va tu dong match
- Mode B: webhook/API (neu co) de auto xac nhan
- Cac giao dich lech tien/sai noi dung vao hang doi xu ly

## 6. Thiet ke du lieu (goi y)

### Bang chinh

- Landlords
- Properties
- Rooms
- Tenants
- Contracts
- MeterReadings
- Invoices
- InvoiceItems
- PaymentAccounts
- PaymentQRCodes
- PaymentTransactions
- PaymentAllocations
- NotificationLogs

### Quy tac khoa

- Tenant thuoc 1 Room tai 1 thoi diem (theo Contract)
- Invoice gan voi Room + BillingPeriod
- PaymentTransaction match theo ReferenceCode + Amount
- 1 PaymentTransaction co the phan bo cho nhieu Invoice qua PaymentAllocations

## 7. Quy tac ma hoa don va noi dung chuyen khoan

- ReferenceCode dang ngan, de doc, duy nhat
- Vi du: `TR202605-P203-0007`
- Noi dung chuyen khoan de xuat:
  - `TRO TR202605-P203-0007`

Quy tac doi soat:

- Exact match reference + amount -> Paid
- Match reference, sai amount -> Partial/Overpaid
- Khong co reference -> Unmatched

## 8. Luong nghiep vu thang

1. Chu tro chot so dien nuoc tung phong
2. He thong tinh bill tu dong
3. He thong tao QR + noi dung thong bao
4. Chu tro bam gui Zalo (MVP) hoac he thong gui OA (phase 2)
5. Nguoi thue chuyen khoan
6. He thong doi soat va cap nhat trang thai

## 9. API design (mau)

### Auth

- `POST /api/auth/register`
- `POST /api/auth/login`

### Rooms/Tenants

- `GET /api/properties/{propertyId}/rooms`
- `POST /api/rooms`
- `POST /api/tenants`

### Billing

- `POST /api/invoices/generate-monthly`
- `GET /api/properties/{propertyId}/invoices?period=2026-05`
- `POST /api/invoices/{invoiceId}/mark-sent`

### QR/Payment

- `POST /api/invoices/{invoiceId}/generate-qr`
- `POST /api/payments/import-statement`
- `POST /api/payments/webhook` (phase 2)

### Notification

- `POST /api/notifications/{invoiceId}/compose-zalo`
- `POST /api/notifications/{invoiceId}/send-oa` (phase 2)

Ghi chu tenant-scope:

- Moi endpoint doc/ghi du lieu nghiep vu phai scope theo `LandlordId` lay tu token.
- `propertyId`, `roomId`, `invoiceId` tu client chi duoc xu ly sau khi da verify thuoc landlord dang dang nhap.

## 10. Muc Zalo can biet

- Khong gui auto on dinh tu Zalo ca nhan qua API public
- Neu can gui auto chuan, dung Zalo OA API/ZNS
- MVP nen theo huong ban tu dong de an toan va tiet kiem

## 11. Onboarding non-tech (khong can dev can thiep)

1. Tao tai khoan
2. Tao nha tro + phong
3. Them nguoi thue
4. Cau hinh nhan tien:
   - Cach A: he thong tao VietQR dong
   - Cach B: upload QR ngan hang rieng
5. Chot bill thang dau tien bang wizard

Luu y UX:

- Nut hanh dong lon, tu ro rang
- Danh sach trang thai de hieu: Chua gui / Da gui / Da thanh toan / Lech tien
- Co huong dan trong tung man hinh

## 12. Cau truc source de xay dung

```text
trohub/
    frontend/               # React app
    backend/                # ASP.NET Core .NET 10 API
    infrastructure/         # docker, ci, scripts
    docs/
        adr/                  # architecture decision records
```

## 13. Ke hoach implement 4 tuan

### Tuan 1

- Scaffold React + .NET 10
- Auth + CRUD nha tro/phong/nguoi thue
- DB migration ban dau

### Tuan 2

- Meter reading + invoice engine
- Generate invoice code
- Dashboard cong no co ban

### Tuan 3

- VietQR generator
- Zalo message composer (copy/send flow)
- Notification log

### Tuan 4

- Import sao ke + reconciliation
- Hardening, logging, role/permission
- UAT voi 1-2 chu tro that

## 14. Local setup (goi y)

### Yeu cau

- Node.js LTS
- .NET 10 SDK (preview neu chua GA)
- Docker Desktop

### Chay local

```bash
# frontend
cd frontend
npm install
npm run dev

# backend
cd backend
dotnet restore
dotnet run
```

## 15. Bien moi truong quan trong

### Backend

- `ConnectionStrings__Default`
- `Jwt__Issuer`
- `Jwt__Audience`
- `Jwt__SigningKey`
- `Storage__Endpoint`
- `Storage__AccessKey`
- `Storage__SecretKey`

### Integrations

- `Zalo__Mode` (`manual` | `oa`)
- `Zalo__OaAccessToken` (phase 2)
- `Payments__ReconciliationMode` (`csv` | `webhook`)

## 16. Bao mat va tuan thu

- Ma hoa du lieu nhay cam
- Audit log cac hanh dong quan trong
- Phan quyen theo landlord account
- Khong tu dong hoa theo cach vi pham chinh sach nen tang

## 17. KPI cho MVP

- < 3 phut de chot 1 dot bill cho 20 phong
- > 90% giao dich match tu dong khi dung dung cu phap
- Giam > 50% thoi gian nhac phi so voi lam thu cong

## 18. Quyet dinh san pham khuyen nghi

- Bat dau bang `manual-zalo + auto-qr + csv-reconciliation`
- Khi co traction, nang cap sang `oa-zns + webhook-realtime`

## 19. Backlog trien khai theo Epic -> User Story (MVP den hoan chinh)

Muc nay dung de dua vao Jira/Azure DevOps theo dung format EPC -> US.

### Giai doan 1 - MVP (ra duoc ban dung that)

#### EPC-01: Auth va quan ly chu tro

- US-01.1: Dang ky tai khoan chu tro
  - AC:
    - Dang ky bang email + mat khau
    - Nhan duoc JWT token sau login
    - Co man hinh quen mat khau
- US-01.2: Cap nhat profile chu tro
  - AC:
    - Luu ten, so dien thoai, dia chi lien he
    - Validate du lieu bat buoc

#### EPC-02: Quan ly nha tro, phong, nguoi thue

- US-02.1: Tao/sua/xoa nha tro
  - AC:
    - Moi tai khoan co the tao nhieu nha tro
    - Khong xem duoc du lieu cua tai khoan khac
- US-02.2: Tao/sua/xoa phong
  - AC:
    - Co gia phong mac dinh
    - Co trang thai phong trong/dang thue
- US-02.3: Quan ly nguoi thue va hop dong
  - AC:
    - Luu ngay vao o, tien coc, ngay ket thuc
    - Moi phong chi co 1 hop dong active tai 1 thoi diem

#### EPC-03: Chot so va tao hoa don thang

- US-03.1: Nhap chi so dien/nuoc theo thang
  - AC:
    - Co ky bill (YYYY-MM)
    - Khong cho nhap nho hon ky truoc
- US-03.2: Tinh tien va tao invoice
  - AC:
    - Tinh duoc tien phong + dien + nuoc + phi khac
    - Sinh invoice code duy nhat
    - Co trang thai Draft/Final
    - Dat unique `(RoomId, BillingPeriod)` va tra loi 409 neu trung khi request song song
    - Endpoint generate bill ho tro `Idempotency-Key`

#### EPC-04: Thong bao Zalo ban tu dong

- US-04.1: Tao noi dung tin nhan theo mau
  - AC:
    - Noi dung co ten nguoi thue, phong, tong tien, han thanh toan
    - Co ma tham chieu thanh toan
- US-04.2: Copy nhanh de gui Zalo ca nhan
  - AC:
    - Co nut Copy message
    - Co nut mo nhanh Zalo Web
    - Co log da copy/da gui thu cong

#### EPC-05: VietQR va doi soat CSV co ban

- US-05.1: Tao QR theo tung hoa don
  - AC:
    - QR co amount + transfer content
    - Hien thi duoc anh QR tren man invoice
- US-05.2: Import sao ke CSV
  - AC:
    - Parse duoc format CSV pho bien
    - Match theo reference + amount
    - Ho tro map 1 giao dich vao nhieu invoice qua PaymentAllocations
    - Danh dau Paid cho invoice match exact

### Giai doan 2 - Product hoan thien cho van hanh on dinh

#### EPC-06: Reconciliation nang cao

- US-06.1: Xu ly giao dich sai/le
  - AC:
    - Co hang doi Unmatched, Partial, Overpaid
    - Cho phep map thu cong vao invoice
- US-06.2: Quy tac match thong minh
  - AC:
    - Ho tro match mo rong theo so tien + so phong + ngay
    - Co do tin cay (confidence score)

#### EPC-07: Nhac no va dashboard cong no

- US-07.1: Dashboard tong quan
  - AC:
    - Tong no theo nha tro, phong, ky bill
    - Loc theo trang thai thanh toan
- US-07.2: Nhac no lan 2/3
  - AC:
    - Tao noi dung nhac no tu dong theo template
    - Co lich su nhac no

#### EPC-08: Onboarding non-tech tu phuc vu

- US-08.1: Wizard tao du lieu ban dau
  - AC:
    - 4 buoc: Nha tro -> Phong -> Nguoi thue -> Cau hinh thanh toan
    - Hoan tat trong <= 10 phut cho 10 phong
- US-08.2: Import Excel danh sach phong/nguoi thue
  - AC:
    - Co file mau
    - Bao loi theo dong khi import sai

#### EPC-09: Bao cao va xuat du lieu

- US-09.1: Xuat bao cao thang
  - AC:
    - Export CSV/PDF danh sach bill
    - Co doanh thu da thu/chua thu
- US-09.2: Lich su giao dich
  - AC:
    - Tim kiem theo nguoi thue, phong, ma giao dich

### Giai doan 3 - Tu dong hoa cao (scale)

#### EPC-10: Tich hop Zalo OA API/ZNS

- US-10.1: Cau hinh OA trong he thong
  - AC:
    - Luu token an toan
    - Kiem tra ket noi thanh cong
- US-10.2: Gui thong bao tu dong theo template
  - AC:
    - Batch send theo ky bill
    - Luu send result va ma loi

#### EPC-11: Webhook/API giao dich real-time

- US-11.1: Nhan webhook giao dich
  - AC:
    - Verify chu ky webhook
    - Idempotent theo `ProviderTransactionId`
    - Reject replay event theo `eventId` va `timestamp window`
- US-11.2: Tu dong cap nhat thanh toan
  - AC:
    - Invoice duoc cap nhat Paid trong <= 30 giay
    - Co thong bao cho chu tro khi doi soat that bai

#### EPC-12: Da tenant va phan quyen nang cao

- US-12.1: Them nhan vien quan ly
  - AC:
    - Role Owner/Manager/Viewer
    - Phan quyen theo nha tro
- US-12.2: Audit log day du
  - AC:
    - Ghi log cac hanh dong quan trong: tao bill, sua bill, match giao dich

## 20. Uu tien implement de tranh vo tran

Lam theo thu tu sau:

1. EPC-01 -> EPC-02 -> EPC-03 (xuong duoc bill)
2. EPC-05 + EPC-04 (thu tien va gui thong bao)
3. EPC-07 + EPC-08 (de non-tech van hanh duoc)
4. EPC-06 + EPC-09 (on dinh nghiep vu)
5. EPC-10 -> EPC-11 -> EPC-12 (scale va tu dong hoa cao)

## 21. Mapping sprint goi y (8 sprint)

- Sprint 1: EPC-01
- Sprint 2: EPC-02
- Sprint 3: EPC-03
- Sprint 4: EPC-04 + US-05.1
- Sprint 5: US-05.2 + EPC-07
- Sprint 6: EPC-08 + EPC-09
- Sprint 7: EPC-06
- Sprint 8: EPC-10 (pilot)

Sau sprint 8 moi quyet dinh dau tu EPC-11/EPC-12 theo traction.

## 22. Security va cac van de lon can chan tu dau

Muc tieu: khong chi tranh loi bao mat, ma con tranh loi nghiep vu gay mat tien, mat du lieu, hoac doi soat sai.

### 22.1 SQL Injection

Rui ro:

- Ke tan cong chen cau SQL vao input de doc/sua/xoa du lieu

Cach ngan chan trong .NET + EF Core:

- Luon dung LINQ/EF Core query, tranh raw SQL neu khong can thiet
- Neu bat buoc dung SQL tho, chi dung parameterized query
- Khong noi chuoi truc tiep vao SQL
- Validate input boundary: do dai, format, whitelist ky tu

Checklist implement:

- Khong su dung `FromSqlRaw` voi string concat
- Neu dung `FromSqlInterpolated`/`ExecuteSqlInterpolated`, review ky source
- Bat logging query loi, khong log PII day du

### 22.2 Broken Authentication va session/token theft

Rui ro:

- Lo JWT, token het han khong duoc revoke, brute force login

Cach ngan chan:

- JWT ngan han (vi du 15-30 phut) + refresh token rotation
- Luu refresh token da hash trong DB
- Khoa tai khoan tam thoi sau N lan login sai
- Bat buoc mat khau manh + optional 2FA cho owner lon
- HTTPS only, secure headers, CORS dung domain

Checklist implement:

- Access token khong luu localStorage neu co lua chon an toan hon
- Cookie neu dung phai co HttpOnly + Secure + SameSite
- Co endpoint revoke refresh token

### 22.3 Broken Authorization (IDOR, xem du lieu nha tro khac)

Rui ro:

- User A goi API voi roomId cua user B va doc/sua du lieu

Cach ngan chan:

- Moi query phai filter theo `LandlordId` tu token
- Khong tin id tu client gui len
- Policy-based authorization cho Owner/Manager/Viewer

Checklist implement:

- Integration test bat buoc: user khac khong truy cap duoc invoice/property
- Khong co endpoint nao tra du lieu khong kem tenant scope

### 22.4 Race condition va double-processing (van de lon)

Rui ro:

- Bam "Tao hoa don" 2 lan tao trung invoice
- Webhook giao dich gui lai nhieu lan dan den ghi nhan thu tien nhieu lan
- 2 admin cung sua trang thai bill cung luc gay data sai

Cach ngan chan:

- Dat unique constraint trong DB:
  - `(RoomId, BillingPeriod)` unique cho invoice
  - `ProviderTransactionId` unique cho giao dich den
- Dung transaction + optimistic concurrency (`RowVersion`)
- Thiet ke API idempotent voi `Idempotency-Key`
- Dung distributed lock cho job generate monthly bill

Checklist implement:

- Co bang `ProcessedWebhookEvents` de bo qua event trung
- Moi command quan trong (generate bill, mark paid) deu co idempotency strategy

### 22.5 Insecure webhook (gia mao callback)

Rui ro:

- Ke tan cong goi fake webhook bao da thanh toan

Cach ngan chan:

- Verify chu ky HMAC (shared secret)
- Verify timestamp va replay window (vi du <= 5 phut)
- Idempotent theo event id
- Gioi han IP neu nha cung cap ho tro

Checklist implement:

- Reject webhook thieu chu ky
- Luu full audit event (masked) de forensic

### 22.6 XSS, CSRF, va input nguy hiem tu frontend

Rui ro:

- Script doc hai chen vao truong ten nguoi thue/ghi chu

Cach ngan chan:

- React mac dinh escape HTML, khong dung `dangerouslySetInnerHTML` neu khong can
- Sanitize rich text neu co editor
- CSRF token neu dung auth bang cookie
- Content-Security-Policy (CSP) ro rang

Checklist implement:

- Security headers: CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy
- Khong render lai input nguoi dung duoi dang HTML tho

### 22.7 Du lieu nhay cam, PII va thong tin thanh toan

Rui ro:

- Lo CCCD, SDT, sao ke, thong tin giao dich

Cach ngan chan:

- Ma hoa du lieu nhay cam at rest
- TLS cho in-transit
- Role-based masking (Viewer khong thay full thong tin)
- Data retention policy (xoa/an danh du lieu cu)

Checklist implement:

- Log masking cho SDT/CCCD/tai khoan ngan hang
- Backup ma hoa va test restore dinh ky

### 22.8 File upload (CSV/PDF/QR image) va malware

Rui ro:

- Upload file doc hai, file qua lon gay DoS

Cach ngan chan:

- Whitelist MIME type va extension
- Gioi han kich thuoc file
- Rename file server-side, khong dung ten file nguoi dung
- Quet malware neu co the

Checklist implement:

- Tach bucket upload private
- File download qua signed URL ngan han

### 22.9 DoS, rate limiting, va abuse protection

Rui ro:

- Spam login/API import lam sap he thong

Cach ngan chan:

- Rate limit theo IP + theo user
- Queue cho tac vu nang (import sao ke, batch compose)
- Timeouts, circuit breaker cho external API

Checklist implement:

- Endpoint nhay cam (auth, webhook, import) phai co rate limit rieng
- Co alert neu vuot nguong 5xx/latency

### 22.10 Logic bugs nghiep vu (nguy hiem hon bug ky thuat)

Rui ro:

- Tinh sai tien, map nham giao dich, over-write bill da chot

Cach ngan chan:

- Rule engine ro rang, test du lieu bien (edge cases)
- Bill da `Final` thi khong cho sua truc tiep, chi cho tao adjustment
- Double approval cho hanh dong huy bill/mark paid thu cong

Checklist implement:

- Test case cho: thieu tien, du tien, sai reference, 1 giao dich tra nhieu bill
- Audit trail bat buoc cho thao tac tai chinh

## 23. Kien truc ky thuat de giam race condition va sai lech doi soat

### 23.1 Database constraints bat buoc

- Unique: `(RoomId, BillingPeriod)` tren Invoices
- Unique: `ReferenceCode` tren Invoices
- Unique: `ProviderTransactionId` tren PaymentTransactions
- Check constraint: `Amount >= 0`

### 23.2 Idempotency pattern

- Client gui `Idempotency-Key` cho cac lenh ghi quan trong
- Server luu key + ket qua trong bang `IdempotencyRecords`
- Scope key theo `(LandlordId, Endpoint, IdempotencyKey)` de tranh dung cheo context
- Luu them request hash (payload canonicalized); neu cung key nhung khac payload thi tra 409
- Dat TTL cho key (vi du 24h) va co job cleanup
- Neu key da ton tai va payload giong nhau, tra lai ket qua cu, khong xu ly lai

### 23.3 Outbox pattern cho su kien

- Khi update invoice/payment, ghi event vao `OutboxMessages` trong cung transaction
- Worker doc outbox va gui thong bao/log tiep
- Tranh truong hop update DB thanh cong nhung gui thong bao that bai

### 23.4 Concurrency control

- Entity tai chinh dung `RowVersion`
- Update co dieu kien version, neu xung dot thi tra 409
- UI buoc refresh va xac nhan lai

## 24. Bo test toi thieu truoc khi go-live

### 24.1 Security tests

- Fuzz input cho endpoint tim kiem/loc
- Thu SQLi payload vao cac truong text
- Thu IDOR bang token user khac tenant
- Thu replay webhook voi cung event id

### 24.2 Reliability tests

- Bam 2 request generate invoice song song cho cung room
- Gui webhook trung 2-5 lan
- Import cung 1 file sao ke 2 lan
- Test rollback khi loi giua transaction

### 24.3 Business integrity tests

- Kiem tra tong tien invoice = tong items
- Kiem tra mark paid chi khi du dieu kien
- Kiem tra trang thai bill transition hop le

## 25. Van hanh production an toan

- Co monitoring: error rate, webhook fail rate, unmatched transaction rate
- Co canh bao real-time khi webhook verify fail tang bat thuong
- Co runbook su co: cach khoa tenant, rollback batch, khoi phuc backup
- Co quy trinh rotate secret (JWT key, webhook secret, storage key)

## 26. Definition of Done (DoD) cho cac story tai chinh

Story lien quan invoice/payment chi duoc xem la done khi:

1. Co unit test + integration test cho thanh cong va that bai
2. Co idempotency va DB constraint phu hop
3. Co audit log cho hanh dong ghi
4. Co telemetry de truy vet su co
5. Da test race condition co ban (song song it nhat 2 request)

---

Neu ban muon, buoc tiep theo minh co the tao san skeleton source code:

- `frontend` (React + TS + Vite)
- `backend` (.NET 10 Web API + EF Core)
- bo API mau cho invoice, QR, reconciliation
