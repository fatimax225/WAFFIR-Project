# 09 — Technical Documentation

## Deployment references

- Application: https://waffir-smoky.vercel.app
- Early MVP: https://mvp-nmakan.vercel.app/
- Brand guide: https://cyan-delta-45.vercel.app/

## Technical inventory

Complete this inventory from the actual source repository and deployment settings. Do not guess versions or architecture.

| Area | Details | Status |
|---|---|---|
| Frontend framework | To verify from source | Open |
| Language | To verify from source | Open |
| Styling system | To verify from source | Open |
| Backend / API | To verify | Open |
| Database | To verify | Open |
| Authentication | To verify | Open |
| Hosting | Vercel deployment links supplied | Known deployment platform |
| AI provider / model | To verify | Open |
| Payment provider | Not confirmed | Future dependency |
| Maps / geolocation provider | To verify | Open |

## Architecture documentation template

Add a diagram showing:
- Browser / mobile client.
- Frontend application.
- Backend API.
- Database.
- Authentication.
- Offer / seller data source.
- AI assistant and any agent tools.
- Payment provider (only when selected and integrated).
- External map or location services.

## Security checklist

- Never commit `.env` files or secrets.
- Use environment variables for credentials.
- Validate inputs on the server.
- Apply authorization checks to user and group data.
- Avoid exposing private user information.
- Use HTTPS and secure session practices.
- Review dependencies and deployment permissions.
- Define data retention and deletion policies.

## Release checklist

- [ ] Build succeeds.
- [ ] Critical user journeys tested.
- [ ] Mobile layout checked.
- [ ] Arabic RTL checked.
- [ ] Error and empty states checked.
- [ ] Secrets are not exposed.
- [ ] External integrations tested.
- [ ] Prototype limitations documented.
