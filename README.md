<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LugarPay – Turn Your Phone Into a Payment Terminal</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

:root {
  --navy: #0A1628;
  --navy-mid: #0F2847;
  --navy-light: #162D50;
  --blue: #3B82F6;
  --blue-light: #60A5FA;
  --blue-glow: #3B82F640;
  --green: #10B981;
  --green-glow: #10B98130;
  --gold: #F59E0B;
  --coral: #F97316;
  --white: #FFFFFF;
  --off-white: #F0F4F8;
  --gray-100: #E2E8F0;
  --gray-200: #CBD5E1;
  --gray-400: #94A3B8;
  --gray-600: #475569;
  --gray-800: #1E293B;
  --radius: 16px;
  --radius-sm: 10px;
  --radius-xs: 6px;
  --font: 'Plus Jakarta Sans', -apple-system, sans-serif;
  --mono: 'Space Mono', monospace;
}

html { scroll-behavior: smooth; }
body {
  font-family: var(--font);
  background: var(--navy);
  color: var(--white);
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
}

/* Utility */
.container { max-width: 1200px; margin: 0 auto; padding: 0 24px; }
.sr-only { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0,0,0,0); }

/* ─── NAV ─────────────────────────────────────────────── */
nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 100;
  background: rgba(10, 22, 40, 0.85);
  backdrop-filter: blur(20px) saturate(1.4);
  border-bottom: 1px solid rgba(59, 130, 246, 0.08);
  transition: background 0.3s;
}
nav .container {
  display: flex; align-items: center; justify-content: space-between;
  height: 72px;
}
.nav-logo {
  display: flex; align-items: center; gap: 10px;
  text-decoration: none; color: var(--white);
}
.nav-logo svg { width: 36px; height: 36px; }
.nav-logo span { font-size: 22px; font-weight: 800; letter-spacing: -0.5px; }
.nav-logo .accent { color: var(--blue); }
.nav-links { display: flex; align-items: center; gap: 36px; list-style: none; }
.nav-links a {
  color: var(--gray-200); text-decoration: none; font-size: 14px;
  font-weight: 500; letter-spacing: 0.02em;
  transition: color 0.2s;
}
.nav-links a:hover { color: var(--white); }
.nav-cta {
  background: var(--blue); color: var(--white) !important; padding: 10px 24px;
  border-radius: 100px; font-weight: 600 !important; font-size: 14px !important;
  transition: transform 0.2s, box-shadow 0.2s;
}
.nav-cta:hover { transform: translateY(-1px); box-shadow: 0 4px 20px var(--blue-glow); }
.hamburger { display: none; background: none; border: none; color: var(--white); cursor: pointer; }

/* ─── HERO ────────────────────────────────────────────── */
.hero {
  position: relative; min-height: 100vh; display: flex; align-items: center;
  padding: 120px 0 80px;
  background: 
    radial-gradient(ellipse 80% 60% at 70% 40%, rgba(59, 130, 246, 0.12), transparent),
    radial-gradient(ellipse 50% 50% at 20% 80%, rgba(16, 185, 129, 0.08), transparent),
    var(--navy);
  overflow: hidden;
}
.hero::before {
  content: ''; position: absolute; top: -200px; right: -200px;
  width: 600px; height: 600px; border-radius: 50%;
  background: radial-gradient(circle, rgba(59,130,246,0.15), transparent 70%);
  animation: pulse 6s ease-in-out infinite;
}
@keyframes pulse { 0%,100% { transform: scale(1); opacity: 0.6; } 50% { transform: scale(1.15); opacity: 1; } }

.hero .container { display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: center; }
.hero-content { position: relative; z-index: 2; }
.hero-badge {
  display: inline-flex; align-items: center; gap: 8px;
  background: rgba(59,130,246,0.12); border: 1px solid rgba(59,130,246,0.2);
  border-radius: 100px; padding: 6px 16px 6px 8px; margin-bottom: 24px;
  font-size: 13px; color: var(--blue-light); font-weight: 500;
}
.hero-badge .dot { width: 8px; height: 8px; border-radius: 50%; background: var(--green); animation: blink 2s infinite; }
@keyframes blink { 0%,100% { opacity: 1; } 50% { opacity: 0.3; } }

.hero h1 {
  font-size: clamp(40px, 5.5vw, 68px); font-weight: 800;
  line-height: 1.05; letter-spacing: -2px; margin-bottom: 24px;
}
.hero h1 .gradient {
  background: linear-gradient(135deg, var(--blue), var(--green));
  -webkit-background-clip: text; -webkit-text-fill-color: transparent;
}
.hero p {
  font-size: 18px; color: var(--gray-400); line-height: 1.7;
  max-width: 500px; margin-bottom: 36px;
}
.hero-actions { display: flex; gap: 16px; flex-wrap: wrap; }
.btn-primary {
  display: inline-flex; align-items: center; gap: 8px;
  background: var(--blue); color: var(--white); border: none;
  padding: 16px 32px; border-radius: 100px; font-size: 16px;
  font-weight: 600; cursor: pointer; text-decoration: none;
  transition: all 0.25s; font-family: var(--font);
}
.btn-primary:hover { transform: translateY(-2px); box-shadow: 0 8px 30px var(--blue-glow); }
.btn-secondary {
  display: inline-flex; align-items: center; gap: 8px;
  background: rgba(255,255,255,0.06); color: var(--white); border: 1px solid rgba(255,255,255,0.12);
  padding: 16px 32px; border-radius: 100px; font-size: 16px;
  font-weight: 600; cursor: pointer; text-decoration: none;
  transition: all 0.25s; font-family: var(--font);
}
.btn-secondary:hover { background: rgba(255,255,255,0.1); border-color: rgba(255,255,255,0.2); }
.hero-stats {
  display: flex; gap: 40px; margin-top: 48px; padding-top: 32px;
  border-top: 1px solid rgba(255,255,255,0.06);
}
.hero-stats .stat-num { font-size: 28px; font-weight: 800; color: var(--white); }
.hero-stats .stat-label { font-size: 13px; color: var(--gray-400); margin-top: 4px; }

