# Platform selection for Brisbane Pistol Club

**Recommendation for review · 18 December 2026**

Pilot **Wagtail on Django** for the public website. Give each team a small set of pages it can maintain and a way to publish news. Use the same navigation and Django accounts for the [member services](requirements.md), with separate access checks for those services.

The deciding question is whether a new training coordinator can correct a public page, post a notice and take over a predecessor's drafts without needing a developer or getting access to everything else. Wagtail can grant editing rights over a branch of the site and separate approval from editing. The club still needs people to maintain the software. If nobody can take that on after the original developer leaves, prefer a managed public site and accept a separate member service.

## Options

| Option | What an official can do | Main constraint for this club |
| --- | --- | --- |
| **Wagtail + Django** | Use purpose-built forms, preview changes, submit drafts or publish within an assigned section. | Developers must build the templates and maintain Django, Wagtail and hosting. Group and page structure need to match responsibilities. |
| **Squarespace** | Use a hosted visual editor for brochure pages and a blog. Cat already knows the design process. | Standard website editors can change existing pages across the site but cannot add ordinary pages. Verify the plan and roles before relying on draft-only access. Member services would need separate integration. |
| **Managed WordPress** | Use the block editor for pages and posts. Contributors draft posts and editors can publish for others. | Default contributors cannot edit brochure pages or upload images. Default editors have broad powers. Test additional role controls, plugin maintenance and upgrades before committing. |
| **Webflow** | A designer builds responsive layouts and officials populate CMS collections. | Page-specific editing restrictions depend on Enterprise or partner access. Native member accounts closed in January 2026. Price the actual editor team and external authentication together. |
| **Existing static site** | A maintainer edits HTML sections, rebuilds the site and deploys it. | Straightforward to host, but each correction needs someone comfortable with the repository. No editorial queue or scheduled news out of the box. |
| **Django admin alone** | Officials edit structured records through forms. A good fit for operational data. | We would have to assemble preview, revision comparison, moderation and scheduled publication. Little benefit in rebuilding those for public pages. |

**Strongest alternative** — managed WordPress if recruiting future maintainers proves easier and a trial demonstrates suitably narrow permissions. Choose Squarespace if the scope shrinks to a brochure and blog maintained by a small, broadly trusted team. Webflow is attractive if design freedom takes priority, but its access model makes it a weaker fit here.

Compare three-year costs using the same number of authors, publishers and administrators. Include paid seats, plugins, hosting, mail, backups, support, upgrade labour and the cost of moving away. Get a quote for the actual roles before treating a headline site subscription as the total. Count volunteer maintenance time even when the invoice is zero.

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

### Access and succession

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

## Technical boundaries

- Start with server-rendered Django templates, responsive CSS and PostgreSQL. Keep the CMS and operational applications in one deployment. A separate frontend and content API add work without an identified requirement.
- Keep membership verification, OTP, forms, store transactions and protected governance records in Django services. A member login grants no editorial rights. Check current entitlement on every protected request, including direct file downloads. Keep private files outside public media and public indexes.
- Treat contact delivery as an application function. Editors manage the explanatory copy. Keep recipients and mail credentials in private configuration. Review the existing verification flow before reusing it.
- Run Wagtail's `publish_scheduled` regularly and monitor failures. Test email notifications, database and media restores, and upgrades on staging. Record who handles updates and who can cover an absence.
- Keep code, templates and schema migrations in Git. Officials work in the CMS. Back up database content and uploaded media together. Verify that another maintainer can restore both on a clean host.

## Decision before implementation

Start with Wagtail on a test site. Include Cat, a section coordinator, a reviewer and someone who has never built a website. Use fictitious content. If Wagtail proves hard to use or support, repeat the same trial with managed WordPress.

| Trial | Pass condition |
| --- | --- |
| Correct joining instructions | An official previews the change on phone and desktop. The original stays live until another official approves. The reviewer can restore the previous wording. |
| Post a training report from a phone | A coordinator adds a photo and schedules the article. It appears once in Training, News and the home feed without anyone copying it. The coordinator cannot change another section. |
| Withdraw a temporary notice | A publisher can remove it immediately. A second notice disappears automatically at the nominated Brisbane time. |
| Replace a departing official | A successor finishes an inherited draft and checks pending publications. The former official loses access and the history still identifies the original author. |
| Recover the site | A second maintainer restores a working copy with its media and permissions using the written instructions. |

Record the time, errors and requests for help for each task. Adopt Wagtail if officials can complete routine edits without developer intervention, permission checks pass and the club has ongoing technical cover.

The pilot tests the editing experience. It does not change the priorities in the requirements brief. News is useful for testing delegation even though it is optional for the first release.

## References

- Wagtail [permissions](https://docs.wagtail.org/en/stable/topics/permissions.html), [moderation](https://guide.wagtail.org/en/how-to-guides/configure-workflows-for-moderation/), [scheduling](https://docs.wagtail.org/en/stable/reference/management_commands.html#publish-scheduled) and [page privacy](https://docs.wagtail.org/en/stable/advanced_topics/privacy.html)
- Squarespace [contributor roles](https://support.squarespace.com/hc/en-us/articles/206537297-Contributor-roles-and-permissions)
- WordPress [roles and capabilities](https://wordpress.org/documentation/article/roles-and-capabilities/)
- Webflow [page-specific access](https://help.webflow.com/hc/en-us/articles/48669992937363-Page-specific-access), [account retirement](https://help.webflow.com/hc/en-us/articles/36046006227731-User-Accounts-sunset) and [pricing](https://webflow.com/pricing)
