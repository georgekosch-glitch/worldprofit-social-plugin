# Worldprofit Social Codex Plugin

Create branded, image-enhanced posts for the Worldprofit Facebook page and official group, X account, and LinkedIn personal profile and company Page, plus Instagram feed posts for @worldprofit and Pinterest image Pins, with an explicit approval step before publishing or scheduling.

## Install in Codex

```powershell
codex plugin marketplace add georgekosch-glitch/worldprofit-social-plugin --ref main
codex plugin add worldprofit-social@worldprofit
```

Restart Codex and begin a new task after installation.

Publishing can use authenticated Facebook, X, LinkedIn, Instagram, and Pinterest browser sessions on the computer where Codex is running. Browser logins are not stored in this repository or transferred between computers.

The plugin includes the confirmed LinkedIn profile and company Page URLs. Sign in on the posting computer. Company Page posting requires permission to publish as that Page. Each destination is included separately in the approval package.

Instagram uses https://www.instagram.com/worldprofit/ by default, for feed image posts only. Sign into @worldprofit on the posting computer. Stories and Reels are outside the configured scope. Review the caption and final image before approving publication.

The official Facebook group is saved as https://www.facebook.com/groups/worldprofit. Group posts are drafted and approved separately from Page posts. Posting requires an authenticated identity with group access. Submissions awaiting moderator approval remain pending.

For Pinterest, sign in as [George Kosch (@georgekosch)](https://ca.pinterest.com/georgekosch/) on the posting computer. The default board is [Worldprofit Packages Services & More](https://ca.pinterest.com/georgekosch/worldprofit-packages-services-more/). The approval package includes the exact Pin title, description, destination link, artwork, alt text, and board. Pinterest is included in all-destinations campaigns. Use native scheduling when available.
