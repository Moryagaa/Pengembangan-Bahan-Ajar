# Pengembangan-Bahan-Ajar
E-book untuk pembelajaran Sejarah
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>E-Book | Kolonialisme Belanda di Indonesia</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;0,700;1,300;1,400;1,600&family=Outfit:wght@300;400;500;600&family=Space+Mono:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #0D0B08;
  --surface: #141210;
  --card: #1C1915;
  --border: #2A2520;
  --cream: #F2E8D5;
  --muted: #7A6F60;
  --orange: #D4521E;
  --gold: #C89A2A;
  --red: #A83228;
  --green: #3A7A5A;
  --text: #E8DDD0;
  --text-dim: #9A8F82;
}

* { margin: 0; padding: 0; box-sizing: border-box; }

html { scroll-behavior: smooth; }

body {
  background: var(--bg);
  color: var(--text);
  font-family: 'Outfit', sans-serif;
  font-weight: 300;
  min-height: 100vh;
  cursor: default;
}

/* ===== SIDEBAR NAV ===== */
.sidebar {
  position: fixed;
  left: 0; top: 0; bottom: 0;
  width: 260px;
  background: var(--surface);
  border-right: 1px solid var(--border);
  z-index: 100;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  transition: transform 0.3s cubic-bezier(0.4,0,0.2,1);
}

.sidebar-logo {
  padding: 28px 24px 20px;
  border-bottom: 1px solid var(--border);
}

.sidebar-logo .tag {
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: 3px;
  color: var(--orange);
  text-transform: uppercase;
  margin-bottom: 8px;
}

.sidebar-logo h2 {
  font-family: 'Cormorant Garamond', serif;
  font-size: 18px;
  font-weight: 600;
  color: var(--cream);
  line-height: 1.3;
}

.progress-bar-wrap {
  padding: 16px 24px;
  border-bottom: 1px solid var(--border);
}

.progress-label {
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: 2px;
  color: var(--muted);
  text-transform: uppercase;
  margin-bottom: 8px;
  display: flex;
  justify-content: space-between;
}

.progress-track {
  height: 3px;
  background: var(--border);
  border-radius: 2px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--orange), var(--gold));
  border-radius: 2px;
  transition: width 0.4s ease;
  width: 0%;
}

.nav-list {
  flex: 1;
  overflow-y: auto;
  padding: 12px 0;
}

.nav-list::-webkit-scrollbar { width: 3px; }
.nav-list::-webkit-scrollbar-track { background: transparent; }
.nav-list::-webkit-scrollbar-thumb { background: var(--border); border-radius: 2px; }

.nav-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 24px;
  cursor: pointer;
  transition: all 0.2s;
  border-left: 2px solid transparent;
  position: relative;
}

.nav-item:hover { background: rgba(212,82,30,0.06); }
.nav-item.active {
  border-left-color: var(--orange);
  background: rgba(212,82,30,0.1);
}

.nav-num {
  font-family: 'Space Mono', monospace;
  font-size: 10px;
  color: var(--muted);
  width: 20px;
  flex-shrink: 0;
}

.nav-item.active .nav-num { color: var(--orange); }

.nav-text {
  font-size: 13px;
  font-weight: 400;
  color: var(--text-dim);
  line-height: 1.3;
}

.nav-item.active .nav-text { color: var(--cream); font-weight: 500; }

.nav-done {
  margin-left: auto;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: var(--green);
  display: none;
  align-items: center;
  justify-content: center;
  font-size: 9px;
  flex-shrink: 0;
}

.nav-item.done .nav-done { display: flex; }

.sidebar-footer {
  padding: 16px 24px;
  border-top: 1px solid var(--border);
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  color: var(--muted);
  letter-spacing: 1px;
}

/* ===== MAIN CONTENT ===== */
.main {
  margin-left: 260px;
  min-height: 100vh;
}

/* ===== PAGE ===== */
.page {
  display: none;
  min-height: 100vh;
  animation: fadeSlide 0.5s ease;
}

.page.active { display: block; }

@keyframes fadeSlide {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

/* ===== COVER PAGE ===== */
.cover-page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 80px 64px;
  position: relative;
  overflow: hidden;
}

.cover-page::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse at 80% 20%, rgba(212,82,30,0.15) 0%, transparent 60%),
              radial-gradient(ellipse at 20% 80%, rgba(200,154,42,0.1) 0%, transparent 50%);
}

.cover-grid-bg {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(42,37,32,0.4) 1px, transparent 1px),
    linear-gradient(90deg, rgba(42,37,32,0.4) 1px, transparent 1px);
  background-size: 60px 60px;
  pointer-events: none;
}

.cover-eyebrow {
  font-family: 'Space Mono', monospace;
  font-size: 10px;
  letter-spacing: 5px;
  color: var(--orange);
  text-transform: uppercase;
  margin-bottom: 32px;
  position: relative;
  display: flex;
  align-items: center;
  gap: 16px;
}

.cover-eyebrow::before {
  content: '';
  width: 40px;
  height: 1px;
  background: var(--orange);
  display: inline-block;
}

.cover-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(56px, 8vw, 100px);
  font-weight: 700;
  line-height: 0.9;
  letter-spacing: -2px;
  color: var(--cream);
  position: relative;
  margin-bottom: 8px;
}

.cover-title span {
  display: block;
  color: var(--orange);
  font-style: italic;
}

.cover-subtitle {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(28px, 4vw, 48px);
  font-weight: 300;
  color: var(--text-dim);
  margin-bottom: 48px;
  position: relative;
}

.cover-meta {
  display: flex;
  gap: 40px;
  flex-wrap: wrap;
  position: relative;
  margin-bottom: 64px;
}

