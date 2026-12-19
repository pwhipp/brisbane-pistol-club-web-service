# Platform selection for Brisbane Pistol Club

**Decision · 19 December 2026**

Use **Django** for the public website and [member services](requirements.md), **Wagtail** for content management, **Django REST Framework** for operational APIs and **PostgreSQL** for storage. This lets officials publish within their areas of responsibility while developers use one application to enforce the club's rules across forms, pages and APIs.

## Mandatory selection criteria

- **Open source and maintainable.** Required software must be open source. Hosting must be the only mandatory expense. Confirm that the club can find people with Python, Django and Wagtail skills to adapt and maintain the service after a handover.
- **API integration.** Support membership checks against an external register or let the club maintain the register here and provide authorised services with the data they need.
- **Forms.** Support simple enquiries and workflows that require validation, protected records or member access.
- **Role-based access control (RBAC).** Control what members, board members, administrators and external services can see and do across all interfaces.

## Options

| Option | What an official can do | Main constraint for this club |
| --- | --- | --- |
| **Wagtail + Django** | Use purpose-built forms, preview changes, submit drafts or publish within an assigned section. | Developers must build the templates and maintain Django, Wagtail and hosting. Group and page structure need to match responsibilities. |
| **Self-hosted WordPress** | Use the block editor for pages and posts. Contributors draft posts and editors can publish for others. | Default editors have broad powers. Verify that open-source plugins or custom code can support the club's permissions, forms and register integration within budget. |
| **Existing static site** | A maintainer edits HTML sections, rebuilds the site and deploys it. | Straightforward to host, but each correction needs someone comfortable with the repository. No editorial queue or scheduled news out of the box. |
| **Django admin alone** | Officials edit structured records through forms. A good fit for operational data. | We would have to assemble preview, revision comparison, moderation and scheduled publication. Little benefit in rebuilding those for public pages. |

Self-hosted WordPress is the strongest alternative if the club cannot find Django and Wagtail maintainers. Apply the same pilot criteria before switching. Squarespace and Webflow are proprietary platforms and fail the open-source requirement.

### What to keep from Cat's site

The earlier cityofbrisbanepistolclub project records Cat's design updates in commit `0d9177c`. Its README identifies **Squarespace** as the design source. The deployed adaptation uses local assets, editable HTML sections, a static build and a Flask contact endpoint. It does not depend on a live Squarespace editor.

Invite Cat to lay out a representative home page, an information page and a news article for phone and desktop. Turn the approved layouts into reusable templates. Give officials choices such as a photo, caption, heading, short text, link and FAQ. Keep fonts, spacing, colours and navigation consistent in the templates. Check asset permissions before putting photographs in the public repository. Leave campaign copy in the original project.

## How the club would publish

Arrange pages around responsibility. For example, Training owns its information pages and a News folder under Training. Competitions has the same arrangement. The main News page combines published articles from both branches and general club news, newest first. The home page shows the latest three. One article has one address, even when it appears in several places.

This avoids giving every official access to a shared news folder. A category label alone would not enforce permissions. Visitors see one menu organised around their needs, independent of the editing structure.

| Content | What officials maintain | What the site handles |
| --- | --- | --- |
| Brochure | Title, introduction, approved content blocks, responsible role and next review date | Consistent layout, mobile preview and a list of overdue reviews |
| News | Headline, summary, story, optional image with alternative text and publication time | Index, home page, archive and publication in Brisbane time |
| Temporary notice | Short message, link, start and mandatory end time | Prominent display while current, then automatic removal |
| Shared details | One authorised editor updates a contact, location or opening hours record | Reuse the same value wherever displayed |
| Training and matches | Coordinator updates the calendar once | Link to or display calendar entries without copying dates into multiple pages |

Use Wagtail's built-in revisions, moderation and scheduling. The combined feed, review reminders, shared fields and notice display are project features to build. A missed review should flag a page to its owner, never silently remove essential information. Old news stays available unless explicitly withdrawn.

### Editorial access and succession

| Group | Proposed authority |
| --- | --- |
| Contributor | Create articles in the assigned news folder, edit own drafts and submit for review. |
| Section editor | Edit existing pages and colleagues' drafts within the section. Submit changes without direct publication. |
| Section publisher | Approve or return submissions. Allow trusted officials to publish routine news directly only in their own news folder. |
| Club publisher | Maintain the home page, shared details and site-wide notices. Provide cover when a section publisher is away. |
| Site administrator | Manage users, groups and workflows. Keep two individually named administrators available for continuity. |

Give people named accounts and assign permissions to groups representing roles. Limit image access with separate collections. Wagtail permissions accumulate down the page tree and across groups. Avoid granting broad rights at the root. For pages requiring independent review, withhold direct publish rights from authors and test that combined roles cannot bypass review. Do not assume a workflow enforces two different people.

For example, a training official can publish a routine report immediately. A change to joining instructions goes to the membership reviewer while the current version remains visible. The reviewer can return it with a comment. A second reviewer can cover an absence.