/* Hero Phone Mockup */
.hero-visual { position: relative; display: flex; justify-content: center; }
.phone-mockup {
  position: relative; width: 300px; height: 600px;
  background: linear-gradient(145deg, #1a1a2e, #16213e);
  border-radius: 40px; border: 3px solid rgba(255,255,255,0.1);
  box-shadow: 0 40px 80px rgba(0,0,0,0.5), 0 0 60px var(--blue-glow);
  overflow: hidden;
}
.phone-screen {
  position: absolute; top: 12px; left: 12px; right: 12px; bottom: 12px;
  border-radius: 30px; overflow: hidden;
  background: linear-gradient(180deg, var(--navy-mid), var(--navy));
}
.phone-notch {
  position: absolute; top: 0; left: 50%; transform: translateX(-50%);
  width: 120px; height: 28px; background: #000;
  border-radius: 0 0 18px 18px; z-index: 2;
}
.phone-ui {
  padding: 48px 20px 20px; height: 100%; display: flex; flex-direction: column;
}
.phone-header { text-align: center; margin-bottom: 24px; }
.phone-header .logo-small { font-size: 16px; font-weight: 700; color: var(--blue); }
.phone-amount {
  text-align: center; margin-bottom: 32px;
}
.phone-amount .label { font-size: 12px; color: var(--gray-400); margin-bottom: 8px; }
.phone-amount .value { font-size: 48px; font-weight: 800; color: var(--white); }
.phone-amount .currency { font-size: 24px; color: var(--gray-400); }
.phone-nfc {
  display: flex; flex-direction: column; align-items: center;
  margin: auto 0; padding: 24px 0;
}
.nfc-waves {
  width: 80px; height: 80px; position: relative;
  display: flex; align-items: center; justify-content: center;
  margin-bottom: 16px;
}
.nfc-waves .wave {
  position: absolute; border-radius: 50%;
  border: 2px solid var(--blue);
  animation: nfc-pulse 2s ease-out infinite;
}
.nfc-waves .wave:nth-child(1) { width: 30px; height: 30px; animation-delay: 0s; }
.nfc-waves .wave:nth-child(2) { width: 50px; height: 50px; animation-delay: 0.4s; }
.nfc-waves .wave:nth-child(3) { width: 70px; height: 70px; animation-delay: 0.8s; }
.nfc-waves .icon {
  position: relative; z-index: 1; width: 24px; height: 24px;
  color: var(--blue);
}
@keyframes nfc-pulse {
  0% { transform: scale(0.8); opacity: 0.8; }
  100% { transform: scale(1.4); opacity: 0; }
}
.phone-nfc-text { font-size: 14px; color: var(--gray-400); text-align: center; }
.phone-bottom-bar {
  display: flex; justify-content: space-around; padding-top: 16px;
  border-top: 1px solid rgba(255,255,255,0.06);
}
.phone-bottom-bar .tab {
  display: flex; flex-direction: column; align-items: center; gap: 4px;
  font-size: 10px; color: var(--gray-400);
}
.phone-bottom-bar .tab.active { color: var(--blue); }
.phone-bottom-bar .tab svg { width: 20px; height: 20px; }

/* Floating card */
.floating-card {
  position: absolute; background: rgba(15,40,71,0.9);
  backdrop-filter: blur(12px); border: 1px solid rgba(59,130,246,0.15);
  border-radius: var(--radius-sm); padding: 16px 20px;
  box-shadow: 0 8px 32px rgba(0,0,0,0.3);
  animation: float 4s ease-in-out infinite;
}
@keyframes float { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-10px); } }
.card-1 { top: 60px; left: -40px; animation-delay: 0s; }
.card-2 { bottom: 100px; right: -50px; animation-delay: 1.5s; }
.card-amount { font-size: 20px; font-weight: 700; }
.card-label { font-size: 11px; color: var(--gray-400); margin-top: 2px; }
.card-status { display: flex; align-items: center; gap: 6px; margin-top: 8px; font-size: 12px; color: var(--green); }
.card-status .dot-g { width: 6px; height: 6px; border-radius: 50%; background: var(--green); }

/* ─── TRUST BAR ──────────────────────────────────────── */
.trust-bar {
  padding: 40px 0;
  border-top: 1px solid rgba(255,255,255,0.04);
  border-bottom: 1px solid rgba(255,255,255,0.04);
  background: rgba(15,40,71,0.3);
}
.trust-bar .container {
  display: flex; align-items: center; justify-content: center;
  gap: 48px; flex-wrap: wrap;
}
.trust-item {
  display: flex; align-items: center; gap: 12px;
  font-size: 14px; color: var(--gray-400);
}
.trust-icon {
  width: 40px; height: 40px; border-radius: 10px;
  background: rgba(59,130,246,0.1); display: flex;
  align-items: center; justify-content: center;
}
.trust-icon svg { width: 20px; height: 20px; color: var(--blue); }

