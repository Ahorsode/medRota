# MedRota — Login Overhaul Audit Report & Fix Prompt

---

## PART 1: AUDIT REPORT

---

## SCORECARD

| Area | Score | Notes |
|---|---|---|
| Google OAuth callback flow | 9/10 | Correctly built, even improved on the spec |
| Identity linking | 9/10 | Thoughtful addition — syncs roles to the linked user for RLS safety |
| Access Request flow | 9/10 | Clean implementation, Realtime-aware, validated parsing |
| Admin client (service role) | 10/10 | Adds a browser-guard the prompt didn't even ask for |
| HR credential issuance (email path) | 9/10 | Transaction-wrapped, rollback on failure, role-gated |
| HR credential issuance (phone path) | 4/10 | Backend correct, but **frontend login never matches it** — broken end-to-end |
| **Forced password change page** | **0/10** | **Page does not exist. Dead-end redirect. Total lockout.** |
| Repo hygiene | — | Unrelated file committed (`Poultry Project...md`), duplicate prompt file committed |
| **Overall** | **~70/100** | One severe blocker, one broken feature path, otherwise strong |

---

## ✅ WHAT WAS DONE WELL

### 1. Google OAuth Callback (`src/app/auth/callback/route.ts`)
Matches the spec closely and even improves on it — it checks `app_metadata.merged_into` up front to resolve the canonical user ID before doing the staff lookup, which is a smarter ordering than the original prompt suggested.

### 2. Identity Linking (`src/lib/auth/linkIdentity.ts`)
Beyond what was asked: it copies `user_roles` entries from the original account over to the Google-identity user, so RLS policies that check `auth.uid()` will still resolve correctly no matter which `user_id` `getSessionUser()` happens to land on. This closes a real gap the original prompt didn't fully think through.

### 3. Access Requests (`src/lib/actions/accessRequests.ts`, `AccessRequestsCard.tsx`)
Built exactly as specified, with a defensive runtime parser (`accessRequestFromUnknown`) guarding against malformed Realtime payloads before casting them to the `AccessRequest` type — good defensive practice that wasn't explicitly requested.

### 4. Service Role Admin Client (`src/lib/supabase/admin.ts`)
Adds a `typeof window !== "undefined"` throw guard so this file fails loudly if it's ever accidentally imported into a client bundle, rather than silently leaking the service role key. This is exactly the kind of safety margin worth keeping.

### 5. `createStaff` — Email Path
Properly wrapped in a Prisma transaction, checks actor permissions via `getSessionUser()` before allowing staff creation (`canManageStaff`), and rolls back the auth user if the database insert fails. Role assignment is validated against an explicit allow-list (`provisionableRoles`) rather than trusting arbitrary input.

### 6. StaffForm Phone/Email Toggle
Built correctly with Zod conditional validation — `email` required only when `identifierType === "email"`, `phone` required only when `identifierType === "phone"`.

---

## ❌ CRITICAL — APP-BREAKING

### BUG 1 — `/change-password` page does not exist (Total Lockout)

`src/app/dashboard/layout.tsx` redirects here:
```ts
if (user.staffRecord?.must_change_password) redirect("/change-password");
```

But there is **no `src/app/change-password/page.tsx` file anywhere in the repo.** Every single staff member or HOD created through the HR-issued credentials flow — which is the **primary onboarding path for non-Google users** — will:

1. Log in successfully with their staff_number as password
2. Get redirected to `/change-password`
3. Hit a 404 / Next.js "page not found"
4. Have no way to reach the dashboard, ever, because the only flag-clearing mechanism (`/api/auth/complete-password-change`) is never called

This is not a partial gap — it is a **complete dead end** for anyone who isn't using Google sign-in. The API route to clear the flag exists; the page that's supposed to call it does not. This must be fixed before this build is usable by a single real HR-provisioned staff member.

---

### BUG 2 — Phone-based login is broken end-to-end

This is a serious mismatch between the backend and the frontend that will fail for every phone-provisioned user.

