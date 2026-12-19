<a id="mongolian-version"></a>

# HTMLLearn MN/EN — Монгол ба Англи хэлээр HTML сурах вэб програм

[🇬🇧 English version below / Англи хувилбар доор бий](#english-version)

**HTMLLearn MN/EN** нь анхан шатны сурагчдад зориулан **HTML5** хэлийг **Монгол / Англи** хос хэлээр сурах, хөтөч дээрээ шууд код бичиж үр дүнгээ тэр даруй харах, тестээр мэдлэгээ шалгах боломжтой ганц HTML файлтай интерактив сургалтын програм юм. Нэмэлт програм суулгах эсвэл сервер асаах шаардлагагүй.

---

## Онцлогууд

- **3 хэлний горим:** `🇲🇳 Монгол`, `🇬🇧 English`, болон `🌐 MN + EN` зэрэгцүүлсэн хос хэлний горимоор хүссэн үедээ шилжинэ.
- **Гэгээлэг / Харанхуй горим (Light / Dark Mode):** Харааны ачааллыг багасгах харанхуй горимын товчлууртай. Сонголт хөтөч дээр хадгалагддаг бөгөөд анх нээхэд төхөөрөмжийн тохиргоог дагана.
- **6 анхан шатны хичээл (шууд үр дүнтэй):** Хичээл бүр энгийн тайлбар, код ба тэр даруй харагдах мини урьдчилсан харагдац (`iframe`), дадлага даалгавар, санамж болон хариутай.
- **Шууд HTML турших талбар (Live Sandbox):** Код бичих үед 250ms-ийн дараа автоматаар шинэчлэгдэх хөтчийн харагч, **Компьютер / Гар утас** хэмжээ солих товч, **Цагаан / Бараан дэвсгэр** горим, хурдан шошго оруулах товчнууд болон хаагдаагүй шошго шалгагчтай.
- **12 асуулттай тест:** Сэдвээр шүүж өгөх боломжтой, шууд тайлбар болон шилдэг онооны бүртгэлтэй.
- **Шошго лавлах (Tag Cheat Sheet):** Түгээмэл 16 HTML шошго, Монгол/Англи тайлбар болон нэг товшилтоор Sandbox руу оруулж турших жишээтэй.
- **Ахиц хадгалах:** Дууссан хичээлүүд, шилдэг тестийн оноо, хэл, загвар, сүүлд бичсэн HTML код болон урьдчилсан харагдацын тохиргоог хөтчийн `localStorage`-д автоматаар хадгална.

---

## Файлын бүтэц

```text
.
├── html_learn.html   # HTMLLearn MN/EN — бүх HTML, CSS, JavaScript нэг файлд
└── README_HTML.md    # Баримт бичиг (Монгол / English)
```

---

## Ашиглах заавар

### 1. Шууд нээх (Хамгийн хялбар)
1. Энэ хавтсыг татаж авах эсвэл хуулж авна.
2. **`html_learn.html`** файл дээр хоёр удаа дарж дурын орчин үеийн хөтчөөр (Chrome, Edge, Firefox, Safari) нээнэ.
3. Дээд хэсэгт байрлах **🇲🇳 Монгол**, **🇬🇧 English**, **🌐 MN + EN** товчнуудаар хэлээ сонгоно.
4. Нар/сарны дүрстэй товчоор **Гэгээлэг / Харанхуй** горимоо солино.

### 2. Локал серверээр ажиллуулах (Сонголттой)
Ангийн дотоод сүлжээгээр хуваалцах бол:

```bash
python3 -m http.server 8000
```

Дараа нь хөтөч дээр `http://localhost:8000/html_learn.html` хаягаар орно.

> **Багш, сурагчдад зориулсан зөвлөгөө:** Бүх програм ганц `html_learn.html` файл тул USB флаш диск, Google Classroom эсвэл чатаар хуваалцахад маш хялбар. Хэрэв энэ төслийг тусдаа репозитор болгох бол `README_HTML.md` файлыг `README.md` гэж нэрлэнэ.

---

## Хичээлийн хөтөлбөр (6 хичээл)

1. **HTML бүтэц ба гарчиг (`<h1>–<h6>`)** — Нээх/хаах шошго, гарчгийн хэмжээ болон `<!-- ... -->` тайлбар бичих.
2. **Догол мөр ба текст хэлбэржүүлэх** — `<p>`, `<strong>` (тод), `<em>` (налуу), `<mark>` (тодруулах), `<br>` (мөр шилжих), `<hr>` (зураас).
3. **Холбоос ба зураг (`<a>`, `<img>`)** — Атрибутууд, `href`, `target="_blank"`, `src` болон `alt` тайлбар.
4. **Жагсаалт (`<ul>`, `<ol>`, `<li>`)** — Цэгэн болон дугаарласан жагсаалт үүсгэх.
5. **Хүснэгт үүсгэх (`<table>`)** — `<tr>` (мөр), `<th>` (толгой нүд), `<td>` (өгөгдлийн нүд) болон энгийн `<style>` загварчлал.
6. **Маягт, оролт ба товч (`<form>`)** — `<label>`, `<input>`, `<select>` / `<option>`, `<button>` ба энгийн илгээх үйлдэл.

Хичээл бүр дараах хэсгүүдийг агуулна:
- Тайлбар (Монгол, Англи эсвэл зэрэгцүүлсэн хос хэлээр)
- Жишээ код ба **шууд харагдах мини үр дүн** (`▶ Sandbox дээр засах` товчтой)
- Дадлага даалгавар (**💡 Санамж харах**, **🔑 Хариу харах**, **→ Хариуг Sandbox дээр турших**)
- **Дууссан гэж тэмдэглэх** товч болон Өмнөх / Дараагийн хичээл шилжих товчнууд

---

## Шууд HTML турших талбар (Live Sandbox)

- **Бодит цагийн харагч (`srcdoc` iframe):** HTML (мөн хүсвэл `<style>`) бичиж байх зуурт **Шууд шинэчлэх** горим идэвхтэй үед үр дүн 250ms-ийн дараа автоматаар шинэчлэгдэнэ.
- **Дэлгэцийн хэмжээ ба дэвсгэр солих:**
  - `🖥️` / `📱` товчоор **Компьютер (бүрэн өргөн)** болон **Гар утас (360px)** харагдац хооронд шилжинэ.
  - **Бараан дэвсгэр / Цагаан дэвсгэр** товчоор урьдчилсан харагдацын арын өнгийг шалгаж үзнэ.
- **5 бэлэн загвар:** *Танилцуулга карт*, *Хоолны цэс*, *Хичээлийн хуваарь*, *Санал хүсэлт*, *Өнгөлөг товч*.
- **Шошго хурдан оруулах 9 товч:** `<h1>`, `<p>`, `<strong>`, `<a>`, `<img>`, `<ul>`, `<table>`, `<button>`, `<!-- -->`.
- **Хаагдаагүй шошго шалгагч:** Түгээмэл 17 хос шошго (`h1`, `h2`, `h3`, `p`, `div`, `ul`, `ol`, `li`, `table`, `tr`, `th`, `td`, `form`, `button`, `strong`, `em`, `a`) нээгдээд хаагдаагүй бол эелдэгээр Монгол/Англи зөвлөгөө харуулна (тайлбар болон `<style>`, `<script>` доторхыг алгасдаг).
- **Удирдлагын товчнууд:** **Хуулах** (Copy), **Сэргээх** (Reset), **Цэвэрлэх** (Clear), **Харах** (Run).

---

## Тест ба Шошго лавлах

### Тест (Quizzes)
- Нийт **12 олон сонголттой асуулт** (хичээл бүрээс 2 асуулт).
- Сэдэв тус бүрээр эсвэл **Бүх сэдэв (12 асуулт)** горимоор өгөх боломжтой.
- Хариулт бүр дээр зөв/бурууг шууд зааж, хос хэлээр тайлбар өгнө.
- Хамгийн өндөр авсан онооны хувийг дээд самбарт хадгалж харуулна.

### Шошго лавлах (Tag Cheat Sheet)
- `<h1> – <h6>`, `<p>`, `<strong>`, `<em>`, `<mark>`, `<br>`, `<hr>`, `<a>`, `<img>`, `<ul> / <li>`, `<ol> / <li>`, `<table>`, `<input>`, `<button>`, `<div>`, `<!-- -->` гэсэн 16 үндсэн шошгоны Монгол/Англи тайлбар ба жишээ.
- Мөр бүрт байгаа **▶ Турших** товчоор жишээг шууд Sandbox руу оруулж үр дүнг нь харна.

---

## Гарын товчлолууд

| Товчлол | Үйлдэл |
| :--- | :--- |
| `Tab` | HTML код засварлагчид 2 хоосон зай оруулна |
| `Ctrl+Enter` / `Cmd+Enter` | Урьдчилсан харагдацыг шууд шинэчилж ажиллуулна |

---

## Хөтөч дээр хадгалагддаг өгөгдөл (`localStorage`)

| Түлхүүр (Key) | Хадгалдаг мэдээлэл |
| :--- | :--- |
| `htmllearn_mn_en_state_v1` | Хэлний горим, идэвхтэй таб ба хичээл, дууссан хичээлүүд, шилдэг тестийн оноо, сүүлд бичсэн HTML код, `autoRun`, дэлгэцийн хэмжээ (`desktop`/`mobile`), дэвсгэрийн өнгө |
| `htmllearn_theme` | `'light'` эсвэл `'dark'` горимын сонголт |

Сургалтын дундын компьютер дээр ахицыг тэглэх бол хөтчийн site data-г цэвэрлэх эсвэл DevTools Console дээр `localStorage.clear()` гэж ажиллуулна.

---

## Гадаад сангууд ба Оффлайн ажиллагаа

- **Tailwind CSS CDN** (`cdn.tailwindcss.com`) — Загвар ба зохиомж.
- **Google Fonts** (`Inter`, `JetBrains Mono`) — Үсгийн фонт.
- **placehold.co** — Зарим хичээл, загварын жишээ `<img>` зургууд.

> **Интернетгүй үед:** HTML хэл хөтөч дээр шууд ажилладаг тул **Sandbox, шууд урьдчилсан харагдац, шошго шалгагч, тест, лавлах бүгд оффлайн орчинд бүрэн ажиллана**. Зөвхөн Tailwind загвар, гадаад фонт болон `placehold.co` жишээ зургууд ачаалагдахгүй (зурагны оронд `alt` текст харагдана).

---

## Хичээл ба асуулт өөрчлөх (Багш нарт)

`html_learn.html` доторх `<script>` хэсгийн дараах массивуудыг засаж өөрийн хичээл, загвар, асуулт нэмэх боломжтой:

- **`LESSONS`** — Хичээл (`id`, `icon`, `titleEn`, `titleMn`, `descEn`, `descMn`, `code`, `challengeEn`, `challengeMn`, `hintEn`, `hintMn`, `solution`).
- **`TEMPLATES`** — Sandbox-ийн бэлэн загварууд.
- **`QUICK_TAGS`** — Хурдан оруулах шошгоны товчнууд (`label`, `snippet`).
- **`QUIZ_QUESTIONS`** — Тестийн асуултууд (`topic` талбараар хичээлийн `id`-тай холбогдоно).
- **`CHEAT_SHEET`** — Шошго лавлахын өгөгдөл (`tag`, `en`, `mn`, `example`).

---

## Онлайн байршуулах санаа

Энэ хавтсыг **GitHub Pages**, **Netlify** эсвэл сургуулийн дотоод сүлжээнд байршуулснаар сурагчид нэг холбоосоор шууд орж суралцах боломжтой.

---
---

<a id="english-version"></a>

# HTMLLearn MN/EN — Learn HTML in Mongolian & English

[🇲🇳 Монгол хувилбар руу буцах / Back to Mongolian](#mongolian-version)

**HTMLLearn MN/EN** is an interactive, single-file bilingual (**Mongolian & English**) web application built for beginner students learning **HTML5**. No installation, build step, or backend server is required—just open `html_learn.html` in any modern browser.

---

## Features

- **3 Language Modes:** Switch anytime between `🇲🇳 Монгол`, `🇬🇧 English`, and `🌐 MN + EN` side-by-side mode.
- **Light / Dark Mode:** Accessible theme toggle saved in `localStorage` that respects OS preferences on first load with no flash of the wrong theme.
- **6 Beginner Lessons with Live Mini-Previews:** Every lesson pairs its code example with an instant rendered preview (`iframe`), a practice challenge, and revealable hints and solutions.
- **Live HTML Sandbox:** Real-time sandboxed preview (`250ms` auto-update debounce), **Desktop / Mobile** viewport switching, **White / Dark BG** backdrop toggle, quick-insert tag chips, and a gentle unclosed-tag checker.
- **12-Question Quiz:** Filterable by lesson topic, with instant bilingual explanations and best-score tracking.
- **Tag Cheat Sheet:** 16 essential HTML tags with bilingual meanings and one-click **Try** buttons that load examples directly into the sandbox.
- **Automatic Progress Saving:** Stores completed lessons, best quiz percentage, language, theme, last sandbox code, and preview settings in `localStorage`.

---

## Project Structure

```text
.
├── html_learn.html   # HTMLLearn MN/EN — all HTML, CSS, and JavaScript in one file
└── README_HTML.md    # Documentation (Mongolian first, English below)
```

---

## How to Run

### Option 1: Open Directly
1. Download or clone this folder.
2. Double-click **`html_learn.html`** to open it in any modern browser (Chrome, Edge, Firefox, Safari).
3. Switch languages using **🇲🇳 Монгол**, **🇬🇧 English**, or **🌐 MN + EN** in the header.
4. Click the sun/moon button next to the language switcher to toggle **Light / Dark** mode.

### Option 2: Run with a Local Server (Optional)
To serve the site on a classroom network:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/html_learn.html`.

> **Tip for teachers:** Because the entire app lives in a single `html_learn.html` file, it is easy to share via USB drive, Google Classroom, or chat. If placing this app in its own repository, rename `README_HTML.md` to `README.md`.

---

## Curriculum (6 Beginner Lessons)

1. **HTML Structure & Headings (`<h1>–<h6>`)** — Opening/closing tags, heading hierarchy, and `<!-- ... -->` comments.
2. **Paragraphs & Text Styling** — `<p>`, `<strong>`, `<em>`, `<mark>`, `<br>`, and `<hr>`.
3. **Links & Images (`<a>`, `<img>`)** — Attributes, `href`, `target="_blank"`, `src`, and `alt` (void tag).
4. **Lists (`<ul>`, `<ol>`, `<li>`)** — Unordered bullet lists and ordered numbered lists.
5. **Tables (`<table>`, `<tr>`, `<th>`, `<td>`)** — Rows, header cells, data cells, and basic `<style>` borders.
6. **Forms, Inputs & Buttons** — `<form>`, `<label>`, `<input>`, `<select>` / `<option>`, `<button>`, and simple inline `onsubmit` feedback.

Every lesson includes:
- Explanations in Mongolian, English, or side-by-side bilingual layout
- A code example alongside a **live rendered preview** (`▶ Edit in Sandbox` button)
- A practice challenge with revealable **💡 Show Hint**, **🔑 Show Solution**, and **→ Load solution in Sandbox** controls
- A **Mark Complete** tracker and Previous / Next lesson navigation

---

## Live HTML Sandbox

- **Real-Time Sandboxed Preview (`srcdoc` iframe):** Type HTML (and optional `<style>`) on the left and watch it render automatically on the right after a 250ms debounce. Toggle **Auto-update preview** on or off anytime.
- **Responsive & Contrast Controls:**
  - Switch between `🖥️` **Desktop (100% width)** and `📱` **Mobile (360px)** preview widths.
  - Toggle **Dark BG / White BG** backdrop inside the preview frame to test contrast.
- **5 Starter Templates:** *Profile Card*, *Food Menu*, *Class Table*, *Feedback Form*, and *Color Buttons*.
- **9 Quick-Insert Tag Chips:** `<h1>`, `<p>`, `<strong>`, `<a>`, `<img>`, `<ul>`, `<table>`, `<button>`, and `<!-- -->`.
- **Gentle Unclosed-Tag Checker:** Monitors 17 common paired tags (`h1`, `h2`, `h3`, `p`, `div`, `ul`, `ol`, `li`, `table`, `tr`, `th`, `td`, `form`, `button`, `strong`, `em`, `a`), ignoring comments, `<style>`, and `<script>` blocks, and shows bilingual tips when a closing tag may be missing.
- **Toolbar Controls:** **Copy** (safe clipboard copy with toast banner), **Reset**, **Clear**, and **Run**.

---

## Quizzes & Tag Cheat Sheet

### Quizzes
- **12 multiple-choice questions** (2 per lesson).
- Filter by a single lesson or take **All Topics (12 Qs)**.
- Instant right/wrong feedback with bilingual explanations.
- Best quiz percentage is saved and displayed in the top progress bar.

### Tag Cheat Sheet
- Quick reference for 16 essential tags: `<h1> – <h6>`, `<p>`, `<strong>`, `<em>`, `<mark>`, `<br>`, `<hr>`, `<a>`, `<img>`, `<ul> / <li>`, `<ol> / <li>`, `<table>`, `<input>`, `<button>`, `<div>`, and `<!-- -->`.
- Click **▶ Try** on any row to test its example in the sandbox immediately.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Tab` | Insert 2 spaces in the HTML editor |
| `Ctrl+Enter` / `Cmd+Enter` | Force preview update immediately |

---

## Local Storage Keys

All state is stored locally in the browser (no accounts or servers):

| Key | Stores |
| :--- | :--- |
| `htmllearn_mn_en_state_v1` | Language mode, active tab/lesson, completed lessons, best quiz score, last sandbox code, `autoRun`, preview mode (`desktop`/`mobile`), preview backdrop color |
| `htmllearn_theme` | `'light'` or `'dark'` theme preference |

To reset student progress on shared lab computers, clear site data in the browser or run `localStorage.clear()` in DevTools.

---

## External Dependencies & Offline Notes

- **Tailwind CSS CDN** (`cdn.tailwindcss.com`) — Styling and layout.
- **Google Fonts** (`Inter`, `JetBrains Mono`) — UI and monospace code fonts.
- **placehold.co** — Sample `<img>` placeholder graphics inside several lessons and templates.

**Offline behavior:** Because browsers render HTML5 natively, the **sandbox, live preview, unclosed-tag checker, quizzes, and cheat sheet all work fully offline**. Without internet access, Tailwind styles, remote fonts, and `placehold.co` sample images won't load (displaying each image's `alt` text instead).

---

## Customizing Content

Teachers can easily edit or add content inside the `<script>` section of `html_learn.html`:

- **`LESSONS`** — Add lessons with `id`, `icon`, `titleEn`, `titleMn`, `descEn`, `descMn`, `code`, `challengeEn`, `challengeMn`, `hintEn`, `hintMn`, and `solution`.
- **`TEMPLATES`** — Add starter HTML snippets for the sandbox bar.
- **`QUICK_TAGS`** — Add one-click tag insertion chips (`label`, `snippet`).
- **`QUIZ_QUESTIONS`** — Add questions linked to any lesson ID via `topic`.
- **`CHEAT_SHEET`** — Add HTML tags with bilingual meanings and runnable examples.

---

## Publishing Tip

Host `html_learn.html` for free on **GitHub Pages**, **Netlify**, or a school intranet so students can access it from a single link.