At handover, add the successor to the role, check access to existing drafts and scheduled items, transfer orphaned work, remove outgoing access and retain attribution. Keep domain, hosting, mail, backups and account recovery under club control. Review permissions after each committee change.

## Member services and integration

### Role-based access control (RBAC)

Authentication establishes identity. Authorisation determines which actions that identity may perform. Use Django groups and permissions for roles, then check the specific records and fields each role may access. The following examples are for the pilot. The club will confirm the business rules before deployment.

| Role | Example access | Boundary |
| --- | --- | --- |
| Member | View member pages and submit a personal form | Cannot read another member's submission |
| Board member | Review material designated for the board | Board membership alone grants no register editing rights |
| Administrator | Manage accounts and role assignments within delegated authority | Access to private submissions requires separate permission |
| External service | Check a specified member's current status | Cannot list the register or change records without explicit permission |

Keep editorial roles independent of membership and board appointments. Apply the same rules to pages, downloads and API requests, including list results and updates. Remove access when a role ends.

### Register and forms

Choose one authoritative register. If another service owns it, query its API for membership checks. If the club maintains it here, give authorised staff validated update forms and expose only approved operations through Django REST Framework. Wagtail's public, read-only content API is unsuitable for private member data.

Use Wagtail's form builder for simple enquiries where editors need to change fields. Use Django forms for waivers, PTA requests and register updates that need custom validation, restricted access or a record of submission.

## Technical boundaries

- Start with server-rendered Django templates and responsive CSS. Keep the CMS, operational applications and API in one deployment.
- Keep membership verification, OTP, forms, store transactions and protected governance records in Django services. A member login grants no editorial rights. Check current entitlement on every protected request, including direct file downloads. Keep private files outside public media and public indexes.
- Treat contact delivery as an application function. Editors manage the explanatory copy. Keep recipients and mail credentials in private configuration. Review the existing verification flow before reusing it.
- Run Wagtail's `publish_scheduled` regularly and monitor failures. Test email notifications, database and media restores, and upgrades on staging. Record who handles updates and who can cover an absence.
- Keep code, templates and schema migrations in Git. Officials work in the CMS. Back up database content and uploaded media together. Verify that another maintainer can restore both on a clean host.

## Pilot before deployment

Use a test site with fictitious records and accounts for each role. Include Cat, a section coordinator, a reviewer and someone who has never built a website.

| Trial | Pass condition |
| --- | --- |
| Check membership | Verify active and expired memberships through the chosen API integration. If the site owns the register, confirm an authorised update changes the result and an unauthorised update fails. |
| Submit a waiver | Invalid submissions show useful errors. A valid waiver is recorded and only authorised users can retrieve it. |
| Check role boundaries | Test permitted and forbidden actions through the website and API, including direct links and list results. Removing a board role immediately revokes board access while preserving member access. |
| Check operating costs | Demonstrate email, one-time passcode delivery, backups and all required features within the hosting budget, without separate fees for services, seats, licences or plugins. |
| Correct joining instructions | An official previews the change on phone and desktop. The original stays live until another official approves. The reviewer can restore the previous wording. |
| Post a training report from a phone | A coordinator adds a photo and schedules the article. It appears once in Training, News and the home feed without anyone copying it. The coordinator cannot change another section. |
| Withdraw a temporary notice | A publisher can remove it immediately. A second notice disappears automatically at the nominated Brisbane time. |
| Replace a departing official | A successor finishes an inherited draft and checks pending publications. The former official loses access and the history still identifies the original author. |
| Recover the site | A second maintainer restores a working copy with its media and permissions using the written instructions. |

Record errors, requests for help and volunteer maintenance time. Confirm that another maintainer can adapt a form and deploy the change. Revisit the decision if the pilot exposes an unmet mandatory criterion. Testing news and register integration leaves the [first-release priorities](requirements.md) unchanged.

## References

- Wagtail [permissions](https://docs.wagtail.org/en/stable/topics/permissions.html), [moderation](https://guide.wagtail.org/en/how-to-guides/configure-workflows-for-moderation/), [scheduling](https://docs.wagtail.org/en/stable/reference/management_commands.html#publish-scheduled) and [page privacy](https://docs.wagtail.org/en/stable/advanced_topics/privacy.html)
- Django [groups and permissions](https://docs.djangoproject.com/en/stable/topics/auth/default/#groups) and [forms](https://docs.djangoproject.com/en/stable/topics/forms/)
- Django REST Framework [API permissions and record filtering](https://www.django-rest-framework.org/api-guide/permissions/)
- Wagtail [form builder](https://docs.wagtail.org/en/stable/reference/contrib/forms/) and [content API](https://docs.wagtail.org/en/stable/advanced_topics/api/v2/usage.html)
- WordPress [roles and capabilities](https://wordpress.org/documentation/article/roles-and-capabilities/)
