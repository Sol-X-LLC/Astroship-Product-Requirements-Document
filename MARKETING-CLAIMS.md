# Marketing claims (not requirements)

Statements made in the Kickstarter script, blog posts and the ATP ad read that no requirement ID backs. They are **explicitly
non-requirements**: the app does not have to do them and nothing is tested against them. To make one real, write a requirement ID for it
in README.md and move the row out of this file.

| Claim | Where | Status |
|---|---|---|
| Timer levels | KickstarterBlogPosts/Day10.md | not a requirement |
| A new theme every 3 levels | KickstarterBlogPosts/Day17.md | not a requirement |
| Backer rocket skin | KickstarterBlogPosts/Day16.md, Day26.md | not a requirement (ship skins exist in the app repo as assets only) |
| Apple Pencil wrap | KickstarterBlogPosts/Day16.md, Day26.md | merchandise, see MECH-003 and docs/process/MECH-003.md |
| "Servers are 100% open source", Tailscale self-hosting | AstroshipKickstarterScript.md, Day01.md, Day11.md | partly covered by SYSA-005 (v2028.0, may); a stub server exists in the app repo; self-hosting is not promised |
| 14x10 was chosen by playtesting hundreds of games | Day06.md | historical rationale, not testable |
| "No subscriptions" | Day24.md | superseded by the $8 per year plan in README section 2 |
| iPhone 17 and Apple TV only as stretch goals | AstroshipKickstarterScript.md | superseded by the platform list in MECH-001 |
