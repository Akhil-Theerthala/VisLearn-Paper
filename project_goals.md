# PaperStack - Project Goals & Specification

## Vision

Transform academic PDF papers into interactive, distill.pub-style web experiences. Users upload a paper and receive both a **bento grid overview** for quick comprehension and a **narrative blog view** for deep exploration—complete with AI-powered Q&A, interactive visualizations, and first-principles explanations.

**New Focus: ADHD-Friendly Design** - Make research papers feel like an interactive museum exhibit rather than a textbook.

---

## Current Implementation Status

### Completed
- [x] PDF upload and base64 encoding
- [x] Gemini API integration (`geminiService.ts`)
- [x] Bento grid generation with 5 card types: `stat`, `concept`, `quote`, `insight`, `process`
- [x] Card expansion with "First Principles Deep Dive" content
- [x] Mermaid.js diagram rendering for process/architecture cards
- [x] Chat interface for paper Q&A (`ChatBot.tsx`)
- [x] Light/dark theme toggle
- [x] Export to PNG and Web Share API
- [x] Card resize controls (width/height)
- [x] Model selection (Flash vs Pro) with thinking mode toggle

### ADHD-Friendly Features (NEW) ✅
- [x] **Progressive Disclosure (Layers)** - 3-layer content: thesis → takeaways → details
- [x] **ELI5 Toggle** - Switch between academic and simple language
- [x] **Bionic Reading** - Bold first letters of words for faster reading
- [x] **Text-to-Speech** - Karaoke-style TTS with word highlighting
- [x] **Visual Wayfinding** - Mini-map sidebar showing reading position
- [x] **Interactive Charts** - Playable visualizations with sliders and toggles
- [x] **Source Anchors** - Confidence badges (Direct Quote/Synthesized/AI)
- [x] **Key Term Highlighting** - Color-coded technical terms
- [x] **Reading Toolbar** - Global controls for all reading preferences

---

## Remaining Features (Prioritized)

### Feature 1: Distil-style Blog View

**What**: A second view mode (alongside bento grid) that presents the paper as a scrollable narrative article with sections, inline diagrams, and margin notes—inspired by distill.pub articles.

**Where**:
- Create: `PaperStack/components/BlogView.tsx`
- Create: `PaperStack/components/BlogSection.tsx`
- Modify: `PaperStack/App.tsx` (add view toggle between "grid" and "blog")
- Modify: `PaperStack/services/geminiService.ts` (add `generateBlogContent()` function)

**How**:
1. Define a new type in `types.ts`:
   ```typescript
   interface BlogSection {
     id: string;
     title: string;
     content: string; // Markdown
     visualizationType?: 'mermaid' | 'chart' | 'equation' | 'none';
     visualizationData?: string;
     marginNotes?: string[];
   }
   ```
2. Create a Gemini prompt that generates structured blog sections from the PDF
3. Render sections with `ReactMarkdown`, inline Mermaid diagrams, and a sticky sidebar
4. Use `IntersectionObserver` to highlight the current section in the sidebar

**Acceptance Criteria**:
- User can toggle between "Grid View" and "Blog View" in the results page
- Blog view displays 5-8 sections with proper headings and content
- At least one section includes an inline Mermaid diagram
- Sidebar highlights the currently visible section

---

### Feature 2: Navigation Sidebar

**What**: A fixed sidebar showing the table of contents for the blog view, with active section highlighting based on scroll position.

**Where**:
- Create: `PaperStack/components/Sidebar.tsx`
- Modify: `PaperStack/components/BlogView.tsx` (integrate sidebar)
- Modify: `PaperStack/style.css` (add sidebar styles)

**How**:
1. Extract section titles from `BlogSection[]` data
2. Render as a sticky `<nav>` with anchor links
3. Use `IntersectionObserver` API to detect which section is in view
4. Apply `.active` class to the corresponding nav item

**Acceptance Criteria**:
- Sidebar is visible on screens >= 1024px wide
- Clicking a section title scrolls smoothly to that section
- Active section is visually highlighted (bold, color accent, or indicator)
- Sidebar hides on mobile (content takes full width)

---

### Feature 3: Interactive Code Visualizations

**What**: Dynamic charts and visualizations that illustrate key paper concepts (e.g., performance comparisons, architecture diagrams, attention heatmaps).

