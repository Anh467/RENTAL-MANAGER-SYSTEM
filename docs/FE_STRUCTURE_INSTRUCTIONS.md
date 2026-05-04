# FE Project Structure Instructions (No FE Test)

## 1) Muc tieu

Tai su dung bo khung cho cac du an Frontend enterprise tuong tu project hien tai:

- React + TypeScript + Vite
- TanStack Query + TanStack Router
- Typed API layer
- Feature-first + reusable UI components
- Co i18n, validation, permissions
- Khong bao gom FE test

## 2) Tech stack de xai

- Core: react, react-dom, typescript, vite
- Data: @tanstack/react-query
- Routing: @tanstack/react-router
- Form + validation: react-hook-form, valibot, @hookform/resolvers
- i18n: i18next, react-i18next
- HTTP: axios
- UI utils: clsx, tailwind-merge
- Notifications: sonner

## 3) Folder structure chuan

Dung cau truc nay trong `src/`:

```txt
src/
  api/
    client/
      factory.ts
      instances.ts
      types.ts
      utils.ts
      index.ts
    queryStore.ts
    routes/
      <resourceA>/
        requests.ts
        queries.ts
        hooks.ts
        types.ts
        index.ts
      <resourceB>/
        ...
  assets/
    images/
  components/
    button/
    card/
    dataTable/
    dialog/
    field/
    input/
    select/
    textarea/
    toast/
    typography/
  constants/
    routes.ts
    user.ts
    regex.ts
    fieldDataType.ts
    ...
  features/
    <featureA>/
      <featureA>.tsx
      <featureA>.schema.ts
      index.ts
    <featureB>/
      ...
  hooks/
    debounce.ts
    filters.ts
    user.ts
    useUnsavedChanges.ts
  pages/
    <pageA>/
      page.tsx
      index.ts
    <pageB>/
      ...
  providers/
    QueryProvider.tsx
    I18nProvider.tsx
    RouterProvider.tsx
  routes/
    _authenticated/
    (unauthenticated)/
    __root.tsx
  translations/
    locales/
      en-GB/
        common.json
        error.json
        success.json
        <domain>.json
    i18n.ts
    i18next.d.ts
  types/
    common.ts
    user.ts
  utils/
    common.ts
    form.ts
  main.tsx
```

## 4) Naming conventions

- Folder: camelCase (`tenantEntityTypesTable`)
- React component file: kebab/camel theo convention hien tai cua repo, nhat quan trong toan project
- Export barrel: moi feature/page co `index.ts`
- API route module: bat buoc 5 file (`types/requests/queries/hooks/index`)

## 5) API layer pattern

Moi resource phai theo pattern:

1. `types.ts`: request/response types
2. `requests.ts`: ham goi API typed
3. `queries.ts`: query key store + queryFn
4. `hooks.ts`: useQuery/useMutation wrappers
5. `index.ts`: export tat ca

Rule:

- `ApiRequestParams<never, Path>` neu endpoint khong co query params
- Khong dung `unknown` cho query neu endpoint khong can query
- Dung `queryStore` cho cross-resource invalidation

## 6) Feature pattern

Moi feature co:

- UI component
- schema validation (neu co form)
- local helper types
- handler cho server error mapping vao form
- i18n key theo namespace domain

Form rule:

- react-hook-form + valibot
- defaultValues typed ro rang
- status/options dung constant + translation key
- read-only field van phai co `htmlFor` + `id` (a11y)

## 7) Permission pattern

- Permission check o route `beforeLoad` de chan truy cap URL truc tiep
- UI visibility check trong component (hide button/action/tab)
- Neu khong co permission => redirect/access denied dung thong diep tu `error.json`

## 8) Data table pattern

Table feature nen co:

- Server-side pagination
- Server-side sorting
- Search debounce
- Filter controls
- Empty states
- Action column phu thuoc permission

State rule:

- Tach state `search/pagination/sorting/filter`
- Serialize thanh query params qua helper API
- Giu state khi mo/dong dialog neu business yeu cau

## 9) i18n structure

- Domain key theo page/feature, vi du:
  - `viewPage.*`
  - `createPage.*`
  - `editPage.*`
  - `detailPage.*`
- Message chung:
  - `error.json` cho ERR-xxx
  - `success.json` cho SCS-xxx
- Khong de key thua (unused key)

## 10) Definition of done (khong FE test)

Checklist merge:

1. `npm run -s tsc` pass
2. `npm run lint` pass
3. Khong con TODO technical debt critical trong file moi
4. Permissions + route guard dung
5. API types khop contract backend
6. i18n key da duoc su dung thuc te
7. A11y co `label` - `input` association cho form controls

## 11) Script baseline trong package.json

Bat buoc co:

- `dev`
- `build`
- `tsc`
- `lint`
- `format:write`
- `format:check`

Khong bat buoc trong bo khung nay:

- FE browser tests
- Vitest/playwright setup

## 12) Cach su dung file nay cho project moi

1. Tao project Vite React TS
2. Copy folder structure muc 3
3. Setup api client + query store truoc
4. Build 1 vertical slice dau tien:
   - route
   - page
   - feature
   - api route module
   - translation keys
5. Nhan ban pattern cho cac resource tiep theo

---

Neu can, tao them 1 file companion `FE_BOOTSTRAP_CHECKLIST.md` de onboarding team moi trong 30-60 phut.
