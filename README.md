# Worldprofit Social Codex Plugin

Prepare branded posts for the Worldprofit Facebook Page and official group, X, LinkedIn personal profile and company Page, Instagram feed, Pinterest and the Worldprofit Community. Each new campaign includes **one Worldprofit Blog draft** by default, even when you share across all eight destinations.

## Try it

- “Prepare a campaign for all eight destinations about how to plan a week of affiliate ads. Use this video and my signup link.”
- “Social only. Write a Facebook group post about Friday’s training.”
- “Update the example in this article and keep my resource box and tracking link.”

**Social only**, **no blog** and **skip the blog** all skip the article, cover and blog editor. You can still create the usual social artwork. Editing a campaign, retrying a post or scheduling approved content keeps the existing work.

## Review the blog draft

Review the headline, byline, complete article, landscape cover and alt text in chat. The resource box has its own heading, copy, button label and exact link. Supply your preferred resource text or let the plugin propose one for that topic. Article and resource HTML are ready for the two editors in [Worldprofit Studio](https://worldprofit.com/blog/admin/).

1. **Save a draft** when you are happy with the package. This requires approval for the draft and image upload, plus a signed-in blog editor. The article stays private. Anyone with the uploaded cover URL may be able to view the image.
2. **Review the saved preview** and Studio’s topic and SEO suggestions. Approve any changes before applying them.
3. **Publish or schedule the article** only when you choose. Approve the social posts separately. To send readers to the article, publish it first and approve the social copy with its verified public link.

You can approve the social posts while leaving the article in chat. Sharing an existing article from [Worldprofit Blog](https://worldprofit.com/blog/) reuses its public URL by default.

## Install in Codex

```powershell
codex plugin marketplace add georgekosch-glitch/worldprofit-social-plugin --ref main
codex plugin add worldprofit-social@worldprofit
```

Restart Codex and begin a new task after installation.

Publishing can use authenticated Facebook, X, LinkedIn, Instagram, Pinterest, and Worldprofit Community browser sessions on the computer where Codex is running. Browser logins are not stored in this repository or transferred between computers.

The plugin includes the confirmed LinkedIn profile and company Page URLs. Sign in on the posting computer. Company Page posting requires permission to publish as that Page. Each destination is included separately in the approval package.

Instagram uses https://www.instagram.com/worldprofit/ by default, for feed image posts only. Sign into @worldprofit on the posting computer. Stories and Reels are outside the configured scope. Review the caption and final image before approving publication.

The official Facebook group is saved as https://www.facebook.com/groups/worldprofit. Group posts are drafted and approved separately from Page posts. Posting requires an authenticated identity with group access. Submissions awaiting moderator approval remain pending.

For Pinterest, sign in as [George Kosch (@georgekosch)](https://ca.pinterest.com/georgekosch/) on the posting computer. The default board is [Worldprofit Packages Services & More](https://ca.pinterest.com/georgekosch/worldprofit-packages-services-more/). The approval package includes the exact Pin title, description, destination link, artwork, alt text, and board. Pinterest is included in all-destinations campaigns. Use native scheduling when available.

Worldprofit Community uses [community.worldprofit.com](https://community.worldprofit.com/) and the saved [George Kosch CEO](https://community.worldprofit.com/u/george-kosch) identity. The discussion approval includes a title, body, category, link, image, optional YouTube video, tags, and visibility. Members-only visibility is the default; public visibility requires consent. Follow the [community guidelines](https://community.worldprofit.com/guidelines), including the Business Opportunities & Member Showcase category for promotional offers. Verify the discussion URL after posting and report submissions held for safety review as pending. “All eight” or “all destinations” includes the community; “all seven” retains the previous seven social destinations. Blog approval remains separate.
