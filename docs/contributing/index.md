---
title: Community Contribution Guide
description: Simple, step-by-step guidance for Canadian SAR volunteers and teams to share tools, templates, and operational workflows.
---

# Community Contribution Guide

The **Canadian SAR Technology Hub** is built by and for Canadian Ground Search and Rescue volunteers and professionals. 

If your team has developed an effective template, discovered a great workflow, or evaluated equipment in the field, we encourage you to share your knowledge with other teams.

---

## Our Values & Editorial Standards

Before contributing, please review our **[Editorial Standards & Core Values](editorial-standards.md)**:
- **Field-Tested**: Content must reflect genuine operational or field-training experience.
- **Vendor-Neutral**: We do not publish sponsored content or unproven vendor pitches.
- **Pragmatic Reviews**: Commercial tools used by SAR teams are welcome when accompanied by candid, objective field feedback (including limitations and costs).

---

## 3 Easy Ways to Share or Update Content

### 1. The Simplest Way: "Edit This Page" Button
If you notice outdated information, a broken link, or have an operational tip to add to an existing page:
1. Navigate to that page on this website.
2. Click the **pencil icon** (:material-pencil:) at the top right of the page.
3. Edit the text in your browser and click **Commit changes** (GitHub will automatically guide you through a Pull Request).

---

### 2. Submit a New Resource via GitHub Web
If you want to add a new tool, procedure, or document:
1. Navigate to the [GitHub Repository](https://github.com/Bradley-Parker/Canadian-SAR-Technology-Hub).
2. Browse to `docs/resources/<category>/`.
3. Click **Add file** -> **Create new file**.
4. Name your file with a descriptive, lowercase name ending in `.md` (for example: `caltopo-incident-template.md`).
5. Copy the contents of the **[Resource Template](template.md)** into the editor.
6. Fill in your details and click **Propose changes**.

---

### 3. Non-Technical Web Form (No Git Required)
If you prefer not to touch Markdown or Git directly:
1. Open a **[New Resource Submission Form](https://github.com/Bradley-Parker/Canadian-SAR-Technology-Hub/issues/new?template=new-resource.yml)**.
2. Fill out the plain-English form fields (Title, Category, Province, Description, and drag-and-drop any attachments).
3. Click **Submit new issue**. Community maintainers will review and format it for you.

---

## Adding or Updating Diagrams

Diagrams on this site are saved as **editable `.drawio.png` images**. That means each picture carries its own editable diagram file inside it, so anyone can update a chart without starting over—and the site stays fast and reliable even on poor internet connections.

To update an existing diagram or create a new one:

1. **Open the diagram**: Right-click and save any `.drawio.png` image from a guide (or from `docs/assets/images/`), then drag and drop it onto **[app.diagrams.net](https://app.diagrams.net)** (free, works in your browser, no account needed).
2. **Make your edits**: Update boxes, labels, or arrows as needed. Keep a solid white background with a small margin so the chart stays easy to read in both light and dark mode.
3. **Save as an editable PNG**: Click **File → Export as → PNG...**, set **Zoom** to **200%**, and make sure **"Include a copy of my diagram"** is checked. Keep the `.drawio.png` ending on the filename (for example, `icp-offline-lan.drawio.png`).
4. **Share it**: Attach the `.drawio.png` file in your Pull Request or drag-and-drop it into the **[New Resource Submission Form](https://github.com/Bradley-Parker/Canadian-SAR-Technology-Hub/issues/new?template=new-resource.yml)**.

For file naming rules and Markdown link examples, see the **[Technical Architecture & Mechanics](technical-guide.md#diagrams-images-docsassetsimages)** guide.

---

## Contributor Resources
- **[Editorial Standards & Core Values](editorial-standards.md)**: Guidelines on tone, vendor neutrality, and field testing.
- **[Resource Page Template](template.md)**: Copy-paste starting template for new resource pages.
- **[Tags & Taxonomy Standard](taxonomy.md)**: Standardized tags, categories, and Canadian province codes.
- **[Technical Architecture & Mechanics](technical-guide.md)**: In-depth information on site mechanics, frontmatter schemas, binary asset storage, and local previewing.
