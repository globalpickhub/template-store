# Global Pick Hub Template Store

**Ready-to-use template packs for video creators — cartoon storyboards, 3D product shot lists, and Shorts posting packs.**

Built by [Global Pick Hub](https://github.com/globalpickhub) for creators in the USA, UK & Canada.

## Products

| Pack | Price | What is inside |
|---|---|---|
| Cartoon Video Template Pack | $19 | 10 storyboard templates, character sheet, dialogue + prompt templates, voice/subtitle guide |
| 3D Product Video Template Pack | $19 | 10 product shot-list templates, camera/lighting prompts, export checklist |
| Shorts Posting + Subtitle Pack | $9 | 30+ hooks, title/description/tag/caption templates, subtitle style guide, posting checklist |
| All-in-One Creator Bundle | $29 | All three packs (save $18) |

## Free samples

- [PickHub Creator Toolkit](https://github.com/globalpickhub/pickhub-creator-toolkit)
- [Cartoon Video Skill](https://github.com/globalpickhub/cartoon-video-skill)
- [3D Video Skill](https://github.com/globalpickhub/3d-video-skill)

## How this store works

- `index.html` is the whole storefront — one file, no dependencies, ready for GitHub Pages.
- Buy buttons are placeholders (`href="#" data-checkout="<product-slug>"`). Replace each `href` with the real checkout link from the payment platform before launch. **Do not put the paid pack files in this public repo** — buyers receive them from the payment platform after checkout.
- Template license: buyers may use the templates in their own videos, including commercial/monetized videos; they may not resell or redistribute the packs.

## Quick start

Open `index.html` in any browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## License

Store code: MIT (see `LICENSE`). The template packs sold through this store carry their own buyer license, summarized on the store page.
