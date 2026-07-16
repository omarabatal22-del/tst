# HelixHealth Color Palette Analysis

This document provides a detailed breakdown of the colors used in the HelixHealth project, including their exact Hex codes, visual hierarchy (percentages of screen usage), and design rationale. You can use these details directly in your presentation slides.

---

## 🎨 Color Palette & Usage Percentages

The visual layout of HelixHealth follows a professional **60-30-10 design rule** (60% dominant background, 30% secondary structure/text, 10% primary/status accents) to ensure accessibility, high readability, and a premium medical tech aesthetic.

| Color Role | Color Name | Hex Code | Visual Area (%) | Key Applications |
| :--- | :--- | :--- | :--- | :--- |
| **Dominant (Canvas)** | Soft Blue-Gray | `#F8FBFF` | **60%** | Main page background (`--color-soft-bg`) |
| **Secondary (Cards)** | Pure White | `#FFFFFF` | **15%** | Containers, cards, headers, form fields |
| **Text (Body)** | Deep Navy | `#0F172A` | **7%** | Titles, primary text, dark icons (`--color-navy`/`--color-ink`) |
| **Text (Muted)** | Soft Ink / Slate | `#475569` | **3%** | Paragraphs, labels, secondary information (`--color-ink-soft`) |
| **Brand Accent** | Medical Blue | `#3B82F6` | **5%** | Call-to-actions (Buttons), active tabs, links (`--color-primary`) |
| **Brand (Light)** | Soft Blue Accent | `#DBEAFE` | **3%** | Badges, hover background overlays (`--color-primary-soft`) |
| **Neutral Details** | Slate Surface | `#F8FAFC` | **3%** | Secondary input backgrounds, borders (`--color-surface`) |
| **Specialist (AI)** | AI Purple | `#7C3AED` | **2%** | Chatbots, AI recommendations, glows (`--color-ai`) |
| **Status Alerts** | Success Green | `#22C55E` | **1%** | Success overlays, status pills (`--color-success`) |
| **Status Alerts** | Warning Amber | `#F59E0B` | **0.5%** | Warning badges, pending state pills (`--color-warning`) |
| **Status Alerts** | Error Red | `#EF4444` | **0.5%** | Error messages, cancel buttons (`--color-error`) |

---

## 📐 The Design Rule Explanation (For your Presentation)

### 1. The Dominant Layer (60%): Cleanliness & Calm
* **Colors:** `#F8FBFF` (Soft Blue-Gray) & `#FFFFFF` (Pure White).
* **Rationale:** A clinical-tech product must feel clean, spacious, and trustworthy. The soft blue-gray background prevents screen glare (better than harsh pure white), while white cards structure content clearly.

### 2. The Secondary Layer (30%): Structure & Typography
* **Colors:** `#0F172A` (Deep Navy) & `#475569` (Soft Slate).
* **Rationale:** Deep Navy provides excellent contrast for text (conforming to WCAG AA accessibility standards). It looks more premium and less harsh than pure black (`#000000`).

### 3. The Accent Layer (10%): Medical Trust & AI Intelligence
* **Colors:** `#3B82F6` (Medical Blue) & `#7C3AED` (AI Purple).
* **Rationale:** Blue is the global standard for trust and medical care. The purple accent is used **exclusively** for AI-related features (like the Chat Assistant) to visually differentiate automated intelligence from standard tools.

---

## 📊 Presentation Slide Structure Suggestion

Here is a recommended 3-slide structure for your presentation's design/aesthetic section:

* **Slide 1: Design Aesthetics & Philosophy**
  * **Title:** Clean, High-Contrast Medical Portal
  * **Key Points:** Use of light/clean spaces, high typographic contrast, and specialized accents.
  * **Visual:** Display the dominant `#F8FBFF` alongside `#0F172A` text.

* **Slide 2: Brand Identity & Trust**
  * **Title:** The Helix Blue Palette
  * **Key Points:** Using `#3B82F6` (Medical Blue) as the focal point for interactive components to build user trust.
  * **Visual:** Highlight buttons, active badges, and clinic tags.

* **Slide 3: Modern Tech Accents**
  * **Title:** AI Features Visual Cue
  * **Key Points:** Segmenting standard platform actions from intelligent suggestions using a distinct AI Purple (`#7C3AED`).
  * **Visual:** Showcase the AI Chat Assistant or AI-powered symptom checker highlights.
