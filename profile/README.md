# KLONY Profile

The Profile workspace is the account and personal-settings center of KLONY. It uses the same tablet workspace shell as Chat, Projects, and Plugins:

- 76px shared navigation rail
- 330px contextual Profile sidebar
- Flexible main content area
- 66px main header
- Deep-black surfaces with warm yellow accents
- No right-side information panel

All six screens below use the same frame, navigation, spacing, typography, and visual tokens.

## Personal Information

Manage account identity and public-facing profile details.

<p align="center">
  <img src="images/personal-information.svg" alt="KLONY Personal Information tablet preview" width="100%">
</p>

Includes:
- Avatar and display name
- Username and email address
- Website and bio
- Change avatar and save profile actions

## Security

Manage account protection and active sign-in sessions.

<p align="center">
  <img src="images/security.svg" alt="KLONY Security tablet preview" width="100%">
</p>

Includes:
- Password change
- Two-factor authentication setup
- Active sessions and connected devices
- Revoke individual sessions
- Sign out of other devices

## Subscription & Usage

Review the current plan, AI consumption, and billing information.

<p align="center">
  <img src="images/subscription-usage.svg" alt="KLONY Subscription and Usage tablet preview" width="100%">
</p>

Includes:
- Current subscription plan
- Monthly AI credit usage
- Usage breakdown
- Plan limits
- Billing history and payment methods

## Notifications

Control which workspace events generate notifications.

<p align="center">
  <img src="images/notifications.svg" alt="KLONY Notifications tablet preview" width="100%">
</p>

Includes:
- Email and in-app delivery channels
- Security alerts
- Project updates
- Deployment notifications
- AI agent activity
- Product announcements

## Preferences

Configure language, regional formats, and default workspace behavior.

<p align="center">
  <img src="images/preferences.svg" alt="KLONY Preferences tablet preview" width="100%">
</p>

Includes:
- Language
- Time zone
- Date and time formats
- Default AI model
- Default workspace
- Accessibility options

The global theme toggle remains in the shared navigation rail and is not duplicated in Profile.

## Team & Members

Manage workspace membership, invitations, roles, and access.

<p align="center">
  <img src="images/team-members.svg" alt="KLONY Team and Members tablet preview" width="100%">
</p>

Includes:
- Workspace member list
- Pending invitations
- Owner, Admin, Editor, and Viewer roles
- Invite and remove members
- Role and access management

## Design Specification

The canonical design tokens and responsive layout are maintained in [../docs/design/klony-layout.json](../docs/design/klony-layout.json), under `tablet.profile`.

The SVGs are static design previews, not screenshots of a running application. Names, usage values, sessions, and member details shown in the previews are illustrative. A visual preview does not imply that the corresponding backend capability is implemented.

## Files

```text
profile/
├── README.md
└── images/
    ├── personal-information.svg
    ├── security.svg
    ├── subscription-usage.svg
    ├── notifications.svg
    ├── preferences.svg
    └── team-members.svg
```

## Mobile Profile

The phone-specific Profile layout uses the curved left navigation rail on the Profile overview. Selecting an account section hides the global rail and opens a full-screen detail view. The Back action returns to the overview.

<p align="center">
  <img src="../docs/images/mobile-profile-preview.svg" alt="KLONY mobile Profile overview and full-screen Security detail" width="82%">
</p>

The mobile layout uses the shared KLONY black, ivory, and warm yellow design tokens. Its canonical specification is under `mobile.profile` in [../docs/design/klony-layout.json](../docs/design/klony-layout.json). The SVG is a static design preview, not an implemented application screen.
