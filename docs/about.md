---
layout: page
---

<div class="about-page">

<h1 class="about-name">Vũ Hoài Nam</h1>

<div class="about-divider">
  <div class="divider-line"></div>
  <div class="divider-dot"></div>
  <div class="divider-line"></div>
</div>

<div class="about-body">
  <p>Tôi là kỹ sư phần mềm. Với phần lớn tính năng, tôi viết spec, xây dựng và tự động hoá test cho nó — kiểm thử là một phần của công việc, không phải một giai đoạn đến sau.</p>
  <p><strong>QA Engineer Hub</strong> là nơi tôi ghi lại những gì mình học được về kiểm thử, theo cách tôi ước mình được học từ đầu: hiểu bản chất trước, kỹ thuật sau.</p>
</div>

<div class="about-connect">
  <a href="https://www.linkedin.com/in/namvuhoai/" target="_blank" class="connect-btn linkedin">
    <svg viewBox="0 0 24 24" width="18" height="18" fill="currentColor"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
    <span>LinkedIn</span>
  </a>
  <a href="https://github.com/xbsvhn/qa-engineer-hub" target="_blank" class="connect-btn github">
    <svg viewBox="0 0 24 24" width="18" height="18" fill="currentColor"><path d="M12 .297c-6.63 0-12 5.373-12 12 0 5.303 3.438 9.8 8.205 11.385.6.113.82-.258.82-.577 0-.285-.01-1.04-.015-2.04-3.338.724-4.042-1.61-4.042-1.61C4.422 18.07 3.633 17.7 3.633 17.7c-1.087-.744.084-.729.084-.729 1.205.084 1.838 1.236 1.838 1.236 1.07 1.835 2.809 1.305 3.495.998.108-.776.417-1.305.76-1.605-2.665-.3-5.466-1.332-5.466-5.93 0-1.31.465-2.38 1.235-3.22-.135-.303-.54-1.523.105-3.176 0 0 1.005-.322 3.3 1.23.96-.267 1.98-.399 3-.405 1.02.006 2.04.138 3 .405 2.28-1.552 3.285-1.23 3.285-1.23.645 1.653.24 2.873.12 3.176.765.84 1.23 1.91 1.23 3.22 0 4.61-2.805 5.625-5.475 5.92.42.36.81 1.096.81 2.22 0 1.606-.015 2.896-.015 3.286 0 .315.21.69.825.57C20.565 22.092 24 17.592 24 12.297c0-6.627-5.373-12-12-12"/></svg>
    <span>Source</span>
  </a>
</div>

</div>

<style>
.about-page {
  max-width: 520px;
  margin: 0 auto;
  padding: 3rem 1.5rem 5rem;
  text-align: center;
}

.about-name {
  font-size: 2rem;
  font-weight: 800;
  margin: 0;
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  letter-spacing: -0.03em;
  animation: aboutFadeDown 0.7s ease-out;
}

.about-divider {
  display: flex;
  align-items: center;
  gap: 12px;
  justify-content: center;
  margin: 2rem 0;
  animation: aboutFadeIn 0.7s ease-out 0.15s backwards;
}

.divider-line {
  width: 40px;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--vp-c-brand-1), transparent);
  opacity: 0.3;
}

.divider-dot {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--vp-c-brand-1);
  opacity: 0.4;
}

.about-body {
  text-align: left;
  animation: aboutFadeIn 0.7s ease-out 0.25s backwards;
}

.about-body p {
  font-size: 0.95rem;
  line-height: 1.85;
  opacity: 0.7;
  margin: 0 0 1rem;
}

.about-body p:last-child { margin-bottom: 0; }

.about-body strong {
  color: var(--vp-c-text-1);
  opacity: 1;
}

.about-connect {
  display: flex;
  gap: 12px;
  justify-content: center;
  margin-top: 2.5rem;
  animation: aboutFadeIn 0.7s ease-out 0.35s backwards;
}

.connect-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 20px;
  border-radius: 10px;
  font-size: 13px;
  font-weight: 600;
  text-decoration: none !important;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  border: 1px solid var(--vp-c-divider);
  color: var(--vp-c-text-2) !important;
  background: var(--vp-c-bg);
}

.connect-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 24px rgba(0,0,0,0.08);
}

.connect-btn.linkedin:hover {
  border-color: #0077B5;
  color: #0077B5 !important;
  box-shadow: 0 8px 24px rgba(0,119,181,0.15);
}

.connect-btn.github:hover {
  border-color: var(--vp-c-brand-1);
  color: var(--vp-c-brand-1) !important;
  box-shadow: 0 8px 24px rgba(99,102,241,0.15);
}

@keyframes aboutFadeDown {
  from { opacity: 0; transform: translateY(-16px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes aboutFadeIn {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (max-width: 640px) {
  .about-page { padding: 2rem 1.2rem 4rem; }
  .about-name { font-size: 1.6rem; }
  .about-connect { flex-direction: column; align-items: center; }
}
</style>
