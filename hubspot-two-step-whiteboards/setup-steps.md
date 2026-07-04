# 2-Step HubSpot Form Setup Steps

## 1. Confirm HubSpot Form Setup

- Use the existing HubSpot form or create one with these fields:
  - `email`
  - `phone`
  - optional consent field if SMS consent is required
- Confirm the HubSpot portal ID and form GUID.
- Confirm the exact HubSpot internal field names before writing the script.

## 2. Build The Custom Two-Step Frontend

- Replace the visible embedded form UI with a custom JavaScript form.
- Step 1 shows the email field and Submit button.
- Step 1 validates the email and moves to Step 2 without submitting.
- Step 2 shows the phone field, Submit button, and No Thanks, Just Email Me link.

## 3. Submit Once To HubSpot

- If the user submits phone, send `email + phone`.
- If the user clicks No Thanks, send `email` only.
- Use HubSpot Forms Submission API from the browser.
- Do not use a private HubSpot API token in frontend JavaScript.

## 4. Handle Success And Errors

- Disable buttons while submitting to prevent duplicates.
- Show inline validation errors for invalid email or phone.
- After HubSpot returns success, show the thank-you message on the same page.
- Do not reload or redirect between steps.

## 5. QA Before Launch

- Test invalid email.
- Test valid email to Step 2.
- Test email plus phone submission.
- Test email-only submission.
- Confirm HubSpot receives one submission per path.
- Test on mobile Safari, Chrome mobile, and desktop.