**What the backend does** (`src/lib/actions/staff.ts`, correctly, matching the original design):
```ts
const createPayload =
  identifierType === "phone"
    ? { phone: phone!, password: staffNumber, phone_confirm: true }
    : { email: email!, password: staffNumber, email_confirm: true };

await admin.auth.admin.createUser({ ...createPayload, ... });
```
This creates a Supabase `auth.users` row where `phone` is the actual stored login identifier, exactly like real Supabase phone auth.

**What the login page does instead** (`src/app/login/page.tsx`):
```ts
if (email && !email.includes("@")) {
  const response = await fetch(`/api/auth/lookup-phone?phone=${encodeURIComponent(email)}`);
  if (response.ok) {
    const data = await response.json();
    if (data?.email) resolvedEmail = data.email;
  }
}

const { data, error: authError } = await supabase.auth.signInWithPassword({
  email: resolvedEmail,
  password,
});
```
This looks up the staff's **email** by phone number, then signs in with `{ email, password }`.

**Why this fails:** a staff member provisioned via the phone path has **no email on their `auth.users` row at all** — they were created with `{ phone, password }`, not `{ email, password }`. The `/api/auth/lookup-phone` route returns `staff.email`, but:
- If HR genuinely only collected a phone number (the whole point of offering this option), `staff.email` is `null`, the lookup returns a 404, and login fails outright.
- Even if a staff record happens to also have an email filled in, `signInWithPassword({ email, password })` will still fail, because Supabase Auth has no password set against that email — the password was set against the `phone` field on a completely different identifier path.

The two halves of this feature were built independently and never reconciled. Right now, **nobody can successfully log in using a phone-provisioned account**, regardless of which Twilio setup state the project is in.

This also means the Twilio setup work is currently unused/unreachable from the login screen — the credential exists in the database correctly, but there is no working path to authenticate with it.

---

## ⚠️ MODERATE — Should Fix

### Issue 3 — Repo hygiene: unrelated file committed

`Poultry Project - Audit Fix Prompt (3).md` exists at the project root. This is from a completely unrelated project and has nothing to do with MedRota. It should be deleted — beyond being clutter, it risks confusing future agents reading the repo root for context, and it's a sign the push wasn't reviewed before committing.

### Issue 4 — Duplicate prompt file committed with a parenthetical suffix

`MedRota_Google_Login_Overhaul_Prompt (1).md` sits alongside files like `MedRota_Onboarding_Credentials_Prompt.md` with no `(1)` suffix — this is almost certainly a duplicate download artifact that got committed by accident. Should be removed; the canonical prompt doesn't need to live in the repo at all, but if it does, it shouldn't have a stray `(1)` in the filename.

---

## SUMMARY

The architecture and reasoning behind this phase are strong — identity linking, access requests, and the admin client are all built with real care and in some places exceed what was asked. But there are two bugs that make the feature non-functional for real use:

1. **Every non-Google staff member is permanently locked out after their first login** because the password-change page doesn't exist.
2. **Every phone-provisioned staff member can never log in at all** because the frontend and backend implement two incompatible authentication mechanisms.

Both must be fixed before this is usable. Bug 1 is the higher priority — it affects every single HR-provisioned account, not just the phone subset.

---
---

## PART 2: FIX PROMPT FOR AGENT

---

# MedRota — Fix Prompt: Password Change Page + Phone Login Repair

Work through these in order. Bug 1 is the most urgent — it locks out every non-Google user.

---

## FIX 1 — Build the missing `/change-password` page

Create `src/app/change-password/page.tsx`. This page is reached immediately after a staff member's first successful login if `must_change_password` is `true`. There must be **no skip option** — this is a hard security requirement, not a UX nicety, because the temporary password (staff_number or phone number) is not a secret.