/* ─── HOW IT WORKS ───────────────────────────────────── */
.how-it-works {
  padding: 120px 0;
  background: 
    radial-gradient(ellipse 60% 40% at 30% 50%, rgba(16,185,129,0.06), transparent),
    var(--navy);
}
.section-label {
  font-family: var(--mono); font-size: 13px; color: var(--blue);
  text-transform: uppercase; letter-spacing: 3px; margin-bottom: 16px;
}
.section-title {
  font-size: clamp(32px, 4vw, 48px); font-weight: 800;
  line-height: 1.1; letter-spacing: -1.5px; margin-bottom: 20px;
}
.section-subtitle {
  font-size: 17px; color: var(--gray-400); line-height: 1.7;
  max-width: 580px; margin-bottom: 60px;
}
.steps-grid {
  display: grid; grid-template-columns: repeat(3, 1fr); gap: 32px;
}
.step-card {
  position: relative; padding: 40px 32px;
  background: rgba(255,255,255,0.02);
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: var(--radius); transition: all 0.35s;
}
.step-card:hover {
  background: rgba(59,130,246,0.05);
  border-color: rgba(59,130,246,0.15);
  transform: translateY(-4px);
}
.step-num {
  font-family: var(--mono); font-size: 64px; font-weight: 700;
  color: rgba(59,130,246,0.1); position: absolute; top: 16px; right: 24px;
  line-height: 1;
}
.step-icon {
  width: 56px; height: 56px; border-radius: 14px;
  background: linear-gradient(135deg, rgba(59,130,246,0.15), rgba(16,185,129,0.15));
  display: flex; align-items: center; justify-content: center;
  margin-bottom: 24px;
}
.step-icon svg { width: 26px; height: 26px; color: var(--blue-light); }
.step-card h3 {
  font-size: 20px; font-weight: 700; margin-bottom: 12px; letter-spacing: -0.3px;
}
.step-card p { font-size: 15px; color: var(--gray-400); line-height: 1.6; }

/* ─── FEATURES ───────────────────────────────────────── */
.features {
  padding: 120px 0;
  background: var(--off-white); color: var(--gray-800);
}
.features .section-label { color: var(--blue); }
.features .section-title { color: var(--navy); }
.features .section-subtitle { color: var(--gray-600); }

.features-grid {
  display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px;
}
.feature-card {
  padding: 36px 28px; background: var(--white);
  border-radius: var(--radius); border: 1px solid var(--gray-100);
  transition: all 0.3s;
}
.feature-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 40px rgba(0,0,0,0.08);
  border-color: var(--blue);
}
.feature-card .f-icon {
  width: 52px; height: 52px; border-radius: 14px;
  display: flex; align-items: center; justify-content: center;
  margin-bottom: 20px;
}
.feature-card .f-icon svg { width: 24px; height: 24px; }
.f-icon.blue { background: rgba(59,130,246,0.1); color: var(--blue); }
.f-icon.green { background: rgba(16,185,129,0.1); color: var(--green); }
.f-icon.gold { background: rgba(245,158,11,0.1); color: var(--gold); }
.f-icon.coral { background: rgba(249,115,22,0.1); color: var(--coral); }
.feature-card h3 { font-size: 18px; font-weight: 700; color: var(--navy); margin-bottom: 10px; }
.feature-card p { font-size: 14px; color: var(--gray-600); line-height: 1.6; }

