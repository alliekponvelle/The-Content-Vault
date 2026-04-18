<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Module 34 - The Content Vault | The Creator Plug Academy</title>
  <style>
    :root {
      --ink: #24192f;
      --muted: #6f6178;
      --panel: #ffffff;
      --gold: #d9a441;
      --gold-soft: #fff2c9;
      --rose: #f05d8a;
      --teal: #18a6a7;
      --violet: #4d2770;
      --violet-deep: #241332;
      --line: #eadfce;
      --shadow: 0 18px 40px rgba(48, 31, 61, 0.14);
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      color: var(--ink);
      background:
        radial-gradient(circle at 14% 8%, rgba(240, 93, 138, 0.15), transparent 28%),
        radial-gradient(circle at 88% 4%, rgba(24, 166, 167, 0.16), transparent 26%),
        linear-gradient(180deg, #fffaf1 0%, #f8f1e7 45%, #f4ebdd 100%);
      line-height: 1.6;
    }
    a { color: #2c6f91; font-weight: 800; }
    .page { width: min(1120px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 56px; }
    .hero { background: linear-gradient(135deg, rgba(36, 19, 50, 0.96), rgba(77, 39, 112, 0.92)); color: #fff; border-radius: 8px; padding: 34px; box-shadow: var(--shadow); position: relative; overflow: hidden; }
    .hero:after { content: ""; position: absolute; right: -78px; top: -82px; width: 260px; height: 260px; border: 2px solid rgba(217, 164, 65, 0.36); transform: rotate(20deg); }
    .eyebrow { display: inline-flex; background: rgba(217, 164, 65, 0.18); border: 1px solid rgba(217, 164, 65, 0.45); color: #ffe3a0; border-radius: 8px; padding: 7px 11px; font-size: 13px; font-weight: 800; letter-spacing: 0.08em; text-transform: uppercase; }
    h1, h2, h3 { line-height: 1.15; margin: 0; }
    h1 { max-width: 920px; margin-top: 18px; font-size: clamp(34px, 6vw, 70px); }
    .subtitle { max-width: 900px; margin: 18px 0 0; color: #f6e9d6; font-size: 18px; }
    .quick-links { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 24px; position: relative; z-index: 1; }
    .quick-links a, .copy-button { appearance: none; border: 0; border-radius: 8px; background: var(--gold); color: #241332; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; font-family: inherit; font-size: 14px; font-weight: 900; line-height: 1; min-height: 42px; padding: 12px 14px; text-decoration: none; }
    .quick-links a:hover, .copy-button:hover { background: #f1c761; }
    .hero-grid, .three-col { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-top: 26px; }
    .hero-card { background: rgba(255, 255, 255, 0.1); border: 1px solid rgba(255, 255, 255, 0.18); border-radius: 8px; padding: 18px; min-height: 126px; }
    .hero-card strong { color: #ffe1a1; display: block; font-size: 15px; text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 8px; }
    .section { margin-top: 24px; background: rgba(255, 255, 255, 0.88); border: 1px solid var(--line); border-radius: 8px; padding: 28px; box-shadow: 0 10px 24px rgba(48, 31, 61, 0.08); }
    .section h2 { color: var(--violet-deep); font-size: clamp(25px, 3vw, 38px); margin-bottom: 12px; }
    .section-intro { max-width: 900px; color: var(--muted); margin: 0 0 20px; }
    .two-col { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; }
    .card { background: var(--panel); border: 1px solid var(--line); border-radius: 8px; padding: 20px; }
    .card h3 { color: var(--violet); font-size: 20px; margin-bottom: 8px; }
    .tag { display: inline-block; border-radius: 8px; padding: 5px 9px; margin-bottom: 12px; background: var(--gold-soft); color: #765210; font-weight: 800; font-size: 12px; text-transform: uppercase; letter-spacing: 0.06em; }
    ul, ol { margin: 10px 0 0 20px; padding: 0; }
    li { margin: 8px 0; }
    .link-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin-bottom: 24px; }
    .lesson-link { background: #fff; border: 1px solid var(--line); border-radius: 8px; color: var(--violet-deep); display: block; font-weight: 800; padding: 14px; text-decoration: none; }
    .lesson-link:hover { border-color: var(--gold); box-shadow: 0 8px 20px rgba(48, 31, 61, 0.1); transform: translateY(-1px); }
    .lesson { display: grid; grid-template-columns: 84px 1fr; gap: 16px; border-top: 1px solid var(--line); padding: 20px 0; }
    .lesson:first-of-type { border-top: 0; padding-top: 0; }
    .lesson-number { width: 64px; height: 64px; border-radius: 8px; background: linear-gradient(135deg, var(--violet), var(--rose)); color: #fff; display: grid; place-items: center; font-size: 24px; font-weight: 900; box-shadow: 0 12px 22px rgba(77, 39, 112, 0.22); }
    .lesson-number a { color: #fff; display: grid; height: 100%; place-items: center; text-decoration: none; width: 100%; }
    .callout { border-left: 5px solid var(--gold); background: #fff7dc; padding: 16px 18px; border-radius: 8px; margin-top: 16px; }
    .warning { border-left-color: var(--rose); background: #fff0f5; }
    table { width: 100%; border-collapse: collapse; overflow: hidden; border-radius: 8px; background: #fff; border: 1px solid var(--line); margin-top: 14px; }
    th, td { text-align: left; vertical-align: top; border-bottom: 1px solid var(--line); padding: 14px; }
    th { background: var(--violet-deep); color: #fff; font-size: 13px; text-transform: uppercase; letter-spacing: 0.06em; }
    tr:last-child td { border-bottom: 0; }
    .script-box { background: #241332; color: #fdf5e8; border-radius: 8px; padding: 18px; font-family: "Courier New", Courier, monospace; font-size: 14px; line-height: 1.55; white-space: pre-wrap; }
    .copy-row { align-items: center; display: flex; flex-wrap: wrap; gap: 10px; justify-content: space-between; margin-bottom: 10px; }
    .checklist { list-style: none; margin-left: 0; }
    .checklist li { padding-left: 34px; position: relative; }
    .checklist li:before { content: ""; position: absolute; left: 0; top: 5px; width: 19px; height: 19px; border-radius: 5px; border: 2px solid var(--teal); background: #efffff; }
    .footer { margin-top: 24px; text-align: center; color: var(--muted); font-size: 14px; }
    @media (max-width: 820px) {
      .hero { padding: 24px; }
      .hero-grid, .two-col, .three-col, .link-grid { grid-template-columns: 1fr; }
      .lesson { grid-template-columns: 1fr; }
      table, thead, tbody, th, td, tr { display: block; }
      th { display: none; }
    }
  </style>
</head>
<body>
  <main class="page">
    <section class="hero">
      <span class="eyebrow">Module 34</span>
      <h1>The Content Vault</h1>
      <p class="subtitle">Stop starting from scratch. Build a content system, strategy, and repurposing engine that turns every idea into a reusable asset.</p>
      <nav class="quick-links" aria-label="Quick links">
        <a href="#lessons">Lessons</a>
        <a href="#challenge">30-Day Challenge</a>
        <a href="#copy-tools">Copy Tools</a>
        <a href="#resources">Resource Links</a>
      </nav>
      <div class="hero-grid">
        <div class="hero-card"><strong>Big Idea</strong>Your content is not a one-time post. It is an asset library that can be searched, refreshed, repurposed, sold, and reused.</div>
        <div class="hero-card"><strong>System Goal</strong>Capture ideas, archive finished content, tag everything by pillar, then pull from the vault every week.</div>
        <div class="hero-card"><strong>Core Promise</strong>One pillar piece can become 20-35 pieces of distribution across video, email, social, SEO, and community.</div>
      </div>
    </section>

    <section class="section" id="overview">
      <h2>Module Overview</h2>
      <p class="section-intro">The biggest lie in content creation is that you need to make something brand new every day. The Content Vault gives you a repeatable system for organizing ideas, published posts, transcripts, videos, graphics, emails, and templates so each piece works harder and longer.</p>
      <div class="callout">The win is simple: never stare at a blank page again, never lose a strong idea, and never let a high-performing post die after one upload.</div>
    </section>

    <section class="section" id="lessons">
      <h2>Lessons</h2>
      <div class="link-grid">
        <a class="lesson-link" href="#lesson-1">1. Vault mindset</a>
        <a class="lesson-link" href="#lesson-2">2. Content audit</a>
        <a class="lesson-link" href="#lesson-3">3. Vault system</a>
        <a class="lesson-link" href="#lesson-4">4. One-to-many repurposing</a>
        <a class="lesson-link" href="#lesson-5">5. Content pillars</a>
        <a class="lesson-link" href="#lesson-6">6. Batch creation</a>
        <a class="lesson-link" href="#lesson-7">7. Evergreen strategy</a>
        <a class="lesson-link" href="#lesson-8">8. Content templates</a>
        <a class="lesson-link" href="#lesson-9">9. AI workflows</a>
        <a class="lesson-link" href="#lesson-10">10. Content calendar</a>
        <a class="lesson-link" href="#lesson-11">11. Monetizing the vault</a>
        <a class="lesson-link" href="#lesson-12">12. Protection and backup</a>
        <a class="lesson-link" href="#lesson-13">13. Scaling content ops</a>
        <a class="lesson-link" href="#challenge">14. 30-Day challenge</a>
      </div>

      <article class="lesson" id="lesson-1">
        <div class="lesson-number"><a href="#lessons">1</a></div>
        <div>
          <h3>The Content Vault Mindset - Think Like a Media Company</h3>
          <p>Most creators post, move on, and start over. Media companies archive, reuse, repackage, and distribute. Your vault turns content from a daily task into a library of assets.</p>
          <table>
            <thead><tr><th>Creator Mindset</th><th>Media Company Mindset</th></tr></thead>
            <tbody>
              <tr><td>Post content, move on.</td><td>Archive and repurpose everything.</td></tr>
              <tr><td>Chase trends only.</td><td>Balance evergreen and trend-responsive ideas.</td></tr>
              <tr><td>Depend on one platform.</td><td>Build a platform-agnostic library.</td></tr>
              <tr><td>Start from scratch daily.</td><td>Pull from the vault daily.</td></tr>
              <tr><td>Measure likes.</td><td>Measure long-term reach, sales, saves, search, and reuse.</td></tr>
            </tbody>
          </table>
          <div class="callout">Definition: a Content Vault is a centralized, searchable library of ideas, drafts, published posts, videos, emails, graphics, templates, URLs, files, and performance notes.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-2">
        <div class="lesson-number"><a href="#lessons">2</a></div>
        <div>
          <h3>Audit Your Existing Content - Find Your Hidden Gold</h3>
          <p>Before you build new content, inventory what already exists. Most creators have months of reusable material sitting in camera rolls, captions, email archives, podcasts, comments, DMs, and old drafts.</p>
          <ol>
            <li>List every platform you have posted on: Instagram, TikTok, YouTube, Facebook, LinkedIn, X, blog, podcast, email, Pinterest, Snapchat, and community posts.</li>
            <li>Export, screenshot, or spreadsheet the content library from each platform.</li>
            <li>Categorize pieces as evergreen, timely, personal, promotional, community-driven, or educational.</li>
            <li>Score each piece: 3 = repurpose now, 2 = refresh first, 1 = archive or delete.</li>
          </ol>
          <table>
            <thead><tr><th>Category</th><th>Examples</th><th>Vault Action</th></tr></thead>
            <tbody>
              <tr><td>Evergreen</td><td>How-to guides, tutorials, frameworks.</td><td>Repurpose immediately.</td></tr>
              <tr><td>Trending</td><td>Seasonal posts, news reactions, trend takes.</td><td>Refresh only if still relevant.</td></tr>
              <tr><td>Personal</td><td>Origin stories, wins, lessons, failures.</td><td>Turn into email, carousel, and short video.</td></tr>
              <tr><td>Promotional</td><td>Offer posts, launch captions, affiliate links.</td><td>Update proof and CTA.</td></tr>
              <tr><td>Community</td><td>Q&A, polls, testimonials, user-generated content.</td><td>Turn into FAQ, sales page proof, or content prompts.</td></tr>
            </tbody>
          </table>
        </div>
      </article>

      <article class="lesson" id="lesson-3">
        <div class="lesson-number"><a href="#lessons">3</a></div>
        <div>
          <h3>Building Your Content Vault System</h3>
          <p>Your vault needs two layers: the Idea Bank before creation and the Content Library after creation. If you skip either layer, ideas disappear or published content becomes impossible to find.</p>
          <div class="two-col">
            <div class="card">
              <span class="tag">Layer 1</span>
              <h3>Idea Bank</h3>
              <ul>
                <li>Hooks, topic ideas, screenshots, voice memos, titles, questions, comments, and inspiration.</li>
                <li>Status: raw idea, outline, ready to script, scheduled, archived.</li>
                <li>Review once per week during planning.</li>
              </ul>
            </div>
            <div class="card">
              <span class="tag">Layer 2</span>
              <h3>Content Library</h3>
              <ul>
                <li>Finished drafts, published URLs, raw files, transcripts, designs, emails, and performance notes.</li>
                <li>Tags: platform, topic, pillar, format, date, score, offer, and repurpose status.</li>
                <li>Every finished piece gets logged.</li>
              </ul>
            </div>
          </div>
          <div class="callout">Suggested tools: Notion or Airtable for the database, Google Drive or Dropbox for files, Trello or ClickUp for pipeline management, and a weekly 30-minute vault review.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-4">
        <div class="lesson-number"><a href="#lessons">4</a></div>
        <div>
          <h3>The One-to-Many Repurposing System</h3>
          <p>The vault gets powerful when one pillar piece turns into a full distribution package. A YouTube video, podcast, livestream, webinar, or long blog can feed every platform for a week.</p>
          <table>
            <thead><tr><th>Content Type</th><th>Platform</th><th>Quantity</th></tr></thead>
            <tbody>
              <tr><td>Short clips</td><td>TikTok, Reels, Shorts</td><td>5-7 clips</td></tr>
              <tr><td>Quote graphics</td><td>Instagram, Pinterest</td><td>3-5 graphics</td></tr>
              <tr><td>Email newsletter</td><td>Email list</td><td>1 email</td></tr>
              <tr><td>Thread</td><td>X, Threads, LinkedIn</td><td>1-2 text posts</td></tr>
              <tr><td>SEO article</td><td>Website</td><td>1 article</td></tr>
              <tr><td>Stories</td><td>Instagram, Facebook, Snapchat</td><td>3-5 frames</td></tr>
              <tr><td>Community prompt</td><td>Skool, Facebook Group, Discord</td><td>1 discussion post</td></tr>
            </tbody>
          </table>
          <ol>
            <li>Create the pillar piece.</li>
            <li>Transcribe it.</li>
            <li>Pull clip moments, quotes, lessons, and hooks.</li>
            <li>Adapt the same idea for each platform's native format.</li>
            <li>Schedule, track, and log everything back into the vault.</li>
          </ol>
        </div>
      </article>

      <article class="lesson" id="lesson-5">
        <div class="lesson-number"><a href="#lessons">5</a></div>
        <div>
          <h3>Content Pillars - Building a Sustainable Strategy</h3>
          <p>Content pillars are the 3-5 themes your brand keeps returning to. They prevent random posting and make the vault searchable by strategy, not just by date.</p>
          <table>
            <thead><tr><th>Creator Type</th><th>Pillar Examples</th></tr></thead>
            <tbody>
              <tr><td>Finance Creator</td><td>Money mindset, budgeting, side hustles, investing basics.</td></tr>
              <tr><td>Fitness Creator</td><td>Workouts, nutrition, mindset, transformation stories.</td></tr>
              <tr><td>Faith Creator</td><td>Scripture study, prayer life, faith and money, community.</td></tr>
              <tr><td>Business Creator</td><td>Strategy, tools, mindset, real stories.</td></tr>
              <tr><td>Beauty Creator</td><td>Tutorials, product reviews, business, self-confidence.</td></tr>
            </tbody>
          </table>
          <div class="callout">Use the 70/20/10 mix: 70% educational value, 20% personal/relatable content, 10% promotional content.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-6">
        <div class="lesson-number"><a href="#lessons">6</a></div>
        <div>
          <h3>Batch Content Creation - The Creator's Superpower</h3>
          <p>Batching lets you create from a calm place instead of a panic place. You make decisions once, record in rhythm, and schedule ahead without letting content swallow every day.</p>
          <table>
            <thead><tr><th>Session</th><th>Frequency</th><th>Output</th></tr></thead>
            <tbody>
              <tr><td>Idea batching</td><td>Monthly</td><td>30-60 ideas logged.</td></tr>
              <tr><td>Script batching</td><td>Weekly</td><td>5-7 scripts or outlines.</td></tr>
              <tr><td>Recording day</td><td>Weekly</td><td>5-10 videos, reels, or episodes.</td></tr>
              <tr><td>Editing day</td><td>Weekly</td><td>Content edited and export-ready.</td></tr>
              <tr><td>Scheduling day</td><td>Weekly</td><td>Posts scheduled across platforms.</td></tr>
            </tbody>
          </table>
          <div class="callout warning">Early on, avoid batching too far ahead. Keep room for timely ideas, audience feedback, and trend-responsive content.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-7">
        <div class="lesson-number"><a href="#lessons">7</a></div>
        <div>
          <h3>The Evergreen Content Strategy</h3>
          <p>Evergreen content solves problems that stay relevant. It becomes the foundation of search traffic, email sequences, starter guides, and repeat repurposing.</p>
          <table>
            <thead><tr><th>Type</th><th>Example</th><th>Vault Use</th></tr></thead>
            <tbody>
              <tr><td>How-to tutorial</td><td>How to start an email list from scratch.</td><td>Blog, YouTube, email sequence, checklist.</td></tr>
              <tr><td>Resource roundup</td><td>Free tools every creator needs.</td><td>Affiliate post, carousel, Pinterest pins.</td></tr>
              <tr><td>Framework</td><td>The PEACE method for consistent posting.</td><td>Lead magnet, webinar, course module.</td></tr>
              <tr><td>Origin story</td><td>How I built a business with $0.</td><td>Email welcome sequence, About page, video.</td></tr>
              <tr><td>Myth-busting</td><td>Passive income lies nobody talks about.</td><td>Thread, short video, blog, podcast segment.</td></tr>
            </tbody>
          </table>
          <div class="callout">Turn your best evergreen content into an automated 5-7 email sequence so new subscribers meet your strongest ideas first.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-8">
        <div class="lesson-number"><a href="#lessons">8</a></div>
        <div>
          <h3>Content Templates - Your Fastest Path to Consistency</h3>
          <p>Templates remove the blank page. Store them in the vault, then fill in the blanks for your niche whenever you need a post fast.</p>
          <div class="two-col">
            <div class="card">
              <span class="tag">Fast Templates</span>
              <ul>
                <li>Bold claim: "[Claim]. Here's why..."</li>
                <li>X things: "[Number] tools every [audience] needs."</li>
                <li>Myth buster: "Everyone says [belief], but..."</li>
                <li>Before/after story: "[Then] to [now]. Here's what changed."</li>
                <li>Step-by-step: "How to [result] in [timeframe]."</li>
              </ul>
            </div>
            <div class="card">
              <span class="tag">More Templates</span>
              <ul>
                <li>Question hook: "What would you do if..."</li>
                <li>Trending tie-in: "[Trend] proved this lesson..."</li>
                <li>Case study: "[Person] went from X to Y."</li>
                <li>Controversial take: "Hot take..."</li>
                <li>Direct value drop: "Save this..."</li>
              </ul>
            </div>
          </div>
        </div>
      </article>

      <article class="lesson" id="lesson-9">
        <div class="lesson-number"><a href="#lessons">9</a></div>
        <div>
          <h3>Repurposing AI Workflows - 10x Your Output</h3>
          <p>AI does not replace your taste. It accelerates the mechanical work: transcription, summarizing, rewriting, clip ideation, caption drafting, and format adaptation.</p>
          <ol>
            <li>Record the long-form content.</li>
            <li>Transcribe with Descript, Otter, Castmagic, or another tool.</li>
            <li>Ask AI to extract hooks, quotable lines, summaries, titles, and platform-specific drafts.</li>
            <li>Use a clip tool to find short-form moments, then edit with your human eye.</li>
            <li>Turn quotes into branded graphics in Canva.</li>
            <li>Schedule and log every variant in the vault.</li>
          </ol>
          <div class="callout warning">AI drafts still need your voice, fact-checking, context, and platform judgment. The machine helps you move faster; it does not know your audience better than you do.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-10">
        <div class="lesson-number"><a href="#lessons">10</a></div>
        <div>
          <h3>The Content Calendar - Planning Your Vault Releases</h3>
          <p>A calendar connects your vault to action. It tells you what is going out, where it is going, which pillar it supports, and whether it is new or repurposed.</p>
          <table>
            <thead><tr><th>Platform</th><th>Planning Note</th></tr></thead>
            <tbody>
              <tr><td>TikTok/Reels/Shorts</td><td>Short, hook-led clips; test volume and retention.</td></tr>
              <tr><td>YouTube long-form</td><td>Searchable pillar content with consistent series structure.</td></tr>
              <tr><td>Pinterest</td><td>Evergreen pins tied to posts, products, and lead magnets.</td></tr>
              <tr><td>Email</td><td>Relationship and sales engine; at least one consistent send rhythm.</td></tr>
              <tr><td>Blog/SEO</td><td>Evergreen, keyword-informed, updated regularly.</td></tr>
              <tr><td>Community</td><td>Questions, polls, recaps, and discussion prompts.</td></tr>
            </tbody>
          </table>
          <div class="callout">Use a 12-week skeleton: monthly themes, weekly topics, daily vault pulls, and 20% open space for timely content.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-11">
        <div class="lesson-number"><a href="#lessons">11</a></div>
        <div>
          <h3>Monetizing Your Content Vault</h3>
          <p>Your vault is not just an organization tool. It is a product-development lab. The same content that teaches your audience can become templates, ebooks, courses, memberships, licensing assets, and proof for brand deals.</p>
          <div class="two-col">
            <div class="card">
              <span class="tag">Digital Products</span>
              <ul>
                <li>Bundle 5-10 related posts into an ebook or guide.</li>
                <li>Sell Notion vault templates, Canva templates, caption banks, and calendars.</li>
                <li>Turn a YouTube or blog series into a mini-course.</li>
                <li>Compile frameworks into a KDP book.</li>
              </ul>
            </div>
            <div class="card">
              <span class="tag">Revenue Expansion</span>
              <ul>
                <li>License photos, footage, or written content where rights allow.</li>
                <li>Create a paid membership with archive access and templates.</li>
                <li>Use best-performing content metrics in your media kit.</li>
                <li>Pitch brands using proof from the vault.</li>
              </ul>
            </div>
          </div>
        </div>
      </article>

      <article class="lesson" id="lesson-12">
        <div class="lesson-number"><a href="#lessons">12</a></div>
        <div>
          <h3>Content Protection and Backup Strategy</h3>
          <p>Your vault is a business asset. Back it up, organize it, and understand the difference between your content files and your followers on rented platforms.</p>
          <h4>The 3-2-1 Backup Rule</h4>
          <ul>
            <li>3 copies of your content.</li>
            <li>2 different storage formats.</li>
            <li>1 offsite or cloud backup.</li>
          </ul>
          <div class="callout">Practical setup: raw files on an external drive, working library in Google Drive or Dropbox, archive backup in Backblaze or another offsite backup service.</div>
          <div class="callout warning">Platform reality: you do not own your followers. You own your email list, website, files, templates, and vault metadata. Build those like the foundation.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-13">
        <div class="lesson-number"><a href="#lessons">13</a></div>
        <div>
          <h3>Scaling Your Content Operation</h3>
          <p>Once the vault works, you can hire around it. Do not hire chaos. Document your process first, then delegate editing, design, scheduling, writing, vault management, or analytics.</p>
          <table>
            <thead><tr><th>Role</th><th>What They Do</th></tr></thead>
            <tbody>
              <tr><td>Video Editor</td><td>Turns raw footage into platform-ready videos and clips.</td></tr>
              <tr><td>Graphic Designer</td><td>Creates thumbnails, carousels, pins, and brand templates.</td></tr>
              <tr><td>Content Writer</td><td>Drafts blogs, emails, captions, and show notes.</td></tr>
              <tr><td>Virtual Assistant</td><td>Schedules content, organizes files, updates the vault.</td></tr>
              <tr><td>Social Media Manager</td><td>Handles posting, engagement, analytics, and content calendar rhythm.</td></tr>
            </tbody>
          </table>
          <div class="callout">Signs you are ready to hire: consistent revenue, 30+ hours per week on content, missed opportunities because of capacity, and documented SOPs for your repeatable tasks.</div>
        </div>
      </article>
    </section>

    <section class="section" id="challenge">
      <h2>Your 30-Day Content Vault Challenge</h2>
      <div class="two-col">
        <div class="card">
          <h3>Week 1 - Audit and Build</h3>
          <ul>
            <li>Day 1-2: Export content from every platform and create your audit spreadsheet.</li>
            <li>Day 3: Set up your Notion or Airtable vault database.</li>
            <li>Day 4-5: Log existing content with tags, scores, and repurpose potential.</li>
            <li>Day 6: Define your 3-5 pillars.</li>
            <li>Day 7: Create your first 10 content templates.</li>
          </ul>
        </div>
        <div class="card">
          <h3>Week 2 - System and Strategy</h3>
          <ul>
            <li>Day 8-9: Build a 12-week content calendar skeleton.</li>
            <li>Day 10: Run a 30-idea batch session.</li>
            <li>Day 11-12: Pull 10 vault pieces for this month.</li>
            <li>Day 13: Set up your AI repurposing workflow.</li>
            <li>Day 14: Schedule your first full week from the vault.</li>
          </ul>
        </div>
        <div class="card">
          <h3>Week 3 - Create and Repurpose</h3>
          <ul>
            <li>Day 15-16: Record 3-5 new pillar pieces.</li>
            <li>Day 17-18: Edit and repurpose each piece into platform variants.</li>
            <li>Day 19: Log new content in the vault.</li>
            <li>Day 20: Send your first evergreen email from vault content.</li>
            <li>Day 21: Analyze what is performing.</li>
          </ul>
        </div>
        <div class="card">
          <h3>Week 4 - Monetize and Protect</h3>
          <ul>
            <li>Day 22-23: Identify 2-3 vault pieces that could become a product.</li>
            <li>Day 24: Set up your 3-2-1 backup system.</li>
            <li>Day 25: Create a media kit from your best-performing content.</li>
            <li>Day 26-27: Draft your first bundle or template product.</li>
            <li>Day 28-30: Publish, review the workflow, and document the SOP.</li>
          </ul>
        </div>
      </div>
    </section>

    <section class="section" id="copy-tools">
      <h2>Copy Tools</h2>
      <p class="section-intro">Use these copy blocks as quick-start assets inside the vault.</p>
      <div class="card">
        <div class="copy-row">
          <h3>Notion Vault Properties</h3>
          <button class="copy-button" data-copy="vault">Copy</button>
        </div>
        <div class="script-box" id="vault">Title
Content Type
Platform
Pillar
Topic Tag
Status
Date Published
Performance Score
Repurposed?
Repurpose Ideas
Offer/CTA
File Link
Published URL
Notes</div>
      </div>
      <div class="card">
        <div class="copy-row">
          <h3>AI Repurposing Prompt</h3>
          <button class="copy-button" data-copy="ai">Copy</button>
        </div>
        <div class="script-box" id="ai">Act as my content repurposing strategist. Based on this transcript or post, create:
1. 5 short-form video hooks
2. 1 email newsletter with subject line and CTA
3. 1 LinkedIn post
4. 1 X/Threads thread
5. 5 Instagram captions
6. 3 Pinterest pin titles and descriptions
7. 5 quotable lines for graphics

Keep my voice clear, practical, direct, and audience-first.</div>
      </div>
      <div class="card">
        <div class="copy-row">
          <h3>Weekly Vault Workflow</h3>
          <button class="copy-button" data-copy="workflow">Copy</button>
        </div>
        <div class="script-box" id="workflow">Weekly 30-minute Content Vault Review:
5 min - Add new published content to the library
10 min - Pull 3-5 pieces to repurpose this week
10 min - Review idea bank and promote 3 ideas
5 min - Archive outdated content and update performance scores</div>
      </div>
    </section>

    <section class="section" id="checklist">
      <h2>Quick Reference: Content Vault Checklist</h2>
      <div class="two-col">
        <div class="card">
          <h3>Vault Setup</h3>
          <ul class="checklist">
            <li>Idea Bank created.</li>
            <li>Content Library database created.</li>
            <li>File storage folder structure created.</li>
            <li>3-5 content pillars defined.</li>
          </ul>
        </div>
        <div class="card">
          <h3>Audit</h3>
          <ul class="checklist">
            <li>All platforms listed.</li>
            <li>Top content exported or logged.</li>
            <li>Every piece scored 1-3.</li>
            <li>Top 5 pieces selected for immediate repurposing.</li>
          </ul>
        </div>
        <div class="card">
          <h3>Repurposing</h3>
          <ul class="checklist">
            <li>One pillar piece selected.</li>
            <li>Transcript created.</li>
            <li>Short clips, email, captions, graphics, and community post drafted.</li>
            <li>Variants scheduled and logged.</li>
          </ul>
        </div>
        <div class="card">
          <h3>Protection</h3>
          <ul class="checklist">
            <li>3-2-1 backup system active.</li>
            <li>Original files stored safely.</li>
            <li>Email list and website treated as owned assets.</li>
            <li>SOP documented for weekly vault review.</li>
          </ul>
        </div>
      </div>
    </section>

    <section class="section" id="resources">
      <h2>Resource Links</h2>
      <div class="link-grid">
        <a class="lesson-link" href="https://www.notion.so/" target="_blank" rel="noreferrer">Notion</a>
        <a class="lesson-link" href="https://airtable.com/" target="_blank" rel="noreferrer">Airtable</a>
        <a class="lesson-link" href="https://www.descript.com/" target="_blank" rel="noreferrer">Descript</a>
        <a class="lesson-link" href="https://otter.ai/" target="_blank" rel="noreferrer">Otter.ai</a>
        <a class="lesson-link" href="https://www.opus.pro/" target="_blank" rel="noreferrer">Opus Clip</a>
        <a class="lesson-link" href="https://www.castmagic.io/" target="_blank" rel="noreferrer">Castmagic</a>
        <a class="lesson-link" href="https://buffer.com/" target="_blank" rel="noreferrer">Buffer</a>
        <a class="lesson-link" href="https://later.com/" target="_blank" rel="noreferrer">Later</a>
        <a class="lesson-link" href="https://repurpose.io/" target="_blank" rel="noreferrer">Repurpose.io</a>
        <a class="lesson-link" href="https://www.backblaze.com/" target="_blank" rel="noreferrer">Backblaze</a>
      </div>
      <div class="callout warning">Tool pricing and platform export steps change. Treat this as the workflow map, then check each tool before choosing your stack.</div>
    </section>

    <footer class="footer">
      <p>Module 34 - The Creator Plug Academy</p>
    </footer>
  </main>
  <script>
    document.querySelectorAll(".copy-button").forEach((button) => {
      button.addEventListener("click", async () => {
        const target = document.getElementById(button.dataset.copy);
        if (!target) return;
        await navigator.clipboard.writeText(target.innerText);
        const original = button.innerText;
        button.innerText = "Copied";
        setTimeout(() => { button.innerText = original; }, 1200);
      });
    });
  </script>
</body>
</html>