```tsx
"use client";

import { useState, type FormEvent } from "react";
import { Loader2, Lock, ShieldCheck } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { createClient } from "@/lib/supabase/client";
import { validatePassword } from "@/lib/utils/passwordRules";

export default function ChangePasswordPage() {
  const [newPassword, setNewPassword] = useState("");
  const [confirmPassword, setConfirmPassword] = useState("");
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  async function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    setError(null);

    const validationError = validatePassword(newPassword);
    if (validationError) {
      setError(validationError);
      return;
    }
    if (newPassword !== confirmPassword) {
      setError("Passwords do not match.");
      return;
    }

    setLoading(true);
    const supabase = createClient();

    const { data: userData } = await supabase.auth.getUser();
    if (!userData.user) {
      setError("Your session has expired. Please log in again.");
      setLoading(false);
      return;
    }

    const { error: updateError } = await supabase.auth.updateUser({
      password: newPassword,
    });

    if (updateError) {
      setError(updateError.message);
      setLoading(false);
      return;
    }

    const response = await fetch("/api/auth/complete-password-change", {
      method: "POST",
    });

    if (!response.ok) {
      setError(
        "Your password was updated, but we couldn't finish activating your account. Please contact HR or IT."
      );
      setLoading(false);
      return;
    }

    window.location.href = "/dashboard";
  }

  return (
    <main className="flex min-h-screen items-center justify-center bg-[#1A2B4A] p-6">
      <Card className="w-full max-w-md border-white/10 shadow-2xl">
        <CardHeader className="items-center text-center">
          <div className="mb-2 flex h-14 w-14 items-center justify-center rounded-full bg-[#A8DADC]/20">
            <ShieldCheck className="h-7 w-7 text-[#A8DADC]" />
          </div>
          <CardTitle className="text-2xl">Set Your Password</CardTitle>
          <p className="text-sm text-slate-500">
            For your security, you must set a new password before continuing.
            This replaces the temporary password you were given.
          </p>
        </CardHeader>
        <CardContent>
          <form onSubmit={handleSubmit} className="space-y-4">
            <div className="space-y-1">
              <Label htmlFor="newPassword">New Password</Label>
              <div className="relative">
                <Lock className="pointer-events-none absolute left-3 top-3 h-4 w-4 text-slate-400" />
                <Input
                  id="newPassword"
                  type="password"
                  value={newPassword}
                  onChange={(event) => setNewPassword(event.target.value)}
                  className="pl-9"
                  required
                  minLength={8}
                  placeholder="At least 8 characters"
                />
              </div>
            </div>

            <div className="space-y-1">
              <Label htmlFor="confirmPassword">Confirm New Password</Label>
              <div className="relative">
                <Lock className="pointer-events-none absolute left-3 top-3 h-4 w-4 text-slate-400" />
                <Input
                  id="confirmPassword"
                  type="password"
                  value={confirmPassword}
                  onChange={(event) => setConfirmPassword(event.target.value)}
                  className="pl-9"
                  required
                  minLength={8}
                />
              </div>
            </div>

            {error ? (
              <p className="rounded-md border border-red-200 bg-red-50 px-3 py-2 text-sm font-medium text-red-700">
                {error}
              </p>
            ) : null}

            <Button type="submit" className="w-full bg-[#1A2B4A] hover:bg-[#2E86AB]" disabled={loading}>
              {loading ? <Loader2 className="h-4 w-4 animate-spin" /> : null}
              Set Password &amp; Continue
            </Button>
          </form>
        </CardContent>
      </Card>
    </main>
  );
}
```

**Do not add any "Skip" or "Remind me later" button to this page.** The whole point of forcing this step is that staff numbers and phone numbers are not secret — anyone who can see a roster or an ID badge can guess them. If there's no other way in, the temporary credential stays exploitable indefinitely.

This page already correctly calls `/api/auth/complete-password-change`, which exists and works — confirm it still clears `must_change_password` and sets `password_changed_at` after this fix.

---

## FIX 2 — Repair phone-based login to actually use Supabase phone auth

The backend (`createStaff`) is correct and should not change. The **login page** needs to be rewritten to authenticate against the phone number directly, the same way Supabase phone auth is meant to work, instead of trying to resolve a phone number into an email.

### Remove the phone-to-email lookup entirely