/* ─── TAP TO PAY SHOWCASE ────────────────────────────── */
.showcase {
  padding: 120px 0;
  background: 
    radial-gradient(ellipse 70% 50% at 60% 30%, rgba(59,130,246,0.1), transparent),
    var(--navy);
}
.showcase .container { display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: center; }
.showcase-visual { position: relative; }
.showcase-phones {
  display: flex; gap: 24px; justify-content: center; align-items: flex-end;
}
.mini-phone {
  width: 200px; height: 400px; border-radius: 28px;
  border: 2px solid rgba(255,255,255,0.1);
  overflow: hidden; position: relative;
  background: linear-gradient(180deg, var(--navy-mid), #0a0f1e);
  box-shadow: 0 20px 60px rgba(0,0,0,0.4);
}
.mini-phone.merchant { transform: translateY(-20px); }
.mini-phone-screen {
  padding: 40px 16px 16px; height: 100%; display: flex;
  flex-direction: column; align-items: center;
}
.mini-phone .notch {
  position: absolute; top: 0; left: 50%; transform: translateX(-50%);
  width: 80px; height: 20px; background: #000; border-radius: 0 0 12px 12px;
}
.mini-label { font-size: 10px; color: var(--gray-400); margin-bottom: 8px; letter-spacing: 2px; text-transform: uppercase; }
.mini-title { font-size: 16px; font-weight: 700; margin-bottom: 16px; text-align: center; }
.mini-amount { font-size: 32px; font-weight: 800; margin-bottom: 24px; }
.mini-nfc-area {
  width: 100px; height: 100px; border-radius: 50%;
  border: 2px dashed rgba(59,130,246,0.3);
  display: flex; align-items: center; justify-content: center;
  margin-bottom: 16px; position: relative;
}
.mini-nfc-area::after {
  content: ''; position: absolute; width: 80%; height: 80%;
  border-radius: 50%; border: 1px solid rgba(59,130,246,0.15);
  animation: nfc-pulse 2.5s ease-out infinite;
}
.mini-nfc-area svg { width: 32px; height: 32px; color: var(--blue); }
.mini-status { font-size: 12px; color: var(--green); font-weight: 600; }
.tap-arrow {
  position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
  width: 60px; height: 60px; background: var(--blue);
  border-radius: 50%; display: flex; align-items: center; justify-content: center;
  box-shadow: 0 0 30px var(--blue-glow);
  animation: tap-bounce 1.5s ease-in-out infinite;
  z-index: 5;
}
@keyframes tap-bounce { 0%,100% { transform: translate(-50%,-50%) scale(1); } 50% { transform: translate(-50%,-50%) scale(1.15); } }
.tap-arrow svg { width: 24px; height: 24px; color: var(--white); }

.showcase-content .section-subtitle { margin-bottom: 32px; }
.benefit-list { display: flex; flex-direction: column; gap: 20px; }
.benefit-item {
  display: flex; gap: 16px; align-items: flex-start;
}
.benefit-check {
  flex-shrink: 0; width: 28px; height: 28px; border-radius: 8px;
  background: rgba(16,185,129,0.15); display: flex;
  align-items: center; justify-content: center; margin-top: 2px;
}
.benefit-check svg { width: 14px; height: 14px; color: var(--green); }
.benefit-item h4 { font-size: 16px; font-weight: 700; margin-bottom: 4px; }
.benefit-item p { font-size: 14px; color: var(--gray-400); line-height: 1.5; }

/* ─── PRICING ────────────────────────────────────────── */
.pricing {
  padding: 120px 0;
  background: var(--off-white); color: var(--gray-800);
}
.pricing .section-label { color: var(--blue); }
.pricing .section-title { color: var(--navy); }
.pricing-grid {
  display: grid; grid-template-columns: repeat(3, 1fr);
  gap: 24px; margin-top: 60px;
}
.price-card {
  background: var(--white); border-radius: var(--radius);
  border: 2px solid var(--gray-100); padding: 40px 32px;
  transition: all 0.3s; position: relative;
}
.price-card.featured {
  border-color: var(--blue);
  box-shadow: 0 8px 40px rgba(59,130,246,0.15);
  transform: scale(1.03);
}
.price-card.featured::before {
  content: 'MOST POPULAR'; position: absolute; top: -14px; left: 50%;
  transform: translateX(-50%); background: var(--blue); color: var(--white);
  font-size: 11px; font-weight: 700; letter-spacing: 2px;
  padding: 5px 20px; border-radius: 100px;
}
.price-tier { font-size: 13px; font-weight: 600; color: var(--blue); letter-spacing: 2px; text-transform: uppercase; margin-bottom: 12px; }
.price-amount { font-size: 40px; font-weight: 800; color: var(--navy); margin-bottom: 4px; }
.price-rate { font-size: 16px; color: var(--gray-600); margin-bottom: 24px; }
.price-rate em { color: var(--blue); font-style: normal; font-weight: 700; }
.price-divider { height: 1px; background: var(--gray-100); margin-bottom: 24px; }
.price-features { list-style: none; display: flex; flex-direction: column; gap: 14px; margin-bottom: 32px; }
.price-features li {
  display: flex; align-items: center; gap: 10px;
  font-size: 14px; color: var(--gray-600);
}
.price-features li svg { flex-shrink: 0; width: 18px; height: 18px; color: var(--green); }
.price-btn {
  display: block; width: 100%; padding: 14px; border-radius: 100px;
  font-size: 15px; font-weight: 600; text-align: center;
  cursor: pointer; transition: all 0.25s; border: none;
  font-family: var(--font); text-decoration: none;
}
.price-btn.primary { background: var(--blue); color: var(--white); }
.price-btn.primary:hover { box-shadow: 0 4px 20px var(--blue-glow); transform: translateY(-2px); }
.price-btn.outline { background: transparent; color: var(--navy); border: 2px solid var(--gray-200); }
.price-btn.outline:hover { border-color: var(--blue); color: var(--blue); }

/* ─── TESTIMONIALS ───────────────────────────────────── */
.testimonials {
  padding: 120px 0;
  background:
    radial-gradient(ellipse 50% 50% at 80% 20%, rgba(59,130,246,0.08), transparent),
    var(--navy);
}
.testimonials-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; margin-top: 60px; }
.testimonial-card {
  padding: 32px; background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: var(--radius); transition: all 0.3s;
}
.testimonial-card:hover { background: rgba(255,255,255,0.06); border-color: rgba(59,130,246,0.15); }
.stars { display: flex; gap: 2px; margin-bottom: 16px; color: var(--gold); }
.stars svg { width: 16px; height: 16px; }
.testimonial-card blockquote { font-size: 15px; color: var(--gray-200); line-height: 1.7; margin-bottom: 20px; font-style: italic; }
.testimonial-author { display: flex; align-items: center; gap: 12px; }
.author-avatar {
  width: 40px; height: 40px; border-radius: 10px;
  background: linear-gradient(135deg, var(--blue), var(--green));
  display: flex; align-items: center; justify-content: center;
  font-size: 16px; font-weight: 700; color: var(--white);
}
.author-name { font-size: 14px; font-weight: 600; }
.author-role { font-size: 12px; color: var(--gray-400); }

/* ─── CTA ────────────────────────────────────────────── */
.cta {
  padding: 120px 0;
  background:
    radial-gradient(ellipse 80% 60% at 50% 50%, rgba(59,130,246,0.15), transparent),
    var(--navy-mid);
  text-align: center;
}
.cta h2 {
  font-size: clamp(36px, 4.5vw, 56px); font-weight: 800;
  line-height: 1.1; letter-spacing: -2px; margin-bottom: 20px;
}
.cta p { font-size: 18px; color: var(--gray-400); max-width: 500px; margin: 0 auto 40px; line-height: 1.7; }
.cta-actions { display: flex; gap: 16px; justify-content: center; flex-wrap: wrap; }
.cta-note { margin-top: 24px; font-size: 13px; color: var(--gray-400); }

/* ─── FOOTER ─────────────────────────────────────────── */
footer {
  padding: 80px 0 40px; background: var(--navy);
  border-top: 1px solid rgba(255,255,255,0.04);
}
.footer-grid {
  display: grid; grid-template-columns: 2fr 1fr 1fr 1fr; gap: 48px;
  margin-bottom: 48px;
}
.footer-brand p { font-size: 14px; color: var(--gray-400); line-height: 1.7; margin-top: 16px; max-width: 320px; }
.footer-col h4 { font-size: 14px; font-weight: 700; margin-bottom: 16px; letter-spacing: 0.5px; }
.footer-col a {
  display: block; font-size: 14px; color: var(--gray-400);
  text-decoration: none; margin-bottom: 10px; transition: color 0.2s;
}
.footer-col a:hover { color: var(--white); }
.footer-bottom {
  display: flex; justify-content: space-between; align-items: center;
  padding-top: 32px; border-top: 1px solid rgba(255,255,255,0.06);
  font-size: 13px; color: var(--gray-400);
}
.footer-bottom a { color: var(--gray-400); text-decoration: none; margin-left: 24px; }
.footer-bottom a:hover { color: var(--white); }

