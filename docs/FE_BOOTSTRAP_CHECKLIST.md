# FE Bootstrap Checklist (30-60 Minutes)

Muc tieu: Onboard nhanh thanh vien moi vao du an FE enterprise theo structure da thong nhat, khong bao gom FE test setup.

## Cach dung

- Timebox tong: 30-60 phut.
- Tick tung muc theo thu tu.
- Neu qua 60 phut ma chua xong, tao issue de track blocker.

## 0) Pre-check (3-5 phut)

- [ ] Da cai Node LTS (khuyen nghi >= 20).
- [ ] Da cai npm (hoac pnpm/yarn theo team standard).
- [ ] Da clone repo va checkout dung branch.
- [ ] Da doc file FE_STRUCTURE_INSTRUCTIONS.md.

## 1) Khoi dong du an (5-8 phut)

- [ ] Chay `npm install`.
- [ ] Chay `npm run dev` va mo du an tren local.
- [ ] Xac nhan app render duoc trang mac dinh.
- [ ] Xac nhan khong co runtime error blocking trong console.

## 2) Verify quality baseline (5-8 phut)

- [ ] Chay `npm run -s tsc` pass.
- [ ] Chay `npm run lint` pass.
- [ ] Neu co format check: `npm run format:check` pass.
- [ ] Neu fail, note nhanh nguyen nhan va cach xu ly trong issue.

## 3) Hieu structure codebase (8-12 phut)

- [ ] Nam duoc vai tro cac thu muc: `api/`, `features/`, `pages/`, `routes/`, `translations/`, `components/`.
- [ ] Hieu pattern 1 API resource gom 5 file: `types.ts`, `requests.ts`, `queries.ts`, `hooks.ts`, `index.ts`.
- [ ] Hieu `queryStore` duoc dung cho invalidation cross-resource.
- [ ] Hieu quy tac route guard (`beforeLoad`) va UI permission check.

## 4) Vertical slice walkthrough (10-15 phut)

Chon 1 flow don gian (vi du: list -> mo detail -> edit -> save) va verify:

- [ ] Route vao page dung va co guard permission.
- [ ] Page render feature chinh dung.
- [ ] Feature goi hook data dung (query/mutation).
- [ ] Form validation dung schema (react-hook-form + valibot).
- [ ] i18n key dung namespace domain, khong hard-code text quan trong.
- [ ] Toast/message loi-thanh cong dung key tu `error.json` / `success.json`.

## 5) A11y + UX can ban (3-6 phut)

- [ ] Form controls co association `label` - `input` (`htmlFor`/`id`).
- [ ] Button/action quan trong co state disable/loading ro rang.
- [ ] Empty state cua table/list hien thi ro y nghia.
- [ ] Cac action bi an khi khong du permission.

## 6) Definition of done mini (3-5 phut)

- [ ] PR nho dau tien dat duoc: typecheck + lint pass.
- [ ] API typing khop contract backend o phan da cham.
- [ ] Khong de lai TODO critical trong file vua sua.
- [ ] Co note ngan trong PR mo ta da verify gi.

## 7) Kickstart task cho thanh vien moi (5-10 phut)

Chon 1 task nho de "warm-up":

- [ ] Them 1 translation key domain va su dung dung cho UI.
- [ ] Sua 1 form field theo dung pattern schema + typed default values.
- [ ] Sua 1 query invalidation theo `queryStore`.
- [ ] Them/hoan thien permission visibility cho 1 button/action.

## 8) Blocker template (su dung ngay khi bi ket)

Dung mau sau trong issue/Slack:

```md
[Onboarding blocker]

- Context: (page/feature dang lam)
- Command da chay: (vd: npm run -s tsc)
- Error chinh: (1-2 dong)
- Da thu: (toi da lam gi)
- Can support: (backend contract / permission / i18n / build env)
```

## 9) Ket qua mong doi sau 30-60 phut

- [ ] Chay duoc du an local.
- [ ] Qua baseline quality commands.
- [ ] Hieu du pattern de bat dau code an toan.
- [ ] Co commit/PR nho dau tien theo dung convention.

---

Owner goi y cap nhat checklist: Tech Lead FE.
Tan suat review checklist: 2-4 tuan/lan hoac sau moi dot doi pattern lon.