In `src/app/login/page.tsx`, delete this block from `handleSubmit`:
```ts
// DELETE THIS — wrong approach, does not match how the account was created
if (email && !email.includes("@")) {
  const response = await fetch(`/api/auth/lookup-phone?phone=${encodeURIComponent(email)}`);
  if (response.ok) {
    const data = await response.json();
    if (data?.email) {
      resolvedEmail = data.email;
    }
  }
}
```

### Replace with a direct branch: sign in with phone OR email, matching how the account was created

```ts
async function handleSubmit(event: FormEvent<HTMLFormElement>) {
  event.preventDefault();
  setLoading(true);
  setError(null);

  try {
    const supabase = createClient();
    const isEmailInput = email.includes("@");

    const { data, error: authError } = isEmailInput
      ? await supabase.auth.signInWithPassword({ email, password })
      : await supabase.auth.signInWithPassword({ phone: email, password });

    if (authError) {
      setError(authError.message || "Invalid email/phone or password.");
      setLoading(false);
      return;
    }

    if (data.user) {
      try {
        const loginSession = await createLoginSession({ user_id: data.user.id });
        if ("id" in loginSession) {
          window.localStorage.setItem("medrota_login_session_id", loginSession.id);
        }
      } catch {
        // Session logging should not block login.
      }
    }

    window.location.href = "/dashboard";
  } catch {
    setError("Supabase environment keys are missing. Add them to .env.local to enable login.");
    setLoading(false);
  }
}
```

This now matches exactly how `createStaff` provisions the account: if HR chose the phone identifier, the account's actual login credential in Supabase is `{ phone, password }`, and the login page now calls `signInWithPassword({ phone, password })` for any input that isn't an email — no lookup, no guessing, no email resolution layer in between.

### Delete the now-unused phone lookup route

Delete `src/app/api/auth/lookup-phone/route.ts` entirely — it's no longer used anywhere and was the source of the mismatch. Confirm nothing else in the codebase references `/api/auth/lookup-phone` before deleting (a quick `grep -r "lookup-phone" src/` should return nothing once this file is removed and the login page is fixed).

### Update the placeholder text for clarity (optional but recommended)

The input placeholder currently says `"you@sdahospital.org or 024XXXXXXX"` — this is still accurate and doesn't need to change, since the phone number format Supabase expects should be in E.164 format (e.g. `+233241234567`) for best reliability. Consider adding a small helper line under the input:

```tsx
<p className="mt-1 text-xs text-slate-400">
  Phone numbers should include the country code, e.g. +233241234567
</p>
```

This isn't required for the fix to work, but will reduce login failures from staff typing local-format numbers (`024...`) when their account was actually created with the `+233...` international format, which is what Supabase normalizes phone numbers to internally.

---

## FIX 3 — Repo cleanup

Run these from the project root:

```bash
rm "Poultry Project - Audit Fix Prompt (3).md"
rm "MedRota_Google_Login_Overhaul_Prompt (1).md"
```

Confirm with `git status` that no other unrelated or duplicate files are staged before the next commit.

---

## FINAL CHECKLIST

- [ ] `src/app/change-password/page.tsx` created — no skip option anywhere
- [ ] Tested: create a staff member via email path → log in with staff_number → land on change-password page (not a 404) → set new password → land on dashboard
- [ ] Phone-to-email lookup block removed from `handleSubmit` in `src/app/login/page.tsx`
- [ ] Login page now branches on `email.includes("@")` and calls `signInWithPassword({ phone, password })` for non-email input
- [ ] `src/app/api/auth/lookup-phone/route.ts` deleted
- [ ] Confirmed no remaining references to `/api/auth/lookup-phone` anywhere in `src/`
- [ ] Tested: create a staff member via phone path → log in using that phone number + staff_number as password → succeeds and lands on change-password page
- [ ] `Poultry Project - Audit Fix Prompt (3).md` deleted from repo root
- [ ] `MedRota_Google_Login_Overhaul_Prompt (1).md` deleted from repo root
- [ ] `npm run build` passes with zero TypeScript errors