/* ─── RESPONSIVE ─────────────────────────────────────── */
@media (max-width: 900px) {
  .hero .container { grid-template-columns: 1fr; text-align: center; }
  .hero p { margin-left: auto; margin-right: auto; }
  .hero-actions { justify-content: center; }
  .hero-stats { justify-content: center; }
  .hero-visual { margin-top: 48px; }
  .floating-card { display: none; }
  .steps-grid, .features-grid, .pricing-grid, .testimonials-grid { grid-template-columns: 1fr; }
  .showcase .container { grid-template-columns: 1fr; }
  .showcase-visual { order: -1; }
  .footer-grid { grid-template-columns: 1fr 1fr; }
  .nav-links { display: none; }
  .hamburger { display: block; }
  .price-card.featured { transform: none; }
  .phone-mockup { width: 240px; height: 480px; }
  .mini-phone { width: 160px; height: 320px; }
}
@media (max-width: 600px) {
  .hero-stats { flex-direction: column; gap: 16px; align-items: center; }
  .showcase-phones { flex-direction: column; align-items: center; }
  .mini-phone.merchant { transform: none; }
  .tap-arrow { display: none; }
  .footer-grid { grid-template-columns: 1fr; }
}
</style>
</head>
<body>

<!-- ─── NAV ─────────────────────────────────────────────── -->
<nav>
  <div class="container">
    <a href="#" class="nav-logo">
      <svg viewBox="0 0 40 40" fill="none"><circle cx="20" cy="20" r="18" stroke="#3B82F6" stroke-width="2.5"/><path d="M12 20c0-4.4 3.6-8 8-8m8 8c0 4.4-3.6 8-8 8" stroke="#3B82F6" stroke-width="2.5" stroke-linecap="round"/><circle cx="20" cy="20" r="3" fill="#3B82F6"/></svg>
      <span>Lugar<span class="accent">Pay</span></span>
    </a>
    <ul class="nav-links">
      <li><a href="#how-it-works">How It Works</a></li>
      <li><a href="#features">Features</a></li>
      <li><a href="#tap-to-pay">Tap to Pay</a></li>
      <li><a href="#pricing">Pricing</a></li>
      <li><a href="#contact" class="nav-cta">Get Started</a></li>
    </ul>
    <button class="hamburger" aria-label="Menu">
      <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg>
    </button>
  </div>
</nav>

<!-- ─── HERO ────────────────────────────────────────────── -->
<section class="hero">
  <div class="container">
    <div class="hero-content">
      <div class="hero-badge"><span class="dot"></span> Now available across the UK</div>
      <h1>Turn Your <span class="gradient">Phone</span> Into a Payment Terminal</h1>
      <p>Accept contactless card payments, Apple Pay, and Google Pay directly on your smartphone. No card reader needed. Start selling in minutes.</p>
      <div class="hero-actions">
        <a href="#contact" class="btn-primary">
          Start Free Today
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/></svg>
        </a>
        <a href="#how-it-works" class="btn-secondary">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="5 3 19 12 5 21 5 3"/></svg>
          See How It Works
        </a>
      </div>
      <div class="hero-stats">
        <div><div class="stat-num">5.7M</div><div class="stat-label">UK SMEs Addressable</div></div>
        <div><div class="stat-num">1.49%</div><div class="stat-label">Per Transaction</div></div>
        <div><div class="stat-num">£0</div><div class="stat-label">Monthly Fees</div></div>
      </div>
    </div>
    <div class="hero-visual">
      <!-- Floating Cards -->
      <div class="floating-card card-1">
        <div class="card-amount">£24.50</div>
        <div class="card-label">Coffee House Ltd</div>
        <div class="card-status"><span class="dot-g"></span> Payment Received</div>
      </div>
      <div class="floating-card card-2">
        <div class="card-amount">£156.00</div>
        <div class="card-label">Hair by Grace</div>
        <div class="card-status"><span class="dot-g"></span> Settled</div>
      </div>
      <!-- Phone -->
      <div class="phone-mockup">
        <div class="phone-screen">
          <div class="phone-notch"></div>
          <div class="phone-ui">
            <div class="phone-header"><div class="logo-small">LugarPay</div></div>
            <div class="phone-amount">
              <div class="label">AMOUNT TO COLLECT</div>
              <div class="value"><span class="currency">£</span>42.80</div>
            </div>
            <div class="phone-nfc">
              <div class="nfc-waves">
                <div class="wave"></div>
                <div class="wave"></div>
                <div class="wave"></div>
                <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 8.32a7.43 7.43 0 010 7.36"/><path d="M9.46 6.21a11.76 11.76 0 010 11.58"/><path d="M12.91 4.1a16.08 16.08 0 010 15.8"/><path d="M16.37 2a20.4 20.4 0 010 20"/></svg>
              </div>
              <div class="phone-nfc-text">Tap card or phone<br>to pay</div>
            </div>
            <div class="phone-bottom-bar">
              <div class="tab active">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="2" width="20" height="20" rx="2"/><line x1="2" y1="10" x2="22" y2="10"/></svg>
                Pay
              </div>
              <div class="tab">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 12h-4l-3 9L9 3l-3 9H2"/></svg>
                Sales
              </div>
              <div class="tab">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 00.33 1.82l.06.06a2 2 0 01-2.83 2.83l-.06-.06a1.65 1.65 0 00-1.82-.33 1.65 1.65 0 00-1 1.51V21a2 2 0 01-4 0v-.09A1.65 1.65 0 009 19.4a1.65 1.65 0 00-1.82.33l-.06.06a2 2 0 01-2.83-2.83l.06-.06A1.65 1.65 0 004.68 15a1.65 1.65 0 00-1.51-1H3a2 2 0 010-4h.09A1.65 1.65 0 004.6 9a1.65 1.65 0 00-.33-1.82l-.06-.06a2 2 0 112.83-2.83l.06.06A1.65 1.65 0 009 4.68a1.65 1.65 0 001-1.51V3a2 2 0 014 0v.09a1.65 1.65 0 001 1.51 1.65 1.65 0 001.82-.33l.06-.06a2 2 0 012.83 2.83l-.06.06A1.65 1.65 0 0019.4 9a1.65 1.65 0 001.51 1H21a2 2 0 010 4h-.09a1.65 1.65 0 00-1.51 1z"/></svg>
                More
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ─── TRUST BAR ────────────────────────────────────────── -->
<section class="trust-bar">
  <div class="container">
    <div class="trust-item">
      <div class="trust-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg></div>
      PCI DSS Compliant
    </div>
    <div class="trust-item">
      <div class="trust-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="1" y="4" width="22" height="16" rx="2"/><line x1="1" y1="10" x2="23" y2="10"/></svg></div>
      Visa, Mastercard, Amex
    </div>
    <div class="trust-item">
      <div class="trust-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 1a3 3 0 00-3 3v8a3 3 0 006 0V4a3 3 0 00-3-3z"/><path d="M19 10v2a7 7 0 01-14 0v-2"/></svg></div>
      Apple Pay & Google Pay
    </div>
    <div class="trust-item">
      <div class="trust-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><path d="M2 12h20"/><path d="M12 2a15.3 15.3 0 014 10 15.3 15.3 0 01-4 10 15.3 15.3 0 01-4-10 15.3 15.3 0 014-10z"/></svg></div>
      Multi-Currency (GBP, EUR, NGN)
    </div>
    <div class="trust-item">
      <div class="trust-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg></div>
      Next-Day Payouts
    </div>
  </div>
