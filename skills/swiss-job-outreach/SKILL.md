---
name: swiss-job-outreach
description: Find Swiss employers, automation firms, and recruitment agencies, collect contact emails, deduplicate against prior sent mail, and send German job applications with the user's CV through connected Gmail. Use when the user asks to search companies or agencies in Switzerland, gather job-contact emails, avoid resending to the same addresses, or batch-send outreach for SPS programmer, PLC, automation engineer, or related roles.
---

# Swiss Job Outreach

## Overview

Use this skill to run outbound Swiss job outreach efficiently: find relevant companies or agencies, collect plausible contact addresses, check whether they were already contacted, and send a German application with the German CV attached.

## Workflow

1. Define the target set.
2. Find candidate company or agency contacts.
3. Remove obvious junk and duplicates.
4. Check sent-mail history for prior outreach.
5. Send only to new addresses.
6. Report what was sent.

## 1. Define the target set

Clarify one or more of:
- role, for example SPS-Programmierer, Automatisierungsingenieur, PLC Engineer
- geography, for example Switzerland-wide or specific cantons like Bern, Solothurn, Neuchâtel
- target type, for example direct employers, automation firms, engineering bureaus, or recruiters
- language, default German for Swiss-German outreach

If the user wants broad coverage, prefer this order:
1. direct automation companies
2. engineering and systems integrators
3. recruiters and staffing agencies

## 2. Find candidate contacts

Search company contact pages, careers pages, and known recruiter pages.

Good target address patterns:
- hr@
- jobs@
- career@
- recruiting@
- info@
- regional office addresses when the company is relevant

Accept broad operational addresses only when the user wants wide coverage and better contacts are unavailable.

For Swiss automation outreach, prioritize firms connected to:
- industrial automation
- SPS / PLC
- SCADA / HMI
- controls / control engineering
- machine building
- medtech / pharma automation
- building automation when industrial targets are sparse

## 3. Remove obvious junk

Do not use:
- fake demo addresses like yourmail@...
- image or asset strings misread as email addresses
- Sentry, Wix, tracking, or telemetry addresses
- clearly unrelated foreign partner or distributor contacts from vendor lists
- invoice, privacy, legal, investor, media-only, breach, or complaint addresses unless the user explicitly wants maximum-breadth carpet outreach

Be cautious with support@ and sales@. Use them only when:
- the user asked for broad outreach, and
- no better recruiting/contact address is available, and
- the company itself is relevant

## 4. Deduplicate against sent mail

Before sending, always check sent mail for each candidate address with a sent-mail query.

Rule:
- if already sent, skip
- if not sent, include in batch

This is mandatory before every batch.

## 5. Send the application

Default subject for direct employers:
- Bewerbung als SPS-Programmierer / Automatisierungsingenieur

Default subject for agencies can stay the same unless a more recruiter-oriented version is helpful.

Default attachment:
- /home/sgadmin/.openclaw/workspace/CV_Andrii_Podgorny_DE.pdf

Default German body for direct employers:

```text
Sehr geehrte Damen und Herren

mit grossem Interesse bewerbe ich mich für eine Position als SPS-Programmierer beziehungsweise Automatisierungsingenieur in Ihrem Unternehmen.

Ich verfüge über mehrjährige praktische Erfahrung in der Automatisierungstechnik, insbesondere in den Bereichen SPS-Programmierung, SCADA/HMI, Inbetriebnahme und technische Fehlersuche. In meiner bisherigen Laufbahn habe ich mit Siemens- und Beckhoff-Systemen gearbeitet und Projekte in unterschiedlichen Branchen umgesetzt, unter anderem im Maschinenbau, im Pharma- und GMP-Umfeld sowie in der Marine- und Offshore-Technik.

Besonders relevant für die ausgeschriebene Position ist meine Erfahrung in der Entwicklung und Inbetriebnahme von Steuerungslösungen. In der Schweiz war ich unter anderem bei Thermo Fisher Scientific im Bereich Reinraum- und HLK-Automation tätig. Dort war ich an der Programmierung und Inbetriebnahme von HLK-Anlagen beteiligt und arbeitete in einem GMP-regulierten Umfeld mit TIA Portal, WinCC Advanced sowie verschiedenen Feldgeräten und Kommunikationsschnittstellen. Bei Help-Tec Automation AG arbeitete ich an einer Montagelinie in der Medizintechnik auf Basis von Beckhoff TwinCAT 3 und PackML.

Ich schätze technische Herausforderungen, arbeite strukturiert und praxisnah und fühle mich sowohl in der Softwareentwicklung als auch bei Inbetriebnahmen vor Ort wohl. Durch meine internationale Berufserfahrung bringe ich Flexibilität, Verantwortungsbewusstsein und eine lösungsorientierte Arbeitsweise mit.

Derzeit lebe ich in Biel und baue meine Deutschkenntnisse aktiv weiter aus. Ich spreche zudem Englisch auf gutem Niveau und kann mich in internationalen technischen Teams sicher bewegen.

Im Anhang finden Sie mein deutsches CV. Über die Möglichkeit eines persönlichen Gesprächs würde ich mich sehr freuen.

Freundliche Grüsse

Andrii Podgorny
```

Default German body for agencies:

```text
Sehr geehrte Damen und Herren

mit grossem Interesse bewerbe ich mich für eine Position als SPS-Programmierer beziehungsweise Automatisierungsingenieur in der Schweiz.

Ich verfüge über mehrjährige praktische Erfahrung in der Automatisierungstechnik, insbesondere in den Bereichen SPS-Programmierung, SCADA/HMI, Inbetriebnahme und technische Fehlersuche. In meiner bisherigen Laufbahn habe ich mit Siemens- und Beckhoff-Systemen gearbeitet und Projekte in unterschiedlichen Branchen umgesetzt, unter anderem im Maschinenbau, im Pharma- und GMP-Umfeld sowie in der Marine- und Offshore-Technik.

Besonders relevant für die ausgeschriebene Position ist meine Erfahrung in der Entwicklung und Inbetriebnahme von Steuerungslösungen. In der Schweiz war ich unter anderem bei Thermo Fisher Scientific im Bereich Reinraum- und HLK-Automation tätig. Dort war ich an der Programmierung und Inbetriebnahme von HLK-Anlagen beteiligt und arbeitete in einem GMP-regulierten Umfeld mit TIA Portal, WinCC Advanced sowie verschiedenen Feldgeräten und Kommunikationsschnittstellen. Bei Help-Tec Automation AG arbeitete ich an einer Montagelinie in der Medizintechnik auf Basis von Beckhoff TwinCAT 3 und PackML.

Ich suche aktuell eine neue Position als SPS-Programmierer / Automatisierungsingenieur und würde mich freuen, wenn Sie mein Profil für passende Vakanzen berücksichtigen.

Im Anhang finden Sie mein deutsches CV. Über eine Rückmeldung oder passende Stellenvorschläge würde ich mich sehr freuen.

Freundliche Grüsse

Andrii Podgorny
```

Send in batches when the user asks, commonly 5, 10, or 20.

## 6. Report what was sent

After each batch, list:
- recipient addresses
- whether they were companies or agencies
- that duplicates were excluded
- that the German CV was attached

Keep the report concise.

## Practical heuristics

- Prefer real company contacts over giant generic job boards.
- Prefer HR/career/contact inboxes over random individual names unless the role is clearly relevant.
- For requested cantons, accept nearby companies if they are operationally tied to the region.
- If search quality gets poor, stop broadening too far and tell the user the next best direction.
- If a company was already contacted on one main inbox, still check other regional offices separately.

## Known local defaults for this workspace

- Gmail access may already be available through the connected Google Mail integration.
- The default German CV path is:
  - `/home/sgadmin/.openclaw/workspace/CV_Andrii_Podgorny_DE.pdf`
- The candidate target profile is:
  - SPS programmer / automation engineer

## Output style

When updating the user, be brief and action-focused. Prefer:
- what you found
- what you skipped as duplicates
- what you sent
- what you suggest next