.cover-meta-item {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.cover-meta-label {
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: 3px;
  color: var(--muted);
  text-transform: uppercase;
}

.cover-meta-value {
  font-size: 14px;
  font-weight: 500;
  color: var(--cream);
}

.start-btn {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  padding: 16px 32px;
  background: var(--orange);
  color: white;
  border: none;
  font-family: 'Outfit', sans-serif;
  font-size: 14px;
  font-weight: 500;
  letter-spacing: 1px;
  cursor: pointer;
  position: relative;
  transition: all 0.2s;
  clip-path: polygon(0 0, calc(100% - 10px) 0, 100% 10px, 100% 100%, 10px 100%, 0 calc(100% - 10px));
}

.start-btn:hover { background: #E56830; transform: translateY(-2px); }

.cover-voc {
  position: absolute;
  right: 64px;
  bottom: 64px;
  font-family: 'Cormorant Garamond', serif;
  font-size: 200px;
  font-weight: 700;
  color: rgba(212,82,30,0.04);
  letter-spacing: -10px;
  pointer-events: none;
  line-height: 1;
}

/* ===== CONTENT PAGES ===== */
.page-inner {
  max-width: 820px;
  margin: 0 auto;
  padding: 64px 48px;
}

.chapter-header {
  margin-bottom: 48px;
  padding-bottom: 32px;
  border-bottom: 1px solid var(--border);
}

.chapter-num {
  font-family: 'Space Mono', monospace;
  font-size: 10px;
  letter-spacing: 4px;
  color: var(--orange);
  text-transform: uppercase;
  margin-bottom: 16px;
  display: flex;
  align-items: center;
  gap: 12px;
}

.chapter-num::after {
  content: '';
  flex: 1;
  max-width: 60px;
  height: 1px;
  background: var(--orange);
  opacity: 0.4;
}

.chapter-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(36px, 5vw, 56px);
  font-weight: 700;
  line-height: 1.05;
  color: var(--cream);
  letter-spacing: -1px;
}

.chapter-title em { color: var(--orange); font-style: italic; }

.chapter-intro {
  font-family: 'Cormorant Garamond', serif;
  font-size: 20px;
  font-weight: 300;
  font-style: italic;
  color: var(--text-dim);
  line-height: 1.7;
  margin-top: 16px;
}

/* ===== TYPOGRAPHY ===== */
.body-text {
  font-size: 15px;
  font-weight: 300;
  line-height: 1.85;
  color: var(--text);
  margin-bottom: 20px;
}

.body-text strong { font-weight: 600; color: var(--cream); }

.section-head {
  font-family: 'Cormorant Garamond', serif;
  font-size: 24px;
  font-weight: 600;
  color: var(--cream);
  margin: 40px 0 12px;
}

/* ===== CALLOUT BOXES ===== */
.callout {
  border-left: 3px solid var(--orange);
  padding: 20px 24px;
  background: rgba(212,82,30,0.07);
  margin: 28px 0;
  border-radius: 0 4px 4px 0;
}

.callout-label {
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: 3px;
  color: var(--orange);
  text-transform: uppercase;
  margin-bottom: 8px;
}

.callout p {
  font-size: 14px;
  line-height: 1.7;
  color: var(--text);
}

.callout.gold { border-left-color: var(--gold); background: rgba(200,154,42,0.07); }
.callout.gold .callout-label { color: var(--gold); }

/* ===== STAT CARDS ===== */
.stat-row {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  gap: 16px;
  margin: 28px 0;
}

.stat-card {
  background: var(--card);
  border: 1px solid var(--border);
  padding: 24px 20px;
  border-radius: 2px;
  position: relative;
  overflow: hidden;
}

.stat-card::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 2px;
  background: var(--orange);
}

.stat-card.gold::before { background: var(--gold); }
.stat-card.red::before { background: var(--red); }

.stat-num {
  font-family: 'Cormorant Garamond', serif;
  font-size: 44px;
  font-weight: 700;
  color: var(--cream);
  line-height: 1;
  margin-bottom: 4px;
}

.stat-unit {
  font-family: 'Space Mono', monospace;
  font-size: 10px;
  color: var(--orange);
  letter-spacing: 1px;
}

.stat-desc {
  font-size: 12px;
  color: var(--text-dim);
  margin-top: 8px;
  line-height: 1.4;
}

/* ===== TIMELINE STRIP ===== */
.tl-strip {
  position: relative;
  margin: 32px 0;
}

.tl-line {
  position: absolute;
  left: 0; right: 0;
  top: 20px;
  height: 2px;
  background: linear-gradient(90deg, var(--orange), var(--gold));
}

.tl-points {
  display: flex;
  justify-content: space-between;
  position: relative;
  padding-bottom: 80px;
}

.tl-point {
  display: flex;
  flex-direction: column;
  align-items: center;
  cursor: pointer;
  position: relative;
  flex: 1;
}

.tl-dot-outer {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: var(--card);
  border: 2px solid var(--orange);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  z-index: 2;
  position: relative;
}

.tl-point:hover .tl-dot-outer,
.tl-point.selected .tl-dot-outer {
  background: var(--orange);
  transform: scale(1.2);
  box-shadow: 0 0 20px rgba(212,82,30,0.4);
}

.tl-dot-inner {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--orange);
  transition: background 0.2s;
}

.tl-point:hover .tl-dot-inner,
.tl-point.selected .tl-dot-inner { background: white; }

.tl-year-label {
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  color: var(--muted);
  margin-top: 10px;
  letter-spacing: 1px;
  text-align: center;
}

.tl-point.selected .tl-year-label { color: var(--orange); }

.tl-detail {
  display: none;
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
  top: 55px;
  width: 200px;
  background: var(--card);
  border: 1px solid var(--border);
  border-top: 2px solid var(--orange);
  padding: 12px 14px;
  border-radius: 2px;
  z-index: 10;
  pointer-events: none;
}

.tl-point.selected .tl-detail { display: block; }

.tl-detail h4 {
  font-family: 'Cormorant Garamond', serif;
  font-size: 14px;
  font-weight: 600;
  color: var(--cream);
  margin-bottom: 4px;
}

.tl-detail p {
  font-size: 11px;
  color: var(--text-dim);
  line-height: 1.5;
}

/* ===== QUIZ ===== */
.quiz-wrap {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 4px;
  padding: 32px;
  margin: 32px 0;
}

