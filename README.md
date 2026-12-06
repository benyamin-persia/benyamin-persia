# Ben

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/benyamin-persia/benyamin-persia/main/assets/dark_mode.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/benyamin-persia/benyamin-persia/main/assets/light_mode.svg">
  <img alt="Terminal-style GitHub profile card for Ben, with the entire original GitHub photo, including its outdoor background, rendered as colored Unicode text art, software engineering information, and automatically updated GitHub statistics" src="https://raw.githubusercontent.com/benyamin-persia/benyamin-persia/main/assets/light_mode.svg" width="1200">
</picture>

<p align="center"><strong>Software engineering · automation · AI tools</strong></p>

<p align="center">
  <a href="#selected-work">Selected work</a> ·
  <a href="#what-i-build">What I build</a> ·
  <a href="#about-the-profile-card">About the profile card</a> ·
  <a href="https://github.com/benyamin-persia?tab=repositories">All repositories</a>
</p>

---

## Selected work

| Project | Overview |
| --- | --- |
| [UI Caliber](https://github.com/benyamin-persia/uicaliber) | A visual coding assistant for selecting web page elements and sending them to Cursor. |
| [QA Tech Builder](https://github.com/benyamin-persia/qa-tech-builder) | A responsive MERN app for building compatible QA technology stacks, with filtering and animations. |
| [Live Fact Check Overlay](https://github.com/benyamin-persia/Fact-Check-phone-overlay) | An Android experiment exploring on-screen claim detection and fact checking in a floating overlay. |

## What I build

- Full-stack applications and developer tools
- Browser automation and testing workflows
- Practical AI projects, including Android experiments

## About the profile card

- **Theme-aware design:** the card follows GitHub's dark or light theme.
- **Editable details:** update [config.json](./config.json) to change the displayed text.
- **Full-frame Unicode text art:** the full existing GitHub photo is rendered as colored text characters, including the outdoor background. No background removal, fabricated face, embedded photograph, or image cropping is used. Set `portrait_style` to `hires_unicode` for the previous face-focused text art, `photo` to show the original photograph, or `ascii` for the monochrome [portrait.txt](./portrait.txt) mode.
- **Live public GitHub stats:** [scripts/build_profile.py](./scripts/build_profile.py) counts owned public repositories, stars they received, commit contributions over the last 12 months, and followers using GitHub GraphQL.
- **Automatic refresh:** [GitHub Actions](./.github/workflows/update-profile.yml) refreshes the SVG cards daily and whenever source files change. No separate secret or third-party Python package is required.

**Edit the card:** Change `config.json`, commit the update, and the workflow will regenerate both cards. To refresh immediately, open the repository's **Actions** tab, select **Refresh GitHub terminal profile**, and choose **Run workflow**.

*No employer affiliation or private email address is included.*
