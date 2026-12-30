> **Executive Summary:** An end-to-end AI proof-of-concept demonstrating how multimodal AI, human-in-the-loop (HITL) data governance, and rapid prototyping can transform static, unstructured paper materials into a production-ready, zero-cost mobile application.

## 1. The Operational Bottleneck

Mastering Swedish *perfekt particip* (past participles) across 365 verbs and 6 conjugation groups requires frequent, high-retention repetition. However, the source curriculum existed only as **10 static, paper-based handouts** with inconsistent formatting and occasional print errors. Furthermore, rather than providing a holistic view of all forms a verb can take, students are typically taught one tense at a time (e.g., present, past, past participle) in a disjointed fashion, making it difficult to connect isolated pockets of knowledge into a cohesive mental model.

**The Constraint:** The target user needed a frictionless, offline-capable solution optimized for **10–15 minute study sessions** (widely shown to be the most effective window for information retention) on an iPhone, bridging the gap between static reference materials and daily review while presenting verb forms systematically.

## 2. End-to-End AI Delivery & Governance Workflow

Rather than treating AI as a black box, this initiative followed an enterprise-grade **idea-to-production lifecycle**, embedding strict **Human-in-the-Loop (HITL)** verification to ensure 100% domain accuracy before deployment:

```text
[1. Unstructured Input]     10 scanned textbook pages (365 verbs, 6 verb groups)
          │
          ▼
[2. AI Extraction &         Multimodal AI digitized raw scans into a structured
    Enrichment]             11-column Google Sheet, generating English translations
          │                 and Perfekt Particip forms (En, Ett, Plural/Bestämd)
          ▼
[3. HITL Governance &       • Flagged and corrected source-document print typos
    SME Validation]         • Native-speaker SME audited all 365 rows for accuracy
          │                 • Standardized edge cases (intransitive & deponent verbs)
          ▼
[4. Rapid Prototyping &     AI-assisted build of a mobile-first web app shaped by
    Production Rollout]     iterative user UI feedback, deployed via GitHub Pages
                            as an offline-ready iOS PWA
```

## 3. Solution Design & Key Capabilities

Designed around **user experience (UX) and adoption**, every feature maps directly to real-world time constraints:

* **10-Minute Commute Mode (*Buss-pass* — designed to capture fragmented pockets of time throughout the day):** Automatically queues 20 prioritized cards using spaced repetition (*Igen / Osäker / Kan den!*) so users maximize retention within a fixed timebox.
* **Domain-Specific Visual Encoding:** Replicates the exact textbook *Verbgrupp* visual diagrams (`1`, `2a`, `2b`, `3`, `4a`, `4b`) in crisp HTML/CSS, reducing cognitive load during recall.
* **Self-Service Data Lifecycle:** Includes an in-app **"+ Lägg till" (*Add*)** form (with rule-based auto-conjugation) and **CSV Import/Export** so users can merge new vocabulary from Google Sheets or back up their deck without developer intervention.
* **Multimodal Accessibility:** Built-in Swedish audio pronunciation (`sv-SE` Web Speech API) and one-handed touch swipe navigation.

## 4. Architecture & Strategic Trade-Offs

A core principle of effective AI implementation is **right-sizing the technology to the business problem**:

| Decision | Choice Made | Strategic Rationale |
| :--- | :--- | :--- |
| **Deployment** | Single-file HTML/CSS/JS on GitHub Pages | **\$0 hosting cost**, zero build-pipeline overhead, and instant iteration from PoC to live URL. |
| **Data Persistence** | Embedded 365-verb dataset + `localStorage` | **100% offline reliability** on transit networks with zero database maintenance or authentication friction. |
| **Extensibility** | Client-side CSV Merge & Export | Preserves data portability and allows seamless round-tripping with Google Sheets/Excel. |

## 5. Measurable Impact

* **Cycle Time Reduction:** Compressed manual digitization, translation, and conjugation of 365 verbs from an estimated **15+ hours of manual data entry** to **under 1 hour** of AI-assisted extraction + SME audit.
* **Data Quality Improvement:** Identified and corrected **5+ source-material print errors** during the AI-to-SME verification pass.
* **Adoption:** Converted fragmented daily downtime into structured, 10-minute active recall sessions with persistent streak and mastery tracking.

## 6. Known Limitations & Future Roadmap

* **Cross-Device Sync:** Progress is currently stored locally per device (`localStorage`). *Next iteration:* Optional lightweight cloud sync or QR-code state transfer.
* **iOS Safari Optimization:** Currently optimized and tested as an installable web app exclusively for **Apple iPhone (iOS Safari)**. *Next iteration:* Cross-browser testing and Android PWA support.
* **Contextual Testing:** Currently focused on verb-level active recall. *Next iteration:* Integrate sentence-level cloze drills (*Supinum vs. Perfekt Particip* in context).

---
*Built as part of an ongoing portfolio exploring practical AI adoption, workflow optimization, and human-in-the-loop product delivery.*