.quiz-tag {
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: 3px;
  color: var(--gold);
  text-transform: uppercase;
  margin-bottom: 16px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.quiz-tag::before {
  content: '?';
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: rgba(200,154,42,0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 10px;
  color: var(--gold);
}

.quiz-q {
  font-family: 'Cormorant Garamond', serif;
  font-size: 20px;
  font-weight: 600;
  color: var(--cream);
  line-height: 1.4;
  margin-bottom: 20px;
}

.quiz-options {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 16px;
}

.quiz-opt {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  padding: 12px 16px;
  border: 1px solid var(--border);
  border-radius: 3px;
  cursor: pointer;
  transition: all 0.2s;
  background: var(--surface);
  font-size: 14px;
  color: var(--text);
  text-align: left;
  width: 100%;
}

.quiz-opt:hover { border-color: var(--gold); background: rgba(200,154,42,0.05); }
.quiz-opt.correct { border-color: var(--green); background: rgba(58,122,90,0.15); color: var(--cream); }
.quiz-opt.wrong { border-color: var(--red); background: rgba(168,50,40,0.15); color: var(--text-dim); }
.quiz-opt.disabled { cursor: default; pointer-events: none; }

.quiz-letter {
  font-family: 'Space Mono', monospace;
  font-size: 10px;
  color: var(--muted);
  flex-shrink: 0;
  margin-top: 2px;
}

.quiz-feedback {
  display: none;
  padding: 12px 16px;
  border-radius: 3px;
  font-size: 13px;
  line-height: 1.6;
  margin-top: 8px;
}

.quiz-feedback.show { display: block; }
.quiz-feedback.ok { background: rgba(58,122,90,0.2); border: 1px solid var(--green); color: #7EC8A0; }
.quiz-feedback.fail { background: rgba(168,50,40,0.2); border: 1px solid var(--red); color: #E08080; }

/* ===== ACCORDION ===== */
.accordion { margin: 20px 0; }

.acc-item {
  border: 1px solid var(--border);
  border-radius: 2px;
  margin-bottom: 8px;
  overflow: hidden;
}

.acc-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 20px;
  cursor: pointer;
  background: var(--card);
  transition: background 0.2s;
  gap: 12px;
}

.acc-header:hover { background: rgba(212,82,30,0.08); }

.acc-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: 18px;
  font-weight: 600;
  color: var(--cream);
  flex: 1;
}

.acc-year {
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  color: var(--orange);
  letter-spacing: 2px;
  flex-shrink: 0;
}

.acc-icon {
  width: 20px;
  height: 20px;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  color: var(--muted);
  transition: transform 0.3s;
}

.acc-item.open .acc-icon { transform: rotate(180deg); color: var(--orange); }

.acc-body {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.4s ease;
}

.acc-inner {
  padding: 16px 20px 20px;
  font-size: 14px;
  line-height: 1.75;
  color: var(--text);
  border-top: 1px solid var(--border);
}

/* ===== COMPARE TABLE ===== */
.compare-table {
  width: 100%;
  border-collapse: collapse;
  margin: 24px 0;
  font-size: 13px;
}

.compare-table th {
  background: rgba(212,82,30,0.15);
  color: var(--orange);
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: 2px;
  text-transform: uppercase;
  padding: 12px 16px;
  text-align: left;
  border-bottom: 2px solid var(--orange);
}

.compare-table td {
  padding: 12px 16px;
  border-bottom: 1px solid var(--border);
  color: var(--text);
  vertical-align: top;
  line-height: 1.6;
}

.compare-table tr:hover td { background: rgba(255,255,255,0.02); }

/* ===== PAGE NAV ===== */
.page-nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 64px;
  padding-top: 32px;
  border-top: 1px solid var(--border);
}

.nav-btn {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 20px;
  border: 1px solid var(--border);
  background: transparent;
  color: var(--text-dim);
  font-family: 'Outfit', sans-serif;
  font-size: 13px;
  cursor: pointer;
  transition: all 0.2s;
  border-radius: 2px;
}

.nav-btn:hover:not(:disabled) { border-color: var(--orange); color: var(--cream); }
.nav-btn:disabled { opacity: 0.3; cursor: default; }

.nav-btn.next { background: var(--orange); border-color: var(--orange); color: white; font-weight: 500; }
.nav-btn.next:hover { background: #E56830; }

.page-indicator {
  font-family: 'Space Mono', monospace;
  font-size: 10px;
  color: var(--muted);
  letter-spacing: 2px;
}

/* ===== HIGHLIGHT ===== */
.highlight {
  background: rgba(212,82,30,0.15);
  border-radius: 2px;
  padding: 0 4px;
  color: var(--cream);
}

/* ===== DRAG DROP ACTIVITY ===== */
.drag-activity {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 4px;
  padding: 28px;
  margin: 28px 0;
}

.drag-tag {
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: 3px;
  color: var(--green);
  text-transform: uppercase;
  margin-bottom: 12px;
}

.drag-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: 18px;
  font-weight: 600;
  color: var(--cream);
  margin-bottom: 20px;
  line-height: 1.3;
}

.drag-cols {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.drag-col-label {
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: 2px;
  color: var(--muted);
  text-transform: uppercase;
  margin-bottom: 10px;
}

.drop-zone {
  min-height: 120px;
  border: 2px dashed var(--border);
  border-radius: 3px;
  padding: 10px;
  transition: border-color 0.2s, background 0.2s;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.drop-zone.over { border-color: var(--orange); background: rgba(212,82,30,0.05); }
.drop-zone.correct-zone { border-color: var(--green); background: rgba(58,122,90,0.08); }

.drag-items-pool {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 16px;
}

.drag-chip {
  padding: 6px 12px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 3px;
  font-size: 12px;
  color: var(--text);
  cursor: grab;
  transition: all 0.2s;
  user-select: none;
}

.drag-chip:hover { border-color: var(--orange); background: rgba(212,82,30,0.1); color: var(--cream); }
.drag-chip.dragging { opacity: 0.4; }
.drag-chip.placed { background: var(--card); border-color: var(--green); color: var(--cream); cursor: default; }

.drag-check-btn {
  margin-top: 12px;
  padding: 10px 20px;
  background: transparent;
  border: 1px solid var(--green);
  color: var(--green);
  font-family: 'Outfit', sans-serif;
  font-size: 12px;
  letter-spacing: 1px;
  cursor: pointer;
  transition: all 0.2s;
  border-radius: 2px;
}

.drag-check-btn:hover { background: rgba(58,122,90,0.15); }

/* ===== REFLECTION ===== */
.reflection-box {
  background: rgba(200,154,42,0.06);
  border: 1px solid rgba(200,154,42,0.2);
  border-radius: 4px;
  padding: 28px;
  margin: 32px 0;
}

.reflection-label {
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: 3px;
  color: var(--gold);
  text-transform: uppercase;
  margin-bottom: 12px;
}

.reflection-prompt {
  font-family: 'Cormorant Garamond', serif;
  font-size: 18px;
  font-style: italic;
  color: var(--cream);
  line-height: 1.5;
  margin-bottom: 16px;
}

.reflection-textarea {
  width: 100%;
  min-height: 100px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 3px;
  padding: 14px;
  color: var(--text);
  font-family: 'Outfit', sans-serif;
  font-size: 13px;
  line-height: 1.6;
  resize: vertical;
  transition: border-color 0.2s;
}

.reflection-textarea:focus { outline: none; border-color: var(--gold); }
.reflection-textarea::placeholder { color: var(--muted); }

.save-reflection-btn {
  margin-top: 10px;
  padding: 10px 20px;
  background: var(--gold);
  border: none;
  color: var(--bg);
  font-family: 'Outfit', sans-serif;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 1px;
  cursor: pointer;
  transition: all 0.2s;
  border-radius: 2px;
}

.save-reflection-btn:hover { background: #DBA830; }

.saved-note {
  display: none;
  font-family: 'Space Mono', monospace;
  font-size: 10px;
  color: var(--green);
  letter-spacing: 1px;
  margin-top: 8px;
}

/* ===== CERTIFICATE ===== */
.certificate {
  border: 1px solid var(--gold);
  padding: 48px;
  margin: 32px 0;
  text-align: center;
  position: relative;
  background: linear-gradient(135deg, rgba(200,154,42,0.05), transparent);
}

.certificate::before,
.certificate::after {
  content: '';
  position: absolute;
  width: 20px;
  height: 20px;
  border-color: var(--gold);
  border-style: solid;
}

.certificate::before { top: 8px; left: 8px; border-width: 2px 0 0 2px; }
.certificate::after { bottom: 8px; right: 8px; border-width: 0 2px 2px 0; }

.cert-label {
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: 4px;
  color: var(--gold);
  text-transform: uppercase;
  margin-bottom: 24px;
}

.cert-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: 36px;
  font-weight: 700;
  color: var(--cream);
  margin-bottom: 8px;
}

.cert-name-field {
  font-family: 'Cormorant Garamond', serif;
  font-size: 24px;
  font-style: italic;
  color: var(--gold);
  border: none;
  border-bottom: 1px solid var(--gold);
  background: transparent;
  text-align: center;
  width: 300px;
  padding: 4px;
  margin: 16px 0;
  color: var(--gold);
}

.cert-name-field:focus { outline: none; }

.cert-body {
  font-size: 14px;
  color: var(--text-dim);
  max-width: 400px;
  margin: 0 auto 24px;
  line-height: 1.7;
}

/* ===== MOBILE TOGGLE ===== */
.mobile-toggle {
  display: none;
  position: fixed;
  bottom: 24px;
  left: 24px;
  z-index: 200;
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: var(--orange);
  border: none;
  color: white;
  font-size: 18px;
  cursor: pointer;
  box-shadow: 0 4px 16px rgba(212,82,30,0.4);
}

@media (max-width: 900px) {
  .sidebar { transform: translateX(-100%); }
  .sidebar.open { transform: translateX(0); }
  .main { margin-left: 0; }
  .mobile-toggle { display: flex; align-items: center; justify-content: center; }
  .page-inner { padding: 40px 24px; }
  .cover-page { padding: 48px 24px; }
  .drag-cols { grid-template-columns: 1fr; }
  .tl-points { overflow-x: auto; min-width: 600px; }
  .tl-strip { overflow-x: auto; }
  .cover-voc { display: none; }
}
</style>
</head>
<body>

<!-- SIDEBAR -->
<nav class="sidebar" id="sidebar">
  <div class="sidebar-logo">
    <div class="tag">E-Book Interaktif</div>
    <h2>Kolonialisme Belanda di Indonesia</h2>
  </div>

  <div class="progress-bar-wrap">
    <div class="progress-label">
      <span>Progres Belajar</span>
      <span id="prog-pct">0%</span>
    </div>
    <div class="progress-track">
      <div class="progress-fill" id="prog-fill"></div>
    </div>
  </div>

  <div class="nav-list">
    <div class="nav-item active" onclick="goTo(0)">
      <span class="nav-num">00</span>
      <span class="nav-text">Halaman Judul</span>
      <span class="nav-done">✓</span>
    </div>
    <div class="nav-item" onclick="goTo(1)">
      <span class="nav-num">01</span>
      <span class="nav-text">Latar Belakang & VOC</span>
      <span class="nav-done">✓</span>
    </div>
    <div class="nav-item" onclick="goTo(2)">
      <span class="nav-num">02</span>
      <span class="nav-text">Kronologi Interaktif</span>
      <span class="nav-done">✓</span>
    </div>
    <div class="nav-item" onclick="goTo(3)">
      <span class="nav-num">03</span>
      <span class="nav-text">Sistem Tanam Paksa</span>
      <span class="nav-done">✓</span>
    </div>
    <div class="nav-item" onclick="goTo(4)">
      <span class="nav-num">04</span>
      <span class="nav-text">Perlawanan Rakyat</span>
      <span class="nav-done">✓</span>
    </div>
    <div class="nav-item" onclick="goTo(5)">
      <span class="nav-num">05</span>
      <span class="nav-text">Latihan Soal</span>
      <span class="nav-done">✓</span>
    </div>
    <div class="nav-item" onclick="goTo(6)">
      <span class="nav-num">06</span>
      <span class="nav-text">Refleksi & Penutup</span>
      <span class="nav-done">✓</span>
    </div>
  </div>

  <div class="sidebar-footer">SMA/MA Kelas X &nbsp;·&nbsp; Kurikulum Merdeka</div>
</nav>

<!-- MOBILE TOGGLE -->
<button class="mobile-toggle" onclick="toggleSidebar()">☰</button>

<!-- MAIN -->
<div class="main">

  <!-- PAGE 0: COVER -->
  <div class="page active" id="p0">
    <div class="cover-page">
      <div class="cover-grid-bg"></div>
      <div class="cover-eyebrow">E-Book Interaktif · Sejarah Indonesia</div>
      <h1 class="cover-title">
        Kolonialisme
        <span>Belanda</span>
      </h1>
      <p class="cover-subtitle">di Indonesia</p>
      <div class="cover-meta">
        <div class="cover-meta-item">
          <span class="cover-meta-label">Jenjang</span>
          <span class="cover-meta-value">SMA/MA Kelas X</span>
        </div>
        <div class="cover-meta-item">
          <span class="cover-meta-label">Kurikulum</span>
          <span class="cover-meta-value">Merdeka Belajar</span>
        </div>
        <div class="cover-meta-item">
          <span class="cover-meta-label">Halaman</span>
          <span class="cover-meta-value">6 Bab Interaktif</span>
        </div>
        <div class="cover-meta-item">
          <span class="cover-meta-label">Waktu</span>
          <span class="cover-meta-value">± 45 Menit</span>
        </div>
      </div>
      <button class="start-btn" onclick="goTo(1)">
        Mulai Membaca &nbsp; →
      </button>
      <div class="cover-voc">VOC</div>
    </div>
  </div>

  <!-- PAGE 1: VOC -->
  <div class="page" id="p1">
    <div class="page-inner">
      <div class="chapter-header">
        <div class="chapter-num">Bab 01</div>
        <h1 class="chapter-title">Latar Belakang &<br><em>Kedatangan VOC</em></h1>
        <p class="chapter-intro">Bagaimana sebuah perusahaan dagang bisa berubah menjadi mesin penjajahan yang menguasai Nusantara selama dua abad?</p>
      </div>

      <p class="body-text">Pada akhir abad ke-16, Eropa sedang dalam euforia pencarian rempah-rempah. Portugal telah lebih dulu menguasai jalur perdagangan ke Asia, sementara Belanda — yang baru saja merdeka dari Spanyol — bernafsu merebut bagian dari kue perdagangan global yang menggiurkan.</p>

      <p class="body-text">Tahun <strong>1596</strong>, Cornelis de Houtman memimpin ekspedisi pertama Belanda ke Banten. Hubungan awal dengan penguasa lokal tidak baik — mereka dianggap arogan dan sulit bernegosiasi. Namun ekspedisi ini membuktikan satu hal penting: jalur langsung ke sumber rempah-rempah adalah mungkin.</p>

      <div class="callout">
        <div class="callout-label">Fakta Kunci</div>
        <p>VOC (Vereenigde Oostindische Compagnie) didirikan pada <strong>20 Maret 1602</strong> oleh Parlemen Belanda. Ia bukan sekadar perusahaan dagang biasa — VOC diberikan hak istimewa untuk mencetak uang, membentuk pasukan, dan membuat perjanjian dengan kerajaan-kerajaan lokal. Ini adalah cikal bakal imperialisme modern.</p>
      </div>

      <div class="stat-row">
        <div class="stat-card">
          <div class="stat-num">1602</div>
          <div class="stat-unit">TAHUN BERDIRI</div>
          <div class="stat-desc">VOC resmi didirikan sebagai perusahaan saham pertama di dunia</div>
        </div>
        <div class="stat-card gold">
          <div class="stat-num">197</div>
          <div class="stat-unit">TAHUN BEROPERASI</div>
          <div class="stat-desc">VOC beroperasi dari 1602 hingga pembubarannya 1799</div>
        </div>
        <div class="stat-card red">
          <div class="stat-num">40K+</div>
          <div class="stat-unit">KAPAL VOC</div>
          <div class="stat-desc">Estimasi kapal yang berlayar ke Asia selama masa operasi VOC</div>
        </div>
      </div>

      <div class="section-head">Strategi Kunci VOC: Divide et Impera</div>
      <p class="body-text">VOC sangat piawai memainkan konflik antar kerajaan lokal. Mereka masuk sebagai sekutu, lalu perlahan-lahan mendominasi. Strategi <span class="highlight">devide et impera</span> (pecah belah dan kuasai) ini terbukti ampuh menghancurkan solidaritas kerajaan-kerajaan Nusantara yang seharusnya bisa bersatu menghadapi penjajah.</p>

      <p class="body-text">Ketika VOC akhirnya bangkrut pada <strong>1799</strong> akibat korupsi masif dan salah urus keuangan, seluruh aset dan wilayahnya diserahkan ke pemerintah Kerajaan Belanda. Penjajahan tidak berakhir — ia justru berganti wajah: dari perusahaan menjadi negara kolonial.</p>

      <div class="callout gold">
        <div class="callout-label">Pertanyaan Reflektif</div>
        <p>Mengapa VOC yang awalnya datang sebagai pedagang bisa berubah menjadi kekuatan penjajah? Faktor apa dalam sistem VOC yang memungkinkan transformasi tersebut terjadi?</p>
      </div>

      <div class="page-nav">
        <button class="nav-btn" disabled>← Sebelumnya</button>
        <span class="page-indicator">01 / 06</span>
        <button class="nav-btn next" onclick="goTo(2)">Berikutnya →</button>
      </div>
    </div>
  </div>

  <!-- PAGE 2: TIMELINE -->
  <div class="page" id="p2">
    <div class="page-inner">
      <div class="chapter-header">
        <div class="chapter-num">Bab 02</div>
        <h1 class="chapter-title">Kronologi<br><em>Interaktif</em></h1>
        <p class="chapter-intro">Klik setiap titik untuk melihat detail peristiwa. Jelajahi 350 tahun sejarah kolonialisme Belanda di Indonesia.</p>
      </div>

      <div class="tl-strip">
        <div class="tl-line"></div>
        <div class="tl-points" id="tlPoints">
          <!-- generated by JS -->
        </div>
      </div>

      <div class="section-head">Perlawanan: Mengapa Selalu Gagal?</div>
      <p class="body-text">Setiap perlawanan besar terhadap Belanda — dari Pattimura hingga Diponegoro — pada akhirnya berhasil dipadamkan. Mengapa? Bukan karena kurangnya keberanian, melainkan karena <strong>fragmentasi</strong>: perlawanan bersifat lokal, sementara Belanda datang dengan sistem yang terorganisir secara global.</p>

      <p class="body-text">Ironisnya, justru sistem pendidikan kolonial yang dibuka dalam kebijakan Etische Politiek (Politik Etis) melahirkan generasi terdidik yang kemudian menjadi pemimpin pergerakan nasional. Dari rahim penjajahan lahir benih-benih kemerdekaan.</p>

      <div class="accordion" id="acc1">
        <!-- generated by JS -->
      </div>

      <div class="page-nav">
        <button class="nav-btn" onclick="goTo(1)">← Sebelumnya</button>
        <span class="page-indicator">02 / 06</span>
        <button class="nav-btn next" onclick="goTo(3)">Berikutnya →</button>
      </div>
    </div>
  </div>

  <!-- PAGE 3: TANAM PAKSA -->
  <div class="page" id="p3">
    <div class="page-inner">
      <div class="chapter-header">
        <div class="chapter-num">Bab 03</div>
        <h1 class="chapter-title">Sistem<br><em>Tanam Paksa</em></h1>
        <p class="chapter-intro">Cultuurstelsel — sistem yang mengubah petani Indonesia menjadi buruh untuk mengisi kas Belanda yang kosong.</p>
      </div>

      <p class="body-text">Setelah perang mahal melawan Diponegoro (1825–1830) dan Belgia (1830–1839), kas Belanda hampir kosong. Gubernur Jenderal <strong>Johannes van den Bosch</strong> membawa solusi brutal: sistem Tanam Paksa.</p>

      <p class="body-text">Mekanismenya sederhana namun menindas: setiap desa wajib menyerahkan <span class="highlight">1/5 (20%) lahannya</span> untuk ditanami komoditas ekspor pilihan pemerintah — kopi, tebu, nila, teh — atau jika tidak punya lahan, wajib bekerja selama <span class="highlight">66 hari per tahun</span> tanpa bayaran. Kegagalan panen menjadi tanggungan petani.</p>

      <div class="stat-row">
        <div class="stat-card">
          <div class="stat-num">1/5</div>
          <div class="stat-unit">LAHAN DISITA</div>
          <div class="stat-desc">Atau 66 hari kerja paksa per tahun</div>
        </div>
        <div class="stat-card gold">
          <div class="stat-num">832M</div>
          <div class="stat-unit">GULDEN KEUNTUNGAN</div>
          <div class="stat-desc">Diraup Belanda dari tanam paksa (1830–1877)</div>
        </div>
        <div class="stat-card red">
          <div class="stat-num">200K+</div>
          <div class="stat-unit">JIWA MENINGGAL</div>
          <div class="stat-desc">Akibat kelaparan di Cirebon & Demak (1840-an)</div>
        </div>
      </div>

      <div class="section-head">Dampak Dua Sisi: Aktivitas Klasifikasi</div>
      <p class="body-text" style="margin-bottom:4px;">Seret setiap dampak ke kolom yang tepat:</p>

      <div class="drag-activity">
        <div class="drag-tag">Aktivitas Interaktif</div>
        <div class="drag-title">Klasifikasikan: Mana dampak langsung, mana dampak tidak langsung (paradoks)?</div>
        <div class="drag-items-pool" id="dragPool"></div>
        <div class="drag-cols">
          <div>
            <div class="drag-col-label">Dampak Langsung (Negatif)</div>
            <div class="drop-zone" id="zone-negatif" ondragover="allowDrop(event)" ondrop="drop(event,'negatif')"></div>
          </div>
          <div>
            <div class="drag-col-label">Dampak Tidak Langsung (Paradoks)</div>
            <div class="drop-zone" id="zone-paradoks" ondragover="allowDrop(event)" ondrop="drop(event,'paradoks')"></div>
          </div>
        </div>
        <button class="drag-check-btn" onclick="checkDrag()">Cek Jawaban ✓</button>
        <div id="drag-result" style="display:none;margin-top:12px;font-size:13px;color:var(--text-dim);"></div>
      </div>

      <div class="section-head">Kritik dari Dalam: Max Havelaar</div>
      <p class="body-text">Eduard Douwes Dekker, seorang pegawai kolonial Belanda yang menulis dengan nama pena <strong>Multatuli</strong>, menerbitkan novel <em>Max Havelaar</em> pada 1860. Novel ini mengekspos kekejaman sistem Tanam Paksa dari perspektif orang dalam.</p>

      <div class="callout">
        <div class="callout-label">Dampak Buku Max Havelaar</div>
        <p>Novel ini mengguncang opini publik Belanda dan menjadi salah satu faktor yang mendorong penghapusan bertahap Tanam Paksa melalui Undang-Undang Agraria 1870. Ini membuktikan bahwa perlawanan tidak selalu harus bersenjata — pena pun bisa menjadi alat perubahan.</p>
      </div>

      <div class="page-nav">
        <button class="nav-btn" onclick="goTo(2)">← Sebelumnya</button>
        <span class="page-indicator">03 / 06</span>
        <button class="nav-btn next" onclick="goTo(4)">Berikutnya →</button>
      </div>
    </div>
  </div>

  <!-- PAGE 4: PERLAWANAN -->
  <div class="page" id="p4">
    <div class="page-inner">
      <div class="chapter-header">
        <div class="chapter-num">Bab 04</div>
        <h1 class="chapter-title">Perlawanan<br><em>Rakyat Indonesia</em></h1>
        <p class="chapter-intro">Rakyat Indonesia tidak pernah pasrah. Dari Maluku hingga Aceh, dari perang senjata hingga pena dan organisasi.</p>
      </div>

      <p class="body-text">Narasi bahwa rakyat Indonesia diam saja selama penjajahan adalah narasi yang salah. Perlawanan terjadi di mana-mana, dalam berbagai bentuk dan skala. Yang membedakan adalah strategi dan konteksnya.</p>

      <table class="compare-table">
        <thead>
          <tr>
            <th>Perlawanan</th>
            <th>Tahun</th>
            <th>Pemimpin</th>
            <th>Faktor Utama</th>
            <th>Hasil</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><strong>Perlawanan Pattimura</strong></td>
            <td>1817</td>
            <td>Thomas Matulessy</td>
            <td>Monopoli rempah & kerja paksa VOC</td>
            <td>Dipadamkan; Pattimura dihukum gantung</td>
          </tr>
          <tr>
            <td><strong>Perang Padri</strong></td>
            <td>1821–1837</td>
            <td>Tuanku Imam Bonjol</td>
            <td>Konflik adat-Islam + intervensi Belanda</td>
            <td>Dipadamkan; Imam Bonjol diasingkan</td>
          </tr>
          <tr>
            <td><strong>Perang Diponegoro</strong></td>
            <td>1825–1830</td>
            <td>Pangeran Diponegoro</td>
            <td>Rampasan tanah, penghinaan budaya Jawa</td>
            <td>Dipadamkan melalui tipu muslihat; 200K+ korban</td>
          </tr>
          <tr>
            <td><strong>Perang Aceh</strong></td>
            <td>1873–1904</td>
            <td>Teuku Umar, Cut Nyak Dhien</td>
            <td>Invasi Belanda ke wilayah merdeka Aceh</td>
            <td>Perang terlama; Belanda menguras banyak sumber daya</td>
          </tr>
          <tr>
            <td><strong>Budi Utomo</strong></td>
            <td>1908</td>
            <td>Dr. Wahidin Sudirohusodo</td>
            <td>Kesadaran nasional via pendidikan</td>
            <td>Awal kebangkitan nasional modern Indonesia</td>
          </tr>
        </tbody>
      </table>

      <div class="section-head">Mengapa Selalu Gagal? — Analisis Struktural</div>
      <p class="body-text">Ada tiga pola yang berulang dalam setiap perlawanan yang gagal: pertama, <strong>fragmentasi</strong> — perlawanan bersifat lokal, tidak terhubung satu sama lain. Kedua, <strong>asimetri senjata</strong> — Belanda punya meriam dan kapal perang modern. Ketiga, <strong>divide et impera</strong> — Belanda pandai memanfaatkan konflik internal.</p>

      <div class="callout">
        <div class="callout-label">Titik Balik: 1942</div>
        <p>Ketika Jepang mengalahkan Belanda hanya dalam 8 hari (Maret 1942), mitos kebal kekuatan kolonial Belanda hancur seketika. Rakyat Indonesia menyaksikan dengan mata kepala sendiri bahwa penjajah bisa dikalahkan — sebuah kesadaran yang tak ternilai bagi perjuangan kemerdekaan.</p>
      </div>

      <div class="page-nav">
        <button class="nav-btn" onclick="goTo(3)">← Sebelumnya</button>
        <span class="page-indicator">04 / 06</span>
        <button class="nav-btn next" onclick="goTo(5)">Berikutnya →</button>
      </div>
    </div>
  </div>

  <!-- PAGE 5: QUIZ -->
  <div class="page" id="p5">
    <div class="page-inner">
      <div class="chapter-header">
        <div class="chapter-num">Bab 05</div>
        <h1 class="chapter-title">Uji<br><em>Pemahamanmu</em></h1>
        <p class="chapter-intro">Tiga soal untuk mengecek seberapa dalam kamu memahami materi yang sudah kamu baca.</p>
      </div>

      <div id="quiz-container"></div>

      <div class="page-nav">
        <button class="nav-btn" onclick="goTo(4)">← Sebelumnya</button>
        <span class="page-indicator">05 / 06</span>
        <button class="nav-btn next" onclick="goTo(6)">Berikutnya →</button>
      </div>
    </div>
  </div>

  <!-- PAGE 6: REFLEKSI -->
  <div class="page" id="p6">
    <div class="page-inner">
      <div class="chapter-header">
        <div class="chapter-num">Bab 06</div>
        <h1 class="chapter-title">Refleksi &<br><em>Penutup</em></h1>
        <p class="chapter-intro">Sejarah bukan hanya masa lalu. Ia adalah cermin yang membantu kita memahami masa kini dan merencanakan masa depan.</p>
      </div>

      <p class="body-text">Kamu telah menyelesaikan e-book ini. Mari renungkan: apa yang sebenarnya ingin disampaikan oleh sejarah kolonialisme Belanda kepada kita hari ini?</p>

      <div class="reflection-box">
        <div class="reflection-label">Pertanyaan Refleksi 1</div>
        <div class="reflection-prompt">"Warisan kolonialisme apa yang masih kamu rasakan dalam kehidupan Indonesia hari ini? Berikan satu contoh konkret."</div>
        <textarea class="reflection-textarea" id="ref1" placeholder="Tulis jawabanmu di sini..."></textarea>
        <div>
          <button class="save-reflection-btn" onclick="saveRef('ref1', 'saved1')">Simpan Jawaban</button>
          <div class="saved-note" id="saved1">✓ Jawaban tersimpan</div>
        </div>
      </div>

      <div class="reflection-box">
        <div class="reflection-label">Pertanyaan Refleksi 2</div>
        <div class="reflection-prompt">"Jika kamu hidup di masa kolonial, perlawanan seperti apa yang akan kamu pilih — dan mengapa?"</div>
        <textarea class="reflection-textarea" id="ref2" placeholder="Tulis jawabanmu di sini..."></textarea>
        <div>
          <button class="save-reflection-btn" onclick="saveRef('ref2', 'saved2')">Simpan Jawaban</button>
          <div class="saved-note" id="saved2">✓ Jawaban tersimpan</div>
        </div>
      </div>

      <div class="section-head">Selamat — Kamu Telah Menyelesaikan E-Book Ini!</div>

      <div class="certificate">
        <div class="cert-label">Sertifikat Penyelesaian</div>
        <div class="cert-title">Telah Menyelesaikan</div>
        <p style="font-size:13px;color:var(--text-dim);margin-bottom:8px;">E-Book Interaktif: Kolonialisme Belanda di Indonesia</p>
        <input class="cert-name-field" id="certName" placeholder="Tulis namamu di sini" />
        <p class="cert-body">Kamu telah membaca 6 bab, menjawab kuis, dan menulis refleksi kritis. Sejarah bukan hanya hafalan — ini adalah awal dari pemahaman yang lebih dalam tentang siapa kita sebagai bangsa.</p>
        <button class="save-reflection-btn" onclick="printCert()">🖨 Cetak / Simpan</button>
      </div>

      <div class="page-nav">
        <button class="nav-btn" onclick="goTo(5)">← Sebelumnya</button>
        <span class="page-indicator">06 / 06</span>
        <button class="nav-btn" onclick="goTo(0)">↩ Mulai Ulang</button>
      </div>
    </div>
  </div>

</div><!-- end main -->

<script>
// ===== STATE =====
let currentPage = 0;
const totalPages = 7;
const visited = new Set([0]);

// ===== TIMELINE DATA =====
const tlData = [
  { year: "1596", title: "De Houtman ke Banten", desc: "Ekspedisi pertama Belanda. Hubungan buruk dengan penguasa lokal." },
  { year: "1602", title: "VOC Berdiri", desc: "Perusahaan dagang terbesar di dunia dengan hak monopoli dan militer." },
  { year: "1619", title: "Batavia Didirikan", desc: "JP Coen mendirikan Batavia, pusat kekuasaan VOC di Asia." },
  { year: "1799", title: "VOC Dibubarkan", desc: "Bangkrut akibat korupsi. Wilayah diserahkan ke pemerintah Belanda." },
  { year: "1830", title: "Tanam Paksa", desc: "Van den Bosch terapkan Cultuurstelsel. Kelaparan massal menyusul." },
  { year: "1870", title: "Agrarische Wet", desc: "Era liberalisme. Modal swasta masuk. Tanam Paksa dihapus bertahap." },
  { year: "1908", title: "Budi Utomo", desc: "Kebangkitan nasional. Perlawanan kini melalui pendidikan & organisasi." },
  { year: "1942", title: "Jepang Menang", desc: "Belanda kalah 8 hari. Mitos kolonial runtuh. Jalan ke merdeka terbuka." },
  { year: "1945", title: "Proklamasi!", desc: "17 Agustus 1945. Soekarno-Hatta memproklamasikan kemerdekaan Indonesia." },
];

// ===== ACCORDION DATA =====
const accData = [
  { year: "1596–1602", title: "Dari Pedagang ke Penguasa", body: "Belanda awalnya hanya ingin berdagang. Namun persaingan antar perusahaan Belanda membuat mereka merger membentuk VOC — sebuah konglomerat yang mendapat wewenang negara. Inilah awal dari jalur panjang menuju kolonialisme penuh." },
  { year: "1619–1800", title: "Batavia: Jantung Imperium", body: "Jan Pieterszoon Coen menghancurkan Jayakarta dan membangun Batavia dari puing-puingnya. Kota ini menjadi pusat administrasi, gudang rempah, dan simbol dominasi Belanda di seluruh wilayah yang mereka sebut Hindia Belanda." },
  { year: "1800–1830", title: "Transisi: Dari VOC ke Negara Kolonial", body: "Setelah VOC bangkrut, Belanda mereorganisasi penguasaannya. Masa pendudukan Inggris (1811–1816) di bawah Raffles memberi jeda, sebelum Belanda kembali dengan sistem yang lebih terpusat dan represif." },
  { year: "1830–1870", title: "Puncak Eksploitasi", body: "Sistem Tanam Paksa menguras tenaga dan sumber daya rakyat Indonesia demi membiayai Belanda yang bangkrut. Keuntungannya dipakai membangun kereta api dan kanal di Belanda — infrastruktur yang sama sekali tidak dinikmati rakyat Indonesia yang membiayainya." },
];

// ===== QUIZ DATA =====
const quizData = [
  {
    q: "Apa tujuan utama Belanda mendirikan VOC pada tahun 1602?",
    opts: ["Menjajah Indonesia secara langsung", "Memonopoli perdagangan rempah-rempah di Asia", "Menyebarkan agama Kristen di Nusantara", "Membangun infrastruktur di Hindia Belanda"],
    ans: 1,
    feedback: {
      ok: "Tepat! VOC awalnya adalah perusahaan dagang yang bertujuan menguasai perdagangan rempah-rempah. Penjajahan langsung merupakan konsekuensi yang berkembang kemudian dari kekuatan monopoli dan militernya.",
      fail: "Belum tepat. VOC (Vereenigde Oostindische Compagnie) adalah perusahaan dagang yang tujuan utamanya adalah memonopoli perdagangan rempah-rempah di Asia, bukan penjajahan langsung yang terjadi belakangan."
    }
  },
  {
    q: "Sistem Tanam Paksa (Cultuurstelsel) mewajibkan petani Indonesia menyerahkan berapa bagian dari lahannya?",
    opts: ["1/10 (10%) lahan", "1/5 (20%) lahan", "1/3 (33%) lahan", "1/2 (50%) lahan"],
    ans: 1,
    feedback: {
      ok: "Benar! Satu per lima (1/5 atau 20%) lahan desa wajib ditanami komoditas ekspor untuk pemerintah Belanda. Alternatifnya, petani bisa bekerja paksa selama 66 hari per tahun.",
      fail: "Belum tepat. Angka yang benar adalah 1/5 (20%) lahan desa — atau jika tidak punya lahan, wajib kerja paksa 66 hari setahun. Ini terlihat 'kecil' di atas kertas, tapi implementasinya sangat eksploitatif."
    }
  },
  {
    q: "Apa yang membuat Perang Aceh (1873–1904) berbeda dari perlawanan-perlawanan lain?",
    opts: ["Perang ini berhasil mengusir Belanda dari Aceh", "Perang ini merupakan perang terlama yang menguras sumber daya Belanda", "Perang ini dipimpin oleh seorang perempuan saja", "Perang ini mendapat dukungan dari Inggris"],
    ans: 1,
    feedback: {
      ok: "Tepat! Perang Aceh berlangsung lebih dari 30 tahun (1873–1904), menjadikannya perang terlama dalam sejarah kolonialisme Belanda. Meski akhirnya Belanda berhasil menguasai Aceh, biaya manusia dan finansial yang dikeluarkan sangat besar.",
      fail: "Belum tepat. Keunikan Perang Aceh adalah durasinya — lebih dari 30 tahun! Ini menjadikannya perang terlama yang dihadapi Belanda di Nusantara dan sangat menguras sumber daya mereka."
    }
  }
];

// ===== DRAG DATA =====
const dragItems = [
  { text: "Kelaparan massal di Jawa Tengah", zone: "negatif" },
  { text: "Kerja paksa tanpa upah", zone: "negatif" },
  { text: "Kemiskinan sistemik petani", zone: "negatif" },
  { text: "Lahirnya golongan intelektual terdidik", zone: "paradoks" },
  { text: "Pembangunan infrastruktur (kereta api)", zone: "paradoks" },
  { text: "Tumbuhnya kesadaran nasionalisme", zone: "paradoks" },
];

let dragAnswers = {};

// ===== INIT =====
function init() {
  buildTimeline();
  buildAccordion();
  buildQuiz();
  buildDrag();
}

function buildTimeline() {
  const container = document.getElementById('tlPoints');
  let selected = null;
  tlData.forEach((item, i) => {
    const el = document.createElement('div');
    el.className = 'tl-point';
    el.innerHTML = `
      <div class="tl-dot-outer"><div class="tl-dot-inner"></div></div>
      <div class="tl-year-label">${item.year}</div>
      <div class="tl-detail"><h4>${item.title}</h4><p>${item.desc}</p></div>
    `;
    el.onclick = () => {
      document.querySelectorAll('.tl-point').forEach(p => p.classList.remove('selected'));
      if (selected !== i) { el.classList.add('selected'); selected = i; }
      else { selected = null; }
    };
    container.appendChild(el);
  });
}

function buildAccordion() {
  const container = document.getElementById('acc1');
  accData.forEach((item, i) => {
    const el = document.createElement('div');
    el.className = 'acc-item';
    el.innerHTML = `
      <div class="acc-header" onclick="toggleAcc(this)">
        <span class="acc-year">${item.year}</span>
        <span class="acc-title">${item.title}</span>
        <span class="acc-icon">▼</span>
      </div>
      <div class="acc-body">
        <div class="acc-inner">${item.body}</div>
      </div>
    `;
    container.appendChild(el);
  });
}

function toggleAcc(header) {
  const item = header.parentElement;
  const body = item.querySelector('.acc-body');
  const inner = item.querySelector('.acc-inner');
  if (item.classList.contains('open')) {
    item.classList.remove('open');
    body.style.maxHeight = '0';
  } else {
    item.classList.add('open');
    body.style.maxHeight = inner.offsetHeight + 32 + 'px';
  }
}

function buildQuiz() {
  const container = document.getElementById('quiz-container');
  quizData.forEach((q, qi) => {
    const el = document.createElement('div');
    el.className = 'quiz-wrap';
    el.innerHTML = `
      <div class="quiz-tag">Soal ${qi + 1} dari ${quizData.length}</div>
      <div class="quiz-q">${q.q}</div>
      <div class="quiz-options">
        ${q.opts.map((o, oi) => `
          <button class="quiz-opt" onclick="answerQ(this, ${qi}, ${oi})">
            <span class="quiz-letter">${String.fromCharCode(65+oi)}.</span>
            ${o}
          </button>
        `).join('')}
      </div>
      <div class="quiz-feedback" id="qf-${qi}"></div>
    `;
    container.appendChild(el);
  });
}

function answerQ(btn, qi, oi) {
  const opts = btn.closest('.quiz-options').querySelectorAll('.quiz-opt');
  opts.forEach(o => o.classList.add('disabled'));
  const fb = document.getElementById('qf-' + qi);
  fb.classList.add('show');
  if (oi === quizData[qi].ans) {
    btn.classList.add('correct');
    fb.classList.add('ok');
    fb.innerHTML = '✓ ' + quizData[qi].feedback.ok;
  } else {
    btn.classList.add('wrong');
    opts[quizData[qi].ans].classList.add('correct');
    fb.classList.add('fail');
    fb.innerHTML = '✗ ' + quizData[qi].feedback.fail;
  }
}

function buildDrag() {
  const pool = document.getElementById('dragPool');
  dragItems.forEach((item, i) => {
    const chip = document.createElement('div');
    chip.className = 'drag-chip';
    chip.draggable = true;
    chip.dataset.idx = i;
    chip.dataset.correct = item.zone;
    chip.textContent = item.text;
    chip.ondragstart = (e) => {
      e.dataTransfer.setData('idx', i);
      chip.classList.add('dragging');
    };
    chip.ondragend = () => chip.classList.remove('dragging');
    pool.appendChild(chip);
  });
}

function allowDrop(e) { e.preventDefault(); e.currentTarget.classList.add('over'); }

function drop(e, zone) {
  e.preventDefault();
  e.currentTarget.classList.remove('over');
  const idx = e.dataTransfer.getData('idx');
  const chip = document.querySelector(`.drag-chip[data-idx="${idx}"]`);
  if (!chip) return;
  const clone = chip.cloneNode(true);
  clone.className = 'drag-chip placed';
  clone.draggable = false;
  e.currentTarget.appendChild(clone);
  chip.style.display = 'none';
  dragAnswers[idx] = zone;
}

function checkDrag() {
  let correct = 0;
  Object.entries(dragAnswers).forEach(([idx, zone]) => {
    if (zone === dragItems[idx].correct) correct++;
  });
  const total = Object.keys(dragAnswers).length;
  const result = document.getElementById('drag-result');
  result.style.display = 'block';
  result.innerHTML = `Kamu menempatkan ${total} item. <strong style="color:var(--green)">${correct} benar</strong>${total > correct ? `, <span style="color:var(--red)">${total - correct} perlu dicek ulang</span>` : ' — sempurna!'}`;

  const zones = document.querySelectorAll('.drop-zone');
  zones.forEach(z => {
    const zoneId = z.id.replace('zone-', '');
    let allRight = true;
    z.querySelectorAll('.drag-chip').forEach(chip => {
      if (chip.dataset && chip.dataset.correct !== zoneId) allRight = false;
    });
    if (z.children.length > 0 && allRight) z.classList.add('correct-zone');
  });
}

function saveRef(textareaId, savedId) {
  const val = document.getElementById(textareaId).value.trim();
  if (!val) return;
  document.getElementById(savedId).style.display = 'block';
}

function printCert() { window.print(); }

// ===== NAVIGATION =====
function goTo(idx) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById('p' + idx).classList.add('active');
  document.querySelectorAll('.nav-item').forEach((n, i) => {
    n.classList.remove('active');
    if (i === idx) n.classList.add('active');
  });
  visited.add(idx);
  // mark done
  document.querySelectorAll('.nav-item').forEach((n, i) => {
    if (visited.has(i) && i !== idx) n.classList.add('done');
    else n.classList.remove('done');
  });
  currentPage = idx;
  updateProgress();
  window.scrollTo({ top: 0, behavior: 'smooth' });
  // close sidebar on mobile
  document.getElementById('sidebar').classList.remove('open');
}

function updateProgress() {
  const pct = Math.round((visited.size / totalPages) * 100);
  document.getElementById('prog-fill').style.width = pct + '%';
  document.getElementById('prog-pct').textContent = pct + '%';
}

function toggleSidebar() {
  document.getElementById('sidebar').classList.toggle('open');
}

init();
updateProgress();
</script>
</body>
</html>