</section>

<!-- ─── HOW IT WORKS ─────────────────────────────────────── -->
<section class="how-it-works" id="how-it-works">
  <div class="container">
    <div class="section-label">How It Works</div>
    <div class="section-title">Start accepting payments<br>in three simple steps</div>
    <div class="section-subtitle">No hardware to buy. No contracts to sign. Download the app, verify your identity, and you're ready to get paid.</div>
    <div class="steps-grid">
      <div class="step-card">
        <div class="step-num">01</div>
        <div class="step-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
        </div>
        <h3>Download the App</h3>
        <p>Get the LugarPay app from the App Store or Google Play. Sign up with your business details in under 2 minutes.</p>
      </div>
      <div class="step-card">
        <div class="step-num">02</div>
        <div class="step-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14"/><path d="M12 5l7 7-7 7"/></svg>
        </div>
        <h3>Enter the Amount</h3>
        <p>Key in the payment amount on your phone screen. Your phone's NFC activates automatically, ready to receive a tap.</p>
      </div>
      <div class="step-card">
        <div class="step-num">03</div>
        <div class="step-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 11.08V12a10 10 0 11-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>
        </div>
        <h3>Customer Taps to Pay</h3>
        <p>Your customer taps their card, phone, or watch on your device. Payment confirmed instantly. Funds arrive next day.</p>
      </div>
    </div>
  </div>
</section>

<!-- ─── FEATURES ──────────────────────────────────────────── -->
<section class="features" id="features">
  <div class="container">
    <div class="section-label">Features</div>
    <div class="section-title">Everything your business needs.<br>Nothing it doesn't.</div>
    <div class="section-subtitle">From a corner shop to a pop-up market to a professional service — LugarPay adapts to how you work.</div>
    <div class="features-grid">
      <div class="feature-card">
        <div class="f-icon blue"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="2" width="14" height="20" rx="2"/><line x1="12" y1="18" x2="12.01" y2="18"/></svg></div>
        <h3>SoftPOS NFC Payments</h3>
        <p>Turn any NFC-enabled iPhone or Android into a fully functional contactless payment terminal. Accept Visa, Mastercard, Amex, Apple Pay, and Google Pay.</p>
      </div>
      <div class="feature-card">
        <div class="f-icon green"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="1" y="4" width="22" height="16" rx="2"/><line x1="1" y1="10" x2="23" y2="10"/></svg></div>
        <h3>Virtual Business Cards</h3>
        <p>Issue instant virtual debit cards for business expenses. Set spending limits, track purchases in real time, and manage payroll cards for your team.</p>
      </div>
      <div class="feature-card">
        <div class="f-icon gold"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><path d="M2 12h20"/><path d="M12 2a15.3 15.3 0 014 10 15.3 15.3 0 01-4 10 15.3 15.3 0 01-4-10 15.3 15.3 0 014-10z"/></svg></div>
        <h3>Multi-Currency Wallets</h3>
        <p>Hold, send, and receive funds in GBP, EUR, and NGN. Competitive FX rates and instant conversion between wallets — perfect for international businesses.</p>
      </div>
      <div class="feature-card">
        <div class="f-icon coral"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg></div>
        <h3>Real-Time Analytics</h3>
        <p>Live sales dashboard with transaction history, revenue trends, peak trading hours, and customer insights. Export reports for your accountant instantly.</p>
      </div>
      <div class="feature-card">
        <div class="f-icon blue"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87"/><path d="M16 3.13a4 4 0 010 7.75"/></svg></div>
        <h3>Cross-Border Remittance</h3>
        <p>Send money from the UK to Africa at rates that beat traditional banks. Fast, secure transfers with live tracking and competitive FX spreads.</p>
      </div>
      <div class="feature-card">
        <div class="f-icon green"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg></div>
        <h3>Bank-Grade Security</h3>
        <p>End-to-end encryption, tokenisation, biometric authentication, and PCI DSS Level 1 compliance. Your customers' data is always protected.</p>
      </div>
    </div>
  </div>
