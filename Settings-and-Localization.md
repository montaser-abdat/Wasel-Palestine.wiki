This page documents platform settings and language behavior in the current codebase.

## Backend System Settings

Backend location:

```text
Backend/src/modules/system-settings
```

Main files:

- `system-settings.controller.ts`
- `system-settings.service.ts`
- `system-settings.module.ts`
- `entities/system-settings.entity.ts`
- `dto/update-system-settings.dto.ts`
- `dto/system-settings-response.dto.ts`
- `enums/primary-language.enum.ts`

## System Settings Entity

Table:

```text
system_settings
```

Fields:

- `id`
- `platformName`
- `primaryLanguage`
- `createdAt`
- `updatedAt`

The service treats system settings as a singleton row. If no row exists, it creates the default settings lazily.

## System Settings API

```text
GET   /api/v1/system-settings
PATCH /api/v1/system-settings
```

Access:

- Admin only.

Update DTO behavior:

- `platformName` is required.
- `primaryLanguage` is required.

Primary language enum:

```text
English
Arabic
```

## Frontend System Settings

Frontend location:

```text
Frontend/features/admin/system-settings
Frontend/Services/system-settings.service.js
Frontend/views/admin/header/admin-settings-runtime.js
```

Admin settings UI supports platform-level display/runtime settings such as:

- Platform name.
- Primary language.
- API base URL display/override behavior.
- External API-related configuration display.

Runtime settings can affect:

- `window.AppConfig.API_BASE_URL`
- Admin header translation behavior.
- Local persisted settings.

Current persistence split:

- `platformName` and `primaryLanguage` are persisted by the backend system-settings API.
- Runtime API base URL and non-secret operational settings are applied by the frontend and can be persisted in localStorage.
- Secret-like external service values are kept in memory by the current frontend service and are not persisted to localStorage.
- The current frontend service uses built-in/default environment display values rather than fetching a frontend `/.env` file.

## User Language Preference

User language is stored on the `User` entity through the `language` field.

Profile files that use language:

```text
Frontend/Services/profile.service.js
Frontend/features/citizen/profile/Profile.js
Frontend/Services/session.service.js
Frontend/core/i18n/user-language.js
```

The session service also persists language in localStorage under:

```text
wasel.user.language
```

Per-user behavior:

- The citizen profile form saves language through `PATCH /api/v1/auth/profile`.
- After saving, the frontend reloads the profile, updates the stored session user, updates `wasel.user.language`, and reapplies citizen translations.
- This is user-specific profile state, not the same setting as the platform-wide system primary language.

## Citizen Localization

File:

```text
Frontend/core/i18n/user-language.js
```

Behavior:

- Reads language from user profile or localStorage.
- Applies text translation using a manual dictionary.
- Observes DOM changes and translates new text nodes/attributes.
- Updates document language.
- Keeps citizen pages in LTR layout, even for Arabic text.

Important comment found in code:

```text
Citizen pages keep their existing LTR layout; language changes text only.
```

## Admin Localization

File:

```text
Frontend/views/admin/header/admin-settings-runtime.js
```

Behavior:

- Applies admin runtime settings.
- Contains translation mappings for admin UI labels.
- Watches route/page content and applies translated labels.
- Uses the system primary language/runtime admin settings path rather than the citizen user's profile language.

## Global vs Per-User Language

The codebase currently has two separate language concepts:

- System primary language: stored in `system_settings.primaryLanguage`, edited by admins, and applied to admin/runtime platform text.
- User language: stored in `user.language`, edited from the citizen profile, and applied to citizen pages through session/localStorage.

Do not assume a profile language save changes the global platform language, or that changing the admin system primary language updates every citizen user's saved language.

## Current Limitations

- Localization is manual, not framework-based.
- Arabic appears to translate text but does not switch the layout direction to RTL for citizen pages.
- Admin and citizen translation systems are separate.
- System settings store a primary language but not a full locale configuration.
- Runtime API base URL override is stored in localStorage, which may make environments harder to reason about if stale values remain.
