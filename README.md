## Юрий Туманов · Yuriy Tumanov

**AppSec / MLSecOps** · кандидат технических наук (НИЯУ МИФИ) · в информационной безопасности с 2001 года.
Application security and MLSecOps. PhD in engineering, NRNU MEPhI.

Исследовательская линия — **ZeroFalse**: доказательный (evidence-first) триаж срабатываний статического
анализа локальными языковыми моделями. Модель не получает права на вердикт, пока не сошлётся на проверяемые
улики в коде; при нехватке улик система отвечает `Unknown` и возвращает находку человеку.
Стек: Qwen2.5-Coder-14B-AWQ на vLLM, одна потребительская видеокарта с 16 ГБ VRAM.

*Research line — ZeroFalse: evidence-anchored triage of static-analysis findings with local LLMs. No verdict
without a verifiable citation in the code; when evidence is short the system answers `Unknown` and hands the
finding back to a human.*

### Где что

| | |
|---|---|
| 🌐 Сайт-портфолио | **https://eljees.github.io** · [中文](https://eljees.github.io/?lang=zh) |
| 🎓 Google Scholar | **https://scholar.google.com/citations?user=iH0LwcAAAAAJ** |
| 📚 Публикации и выступления | [tumanov-portfolio](https://github.com/Eljees/tumanov-portfolio) — YAML-реестр статей, докладов и заявок |
| 🧩 Исходник сайта | [eljees.github.io](https://github.com/Eljees/eljees.github.io) |
| 💼 LinkedIn | https://www.linkedin.com/in/yury-tumanov-bb55b531/ |
| 💬 Контакты · Contact | [Telegram · @psychodrake](https://t.me/psychodrake) · [WeChat · el'Aria (QR)](https://eljees.github.io/assets/contacts/wechat.png) · WeChat ID `wxid_r58tngr3n41322` |

### Открытый код

Патчи в инструменты статического анализа, SBOM-утилиты и сканеры безопасности: pylint, astroid, rubocop,
PMD, SpotBugs, detekt, revive, NullAway, sqlfluff, syft, grype, scancode-toolkit, cve-bin-tool,
DependencyCheck, kubescape, MobSF, OpenSCAP, sbomqs и другие.

**26 декабря 2026 · 26 December 2026**

За 12 месяцев · Last 12 months (26.12.2025–26.12.2026)

| Показатель · Metric | GitHub |
|---|---:|
| [Принятые PR в сторонних проектах · PRs merged into external projects](https://github.com/search?q=is%3Apr+author%3AEljees+-user%3AEljees+is%3Apublic+is%3Amerged+merged%3A2025-12-26..2026-12-26&type=pullrequests) | **267** |
| Коммиты в публичных репозиториях · Commits credited in public repositories | **449** |
| Пуши в публичные репозитории Eljees, включая форки · Pushes to public repositories owned by Eljees, including forks | **544** |

Всего публичных PR в сторонних репозиториях — **684**. Репозиториев — **447**. Принято **267** PR в **160** проектах, **361** открыто, **56** закрыто без слияния.

*All time: **684** public PRs across **447** external repositories. **267** merged in **160** projects, **361** open and **56** closed without merging.*

[Как считали · Methodology](https://github.com/Eljees/eljees.github.io#github-activity)

Живые счётчики: [смерджённые PR](https://github.com/search?q=is%3Apr+author%3AEljees+-user%3AEljees+is%3Apublic+is%3Amerged&type=pullrequests) ·
[все PR](https://github.com/search?q=is%3Apr+author%3AEljees+-user%3AEljees+is%3Apublic&type=pullrequests)

### В фокусе медиа · In the media

**«Ростелеком» · Внутренний портал · Rostelecom intranet**

- 16.12.2026 · [IEEE ICCC, Чэнду · Chengdu](https://eljees.github.io/#rt-portal-iccc-2026) · [中文](https://eljees.github.io/?lang=zh#rt-portal-iccc-2026)
- 03.11.2026 · [IEEE CCCI, Шанхай · Shanghai](https://eljees.github.io/#rt-portal-ccci-2026) · [中文](https://eljees.github.io/?lang=zh#rt-portal-ccci-2026)

**Tproger · 18 сентября 2026 · Экспертный комментарий**

[«AI пишет, AI проверяет: почему уязвимости появляются пачками и как понять, какие из них настоящие»](https://tproger.ru/articles/ai-piwet-ai-proveryaet-pochemu-uyazvimosti-poyavlyayutsya-pachkami-i-k)

Автор статьи — Ислам Виндижев.

Юрий Туманов объясняет, как сверить вывод языковой модели с исходным кодом и когда передать предупреждение SAST на проверку специалисту.

*Yury Tumanov explains how to check a language model’s assessment against the source code and when a SAST alert needs human review.*

[Доклад на OFFZONE 2026](https://eljees.github.io/#offzone-2026)

### Доклады 2026

- **[IEEE ICCC 2026](https://eljees.github.io/#iccc-2026)**, Чэнду, 12 декабря — *Evidence-Anchored LLM Triage for Static Application Security Testing in CI/CD Pipelines* · [видео](https://www.youtube.com/watch?v=9fNWCXnYSmU) · [слайды](https://eljees.github.io/slides/ICCC_2026_IC012_Tumanov.pdf) · [фото и иллюстрации](https://eljees.github.io/#iccc-2026-gallery)
- **[КИБ-2026](https://eljees.github.io/#kib-2026-mephi)**, НИЯУ МИФИ, Москва, 3 декабря — «Доказательный триаж SAST с локальными языковыми моделями» · [видео](https://www.youtube.com/watch?v=_ccl3NrUb_Q) · [тезисы, т. 2, с. 16–17](https://kib.mephi.ru/assets/program/Trudy_KIB-2026_tom2.pdf#page=17) · [кадры и иллюстрации](https://eljees.github.io/#kib-2026-mephi-gallery)
- **[День «Ростелекома» в ПГУТИ](https://eljees.github.io/#rostelecom-pguti-2026)**, Самара, 24 ноября — «ИИ в ИБ: всё есть яд и всё есть лекарство» · [видео](https://www.youtube.com/watch?v=VQJUQZAnpt8) · [слайды](https://eljees.github.io/slides/Tumanov_AI_IB_PGUTI_2026.pdf) · [кадры и иллюстрации](https://eljees.github.io/#rostelecom-pguti-2026-gallery)
- **IEEE CCCI 2026**, Шанхай, 17 октября — *Evidence-Gated SAST Triage with Small Local LLMs: A ZeroFalse-Inspired Precision-First Pipeline* · [Y. M. Tumanov, IEEE, 2026, с. 1–7 · DOI 10.1109/CCCI70434.2026.11835201](https://doi.org/10.1109/CCCI70434.2026.11835201) · доклад по видеосвязи из Шанхая · [сертификат участия](https://eljees.github.io/assets/certificates/ccci-2026-attendance-tumanov.pdf) · [программа](https://ccci.udg.edu/CCCI2026_program_brochure_v2.pdf#page=16) · [материалы](https://eljees.github.io/#ccci-2026)
- **[ISCRA Talks 2026](https://eljees.github.io/#iscra-talks-2026)**, Москва, 19 сентября — «Не все дефекты одинаковы: как структура SAST-находки ломает LLM-триаж» · [слайды](https://eljees.github.io/slides/Tumanov_ZeroFalse_ISCRA_2026.pdf)
  <p>
    <a href="https://eljees.github.io/#talk-photos">
      <img src="https://eljees.github.io/assets/photos/iscra-talks-stage.png" width="240" alt="Юрий Туманов на сцене ISCRA Talks / Yuriy Tumanov speaking at ISCRA Talks">
    </a>
    <br>
    <sub>ISCRA Talks · фото / photo: @romanpnn · <a href="https://eljees.github.io/#talk-photos">фотографии выступления / talk photos</a></sub>
  </p>
- **OFFZONE 2026**, трек AppSec.Zone — «ZeroFalse для SAST: локальные LLM, evidence-gate и триаж без галлюцинаций» · [слайды](https://eljees.github.io/slides/Tumanov_ZeroFalse_OFFZONE_2026.pdf) · [YouTube](https://www.youtube.com/watch?v=1-k3_9xWoNc) · [VK Видео](https://vkvideo.ru/video-172362100_456239390)
- **ёPRSTCON 2026** — «От мешка false positive до нормального вердикта» · [видео, слайды, транскрипт](https://www.yoprstcon.ru/articles_manual_locB_html/11-zerofalse-llm-triage.html)
