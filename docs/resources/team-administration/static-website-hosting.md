---
title: "Free Static Websites for SAR Teams (GitHub & Cloudflare Pages)"
description: "Why Canadian SAR teams can skip expensive WordPress or website-builder plans and host a fast, secure public website for the cost of a domain name using GitHub Pages or Cloudflare Pages."
category: "Team Administration"
jurisdiction:
  - "National"
tags:
  - "team-admin"
  - "guide"
  - "free"
maintainer: "Canadian SAR Technology Hub"
date_updated: 2026-12-12
---

# Free Static Websites for SAR Teams (GitHub & Cloudflare Pages)

Most Canadian Ground Search and Rescue (GSAR) teams run on grants, donations, and volunteer time. Yet many teams still spend $300 to $1,000 or more every year on WordPress hosting, paid site builders like Wix or Squarespace, or outside web support just to keep a basic public website online.

Your public website does not need a live database or a monthly hosting bill. Using **static website hosting** through **GitHub Pages** or **Cloudflare Pages**, your team can run a fast, secure site for **$0 per month** — paying only around **$15 to $25 CAD per year** to keep your `.ca` or `.org` domain name.

!!! tip "TL;DR — The Short Version"
    If you are not a "computer person," here is all you really need to know:

    - **What your team actually needs:** Most SAR public websites are simple community brochures. They explain who your team is, share outdoor safety advice, tell people how to volunteer, and offer a button to donate.
    - **Why traditional sites cost so much:** Tools like WordPress or paid website builders run live software and databases on a rented computer every time someone visits a page. You pay monthly for that rented server, plus extra time (or money) to update plugins so the site does not break or get hacked.
    - **What a static website is:** A static website is just a clean folder of pre-built web pages, photos, and text — like a printed pamphlet sitting ready on a counter. There is no database to crash and no admin login page on your site for attackers to target.
    - **What it costs:** **GitHub Pages** and **Cloudflare Pages** both host static websites for **$0 per month** and include the `https://` security padlock for free. Your team only pays roughly **$15 to $25 CAD a year** for your web address (for example, `yourteam.ca`).
    - **How you build and edit it:** Because static pages are just plain, standard files, you are **never locked into one tool**. Volunteers can edit HTML by hand, use a free offline visual editor on their computer, or use an AI assistant to quickly generate the initial pages in bulk — without hiring a web agency.

---

## Dynamic Builders vs. Static Hosting

Think of a **dynamic website** (like WordPress) as a kitchen that cooks each meal from scratch every time a customer walks in the door. A **static website** is a stack of finished brochures already printed and waiting. When someone visits your site during a busy news cycle, the server simply hands them the finished page right away.

Because nothing is running in the background on your web server, most of the headaches that drain volunteer webmasters disappear.

| Feature | WordPress / Commercial Builders (Wix, Squarespace) | Static Hosting (GitHub Pages, Cloudflare Pages) |
| :--- | :--- | :--- |
| **Typical Yearly Cost** | `$300 – $1,000+ CAD/year` (hosting, builder plans, paid plugins) | `~$15 – $25 CAD/year` for the domain name only; hosting is `$0` |
| **Security Risk** | Database, admin login page, and plugins must be patched regularly to prevent hacks and spam | Pre-built files only — no database to break into and no plugins to update |
| **Traffic Spikes** | Basic shared hosting can slow down or crash during a high-profile search in the news | Served from global content networks that handle sudden news traffic easily |
| **HTTPS Security Padlock** | Included on most plans, though sometimes extra or manual on budget hosts | Included free and renews automatically |
| **Ongoing Upkeep** | Monthly plugin checks, theme fixes, and subscription renewals | Update text or photos only when your team wants to change something |

---

## Handling Donations and Forms Without an Expensive Backend

The first question most boards ask before leaving WordPress is: *"How do we take donations or volunteer applications if our website has no database?"*

In practice, handling money and personal contact forms through dedicated, trusted tools is both **safer** and **easier** than bolting payment or form plugins onto a team website.

### Online Donations & Tax Receipts

Never process credit cards directly on your own team website. Instead, put a clear **Donate** button on your static site that links out to (or embeds a simple donation box from) a dedicated Canadian non-profit service:

- **[CanadaHelps](https://www.canadahelps.org/en/forcharities/fundraising/donation-forms/)**: Built for registered Canadian charities. It handles one-time and monthly donations and automatically emails CRA-compliant charitable tax receipts to your donors. There is no monthly fee; CanadaHelps keeps a small non-profit processing rate per donation.
- **[Zeffy](https://www.zeffy.com/)**: A Canadian-founded fundraising platform for charities and non-profits that passes **100% of donations to your team ($0 platform and card fees)**. Zeffy is funded by optional donor tips at checkout and also issues automatic tax receipts for registered charities.

### Recruitment & Contact Forms

WordPress contact plugins often break silently, stop sending emails, or flood your team inbox with spam bots. On a static site, link to or embed a form from tools your team may already use for free:

- **[Google Forms](https://workspace.google.com/products/forms/)**: Available free with personal accounts or Google Workspace for Nonprofits.
- **[Microsoft Forms](https://forms.cloud.microsoft/)**: Included in Microsoft 365 Non-Profit plans.

Both options block spam well and drop every new volunteer inquiry or public message straight into a shared spreadsheet for your membership or public-relations officer.

---

## GitHub Pages vs. Cloudflare Pages

Both **GitHub Pages** and **Cloudflare Pages** are reliable platforms run by major internet companies. Both offer free plans with far more speed and traffic capacity than a Canadian GSAR team will ever use.

| Comparison | GitHub Pages | Cloudflare Pages |
| :--- | :--- | :--- |
| **Hosting Cost** | `$0 / month` | `$0 / month` |
| **Custom Domain & Free HTTPS** | Included | Included |
| **How You Publish Updates** | Keep files in a GitHub repository; changes go live automatically when saved | Connect a GitHub repository **or** drag-and-drop a folder of files in your browser (Direct Upload) |
| **Domain & DNS Setup** | Buy your `.ca` or `.org` domain at any registrar and point DNS records to GitHub | Can manage domain DNS, basic visitor stats, and website hosting in one Cloudflare dashboard |
| **Source Folder Visibility (Free Plan)** | Repository is normally public on the free plan (fine for public web pages) | Supports connecting a **private** GitHub repository on the free plan |
| **When to Pick It** | Great if your team wants a clear history of every edit and lets volunteers suggest text fixes right in a browser | Great if you want DNS and hosting under one roof, or prefer simple drag-and-drop folder uploads |

### Official Setup Documentation

You do not need a complicated custom guide to turn either service on. Both companies maintain clear, up-to-date official guides that walk through creating a project and connecting a custom `.ca` or `.org` web address:

- **GitHub Pages Official Guides**:
    - [GitHub Pages Quickstart](https://docs.github.com/en/pages/quickstart)
    - [Configuring a Custom Domain for GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)
- **Cloudflare Pages Official Guides**:
    - [Cloudflare Pages — Getting Started](https://developers.cloudflare.com/pages/get-started/)
    - [Cloudflare Pages — Direct Upload (Drag-and-Drop)](https://developers.cloudflare.com/pages/get-started/direct-upload/)
    - [Adding a Custom Domain in Cloudflare Pages](https://developers.cloudflare.com/pages/configuration/custom-domains/)

---

## Building and Editing Your Pages (By Hand, Visual Editors, or AI)

**You are not restricted to AI tools** to build or keep up a static website. Because a static site is just a folder of plain, standard `.html` and `.css` text files that your team owns outright, volunteers can build and update them in whatever way fits their comfort level:

- **Editing HTML by Hand:** Static web pages are plain, readable text files. Anyone comfortable with basic HTML tags can open a page in a simple text editor, a free editor like **[Visual Studio Code](https://code.visualstudio.com/)** (which lets you preview changes side by side), or even directly inside GitHub in a web browser to fix a typo, change a phone number, or update recruitment dates by hand.
- **Desktop Visual Editors ("Do tools like Dreamweaver still exist?"):** Yes — classic visual editors like Adobe Dreamweaver do still exist, though Dreamweaver is largely in maintenance mode behind a paid subscription. Today, free open-source desktop apps like **[Publii](https://getpublii.com/)** (available for Windows, Mac, and Linux) give volunteers a familiar word-processor-style screen offline on their own computer and export clean static pages straight to GitHub Pages or Cloudflare Pages — with no database or admin login running on your web server.
- **Using AI to Speed Up Simple HTML in Volume:** What modern AI assistants (such as ChatGPT, Claude, or Gemini) actually do well is **speed up creating simple HTML in volume**. Instead of spending a whole weekend typing out page layouts, navigation menus, and phone-friendly styling from scratch, a volunteer can describe the pages the team needs in plain English and get clean, standard HTML files in minutes. That same AI chat can also talk a volunteer through buying a `.ca` domain or clicking through DNS settings if they get stuck. Once those standard files are built, your team is never tied to the AI — anyone can open and edit them by hand or in another editor anytime.

---

## Practical Tips for SAR Teams

- **Register Under a Shared Team Account**: Set up your domain registrar, GitHub organization, and Cloudflare login using an official team email address (such as `admin@yourteam.ca`) with at least two board or admin members having access. That way, if a volunteer moves away, the society never loses control of its web address.
- **Keep Private Team Files Off Public Hosting**: Everything inside a public website folder (and any public GitHub repository) is visible to anyone on the internet. Never store member phone lists, callout procedures, or operational files inside your website folder.
- **Test on a Phone First**: Reporters, donors, and community members almost always look up your team on a mobile phone. Check that every page, menu, and **Donate** button works cleanly on a small screen before publishing.
- **Stick to Evergreen Pages**: Skip "Latest News" blogs unless someone truly plans to write updates every month. Core pages covering who your team is, how to call 911 for SAR in your province, [AdventureSmart](https://www.adventuresmart.ca/) outdoor safety resources, annual volunteer intake details, and a donation link stay helpful for years with almost no upkeep.