**Where**:
- Create: `PaperStack/components/InteractiveChart.tsx`
- Create: `PaperStack/components/EquationBlock.tsx`
- Modify: `PaperStack/services/geminiService.ts` (extract chart data from papers)
- Add dependency: `recharts` (already common in React projects)

**How**:
1. Define visualization types in `types.ts`:
   ```typescript
   interface ChartData {
     type: 'bar' | 'line' | 'pie' | 'scatter';
     title: string;
     data: Array<{ label: string; value: number; [key: string]: any }>;
     xAxis?: string;
     yAxis?: string;
   }
   ```
2. Prompt Gemini to extract numerical results and structure them as chart data
3. Render using Recharts with consistent theming (respects dark/light mode)
4. For equations, use KaTeX or render as styled code blocks

**Acceptance Criteria**:
- At least one card/section can display an interactive bar or line chart
- Charts are responsive and theme-aware
- Hovering over chart elements shows tooltips with values
- Equations render with proper mathematical typography

---

### Feature 4: Enhanced Interactivity

**What**: Hover tooltips for technical terms, collapsible explanation sections, and inline annotations.

**Where**:
- Create: `PaperStack/components/Tooltip.tsx`
- Create: `PaperStack/components/Collapsible.tsx`
- Modify: `PaperStack/components/BlogSection.tsx` (wrap terms with tooltips)

**How**:
1. Gemini identifies technical terms and generates brief definitions
2. Wrap terms in `<Tooltip term="...">` components
3. Add `<Collapsible title="Learn more">` sections for optional deep dives
4. Use CSS transitions for smooth expand/collapse animations

**Acceptance Criteria**:
- Technical terms in blog view show definitions on hover
- At least 3 collapsible sections per article for optional detail
- Tooltips are positioned correctly and don't overflow viewport
- Animations are smooth (300ms ease-in-out)

---

## Technical Constraints

| Constraint | Details |
|------------|---------|
| **Directory** | All source files must be in `PaperStack/` for HuggingFace Spaces deployment |
| **LLM API** | Use Gemini API via `@google/genai` SDK (already installed) |
| **Framework** | React 18+ with TypeScript |
| **Styling** | Tailwind CSS (configured in `style.css` and `tailwind.config`) |
| **Diagrams** | Mermaid.js for flowcharts/architecture (already integrated) |
| **Charts** | Recharts or similar lightweight library |
| **Build** | Vite (configured in `vite.config.ts`) |

---

## File Structure Reference

```
PaperStack/
├── App.tsx                 # Main app component (views, state)
├── index.tsx               # React entry point
├── index.html              # HTML template
├── style.css               # Global styles + Tailwind
├── types.ts                # TypeScript interfaces
├── vite.config.ts          # Vite configuration
├── components/
│   ├── Background.tsx      # Animated background
│   ├── BentoCard.tsx       # Individual bento card
│   ├── ChatBot.tsx         # Chat interface
│   ├── MermaidDiagram.tsx  # Mermaid renderer
│   ├── BlogView.tsx        # [TO CREATE] Narrative view
│   ├── BlogSection.tsx     # [TO CREATE] Single blog section
│   ├── Sidebar.tsx         # [TO CREATE] Navigation sidebar
│   ├── InteractiveChart.tsx# [TO CREATE] Recharts wrapper
│   ├── Tooltip.tsx         # [TO CREATE] Hover definitions
│   └── Collapsible.tsx     # [TO CREATE] Expandable sections
└── services/
    └── geminiService.ts    # Gemini API calls
```

---

## Development Workflow

1. **Start dev server**: `cd PaperStack && npm run dev`
2. **Test with PDF**: Upload a research paper and verify bento grid generation
3. **Implement features**: Work through the prioritized list above
4. **Test each feature**: Verify acceptance criteria before moving on
5. **Build for production**: `npm run build` (outputs to `dist/`)

---

## Notes for AI Agents

- Always check existing code patterns before creating new components
- Follow the established styling conventions (Tailwind utility classes, `glass-panel` for glassmorphism)
- Use the existing `BentoCardData` and `ChatMessage` types as references for new type definitions
- Gemini API calls should handle errors gracefully and show user-friendly messages
- Preserve the existing theme system (`settings.theme` and `dark:` variants)