</section>

<!-- ─── TAP TO PAY SHOWCASE ──────────────────────────────── -->
<section class="showcase" id="tap-to-pay">
  <div class="container">
    <div class="showcase-visual">
      <div class="showcase-phones">
        <div class="mini-phone merchant">
          <div class="notch"></div>
          <div class="mini-phone-screen">
            <div class="mini-label">Merchant</div>
            <div class="mini-title">LugarPay</div>
            <div class="mini-amount">£18.50</div>
            <div class="mini-nfc-area">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 8.32a7.43 7.43 0 010 7.36"/><path d="M9.46 6.21a11.76 11.76 0 010 11.58"/><path d="M12.91 4.1a16.08 16.08 0 010 15.8"/></svg>
            </div>
            <div class="mini-status">Ready to receive</div>
          </div>
        </div>
        <div class="tap-arrow">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M7 17l9.2-9.2M17 17V7H7"/></svg>
        </div>
        <div class="mini-phone">
          <div class="notch"></div>
          <div class="mini-phone-screen">
            <div class="mini-label">Customer</div>
            <div class="mini-title" style="color:var(--green)">✓ Paid</div>
            <div class="mini-amount" style="font-size:28px">£18.50</div>
            <div style="text-align:center;">
              <svg width="64" height="64" viewBox="0 0 24 24" fill="none" stroke="#10B981" stroke-width="2"><path d="M22 11.08V12a10 10 0 11-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>
            </div>
            <div class="mini-status" style="margin-top:12px">Payment complete</div>
          </div>
        </div>
      </div>
    </div>
    <div class="showcase-content">
      <div class="section-label">Tap to Pay</div>
      <div class="section-title">Phone meets phone.<br>Payment done.</div>
      <div class="section-subtitle">Your customer taps their card or phone on yours. That's it. No card reader, no dongle, no cables. Just two devices and a transaction completed in seconds.</div>
      <div class="benefit-list">
        <div class="benefit-item">
          <div class="benefit-check"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><polyline points="20 6 9 17 4 12"/></svg></div>
          <div><h4>Zero Hardware Costs</h4><p>Your smartphone is the terminal. No £50+ card readers to buy and replace.</p></div>
        </div>
        <div class="benefit-item">
          <div class="benefit-check"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><polyline points="20 6 9 17 4 12"/></svg></div>
          <div><h4>Works on iPhone & Android</h4><p>iPhone XS and above, or any Android 9+ device with NFC built in.</p></div>
        </div>
        <div class="benefit-item">
          <div class="benefit-check"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><polyline points="20 6 9 17 4 12"/></svg></div>
          <div><h4>Instant Settlement</h4><p>Funds hit your LugarPay wallet immediately. Withdraw to your bank next business day.</p></div>
        </div>
        <div class="benefit-item">
          <div class="benefit-check"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><polyline points="20 6 9 17 4 12"/></svg></div>
          <div><h4>Accepts All Major Cards</h4><p>Visa, Mastercard, American Express, plus Apple Pay, Google Pay, and Samsung Pay.</p></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ─── PRICING ──────────────────────────────────────────── -->
<section class="pricing" id="pricing">
  <div class="container">
    <div style="text-align:center">
      <div class="section-label">Pricing</div>
      <div class="section-title">Simple, transparent pricing.</div>
      <p style="font-size:17px;color:var(--gray-600);margin-top:12px;">No hidden fees. No contracts. Only pay when you get paid.</p>
    </div>
    <div class="pricing-grid">
      <div class="price-card">
        <div class="price-tier">Starter</div>
        <div class="price-amount">Free</div>
        <div class="price-rate"><em>1.49%</em> per transaction</div>
        <div class="price-divider"></div>
        <ul class="price-features">
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"/></svg> Tap-to-Pay on phone</li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"/></svg> Basic sales dashboard</li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"/></svg> GBP wallet</li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"/></svg> Next-day payouts</li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"/></svg> Email receipts</li>
        </ul>
        <a href="#" class="price-btn outline">Get Started</a>
      </div>
      <div class="price-card featured">
        <div class="price-tier">Growth</div>
        <div class="price-amount">£14.99<span style="font-size:18px;color:var(--gray-600)">/mo</span></div>
        <div class="price-rate"><em>0.99%</em> per transaction</div>
        <div class="price-divider"></div>
        <ul class="price-features">
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"/></svg> Everything in Starter</li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"/></svg> Multi-currency wallets</li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"/></svg> Virtual card issuance</li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"/></svg> Same-day payouts</li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"/></svg> Cross-border remittance</li>
        </ul>
        <a href="#" class="price-btn primary">Start Free Trial</a>
      </div>
      <div class="price-card">
        <div class="price-tier">Enterprise</div>
        <div class="price-amount">Custom</div>
        <div class="price-rate"><em>Volume</em> discounts available</div>
        <div class="price-divider"></div>
        <ul class="price-features">
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"/></svg> Everything in Growth</li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"/></svg> White-label options</li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"/></svg> API access & webhooks</li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"/></svg> Dedicated account manager</li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"/></svg> SLA & priority support</li>
        </ul>
        <a href="#" class="price-btn outline">Contact Sales</a>
      </div>
    </div>
  </div>
</section>

<!-- ─── TESTIMONIALS ──────────────────────────────────────── -->
<section class="testimonials">
  <div class="container">
    <div style="text-align:center">
      <div class="section-label">Testimonials</div>
      <div class="section-title">Loved by businesses<br>across the UK</div>
    </div>
    <div class="testimonials-grid">
      <div class="testimonial-card">
        <div class="stars"><svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg><svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg><svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg><svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg><svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg></div>
        <blockquote>"I sell at markets every weekend. LugarPay means I just use my phone — no bulky card machine, no worrying about battery. Customers love how fast it is."</blockquote>
        <div class="testimonial-author">
          <div class="author-avatar">AO</div>
          <div><div class="author-name">Adaeze Okonkwo</div><div class="author-role">Market Trader, Birmingham</div></div>
        </div>
      </div>
      <div class="testimonial-card">
        <div class="stars"><svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg><svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg><svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg><svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg><svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg></div>
        <blockquote>"The multi-currency wallet is a game changer. I receive GBP from clients and send NGN to suppliers in Lagos — all from one app. The FX rates are brilliant."</blockquote>
        <div class="testimonial-author">
          <div class="author-avatar">TM</div>
          <div><div class="author-name">Tunde Makinde</div><div class="author-role">Import/Export, London</div></div>
        </div>
      </div>
      <div class="testimonial-card">
        <div class="stars"><svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg><svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg><svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg><svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg><svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg></div>
        <blockquote>"We switched from SumUp. Lower fees, faster payouts, and the analytics dashboard actually helps me understand my peak hours. Our salon runs smoother now."</blockquote>
        <div class="testimonial-author">
          <div class="author-avatar">SJ</div>
          <div><div class="author-name">Sarah Jenkins</div><div class="author-role">Hair Salon Owner, Manchester</div></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ─── CTA ──────────────────────────────────────────────── -->
<section class="cta" id="contact">
  <div class="container">
    <h2>Ready to get paid<br><span style="background:linear-gradient(135deg,var(--blue),var(--green));-webkit-background-clip:text;-webkit-text-fill-color:transparent;">the modern way?</span></h2>
    <p>Join thousands of UK businesses accepting payments with nothing more than their phone.</p>
    <div class="cta-actions">
      <a href="#" class="btn-primary" style="padding:18px 40px;font-size:18px;">
        Create Free Account
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/></svg>
      </a>
      <a href="#" class="btn-secondary" style="padding:18px 40px;font-size:18px;">Contact Sales</a>
    </div>
    <div class="cta-note">No credit card required · Free to start · Cancel anytime</div>
  </div>
</section>

<!-- ─── FOOTER ───────────────────────────────────────────── -->
<footer>
  <div class="container">
    <div class="footer-grid">
      <div class="footer-brand">
        <a href="#" class="nav-logo" style="margin-bottom:4px">
          <svg viewBox="0 0 40 40" fill="none" width="32" height="32"><circle cx="20" cy="20" r="18" stroke="#3B82F6" stroke-width="2.5"/><path d="M12 20c0-4.4 3.6-8 8-8m8 8c0 4.4-3.6 8-8 8" stroke="#3B82F6" stroke-width="2.5" stroke-linecap="round"/><circle cx="20" cy="20" r="3" fill="#3B82F6"/></svg>
          <span>Lugar<span class="accent">Pay</span></span>
        </a>
        <p>Financial institutions and businesses trust LugarPay to modernise their payment platforms. Simple, secure, and built for the future of commerce.</p>
      </div>
      <div class="footer-col">
        <h4>Product</h4>
        <a href="#">Tap to Pay</a>
        <a href="#">Virtual Cards</a>
        <a href="#">Multi-Currency</a>
        <a href="#">Remittance</a>
        <a href="#">Analytics</a>
      </div>
      <div class="footer-col">
        <h4>Company</h4>
        <a href="#">About Us</a>
        <a href="#">Careers</a>
        <a href="#">Press</a>
        <a href="#">Contact</a>
      </div>
      <div class="footer-col">
        <h4>Legal</h4>
        <a href="#">Privacy Policy</a>
        <a href="#">Terms of Service</a>
        <a href="#">Cookie Policy</a>
        <a href="#">Complaints</a>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© 2026 LugarPay Ltd. Registered in England & Wales. 46 Throwley Way, Sutton, SM1 4AF.</span>
      <div>
        <a href="#">Privacy</a>
        <a href="#">Terms</a>
      </div>
    </div>
  </div>
</footer>

<script>
// Smooth scroll for nav links
document.querySelectorAll('a[href^="#"]').forEach(a => {
  a.addEventListener('click', e => {
    e.preventDefault();
    const target = document.querySelector(a.getAttribute('href'));
    if (target) target.scrollIntoView({ behavior: 'smooth', block: 'start' });
  });
});

// Nav background on scroll
const nav = document.querySelector('nav');
window.addEventListener('scroll', () => {
  nav.style.background = window.scrollY > 50
    ? 'rgba(10, 22, 40, 0.95)'
    : 'rgba(10, 22, 40, 0.85)';
});

// Animate elements on scroll
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.style.opacity = '1';
      entry.target.style.transform = 'translateY(0)';
    }
  });
}, { threshold: 0.1, rootMargin: '0px 0px -50px 0px' });

document.querySelectorAll('.step-card, .feature-card, .price-card, .testimonial-card, .benefit-item').forEach(el => {
  el.style.opacity = '0';
  el.style.transform = 'translateY(30px)';
  el.style.transition = 'all 0.6s cubic-bezier(0.16, 1, 0.3, 1)';
  observer.observe(el);
});

// Stagger animation delays
document.querySelectorAll('.steps-grid .step-card, .features-grid .feature-card, .pricing-grid .price-card, .testimonials-grid .testimonial-card').forEach((el, i) => {
  el.style.transitionDelay = `${i * 0.1}s`;
});
</script>
</body>
</html>
