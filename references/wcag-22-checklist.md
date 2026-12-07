# WCAG 2.2 AA Baseline Checklist

Use this baseline during **Action 5 (Validation)** and independent review:

1. **Color & Contrast**
   - Normal text contrast ratio >= **4.5:1**; large text (>=18pt or >=14pt bold) >= **3:1**.
   - UI components and graphical state indicators >= **3:1**.
   - Never rely on color alone to convey status, errors, or required fields (pair with text or icons).
2. **Target Size (WCAG 2.2 SC 2.5.8)**
   - Minimum interactive target size: **24x24 CSS px** (with spacing exceptions per WCAG 2.2).
   - Recommended internal comfort target for touch/primary actions: **44x44 CSS px**.
3. **Keyboard & Focus (WCAG 2.2 SC 2.4.7 / 2.4.11)**
   - All interactive controls reachable and operable via keyboard (`Tab`, `Enter`, `Space`, `Esc`).
   - Focus indicator is clearly visible and not obscured by sticky headers/footers.
4. **Forms, Errors & Recovery**
   - Every input has a visible label (not placeholder-only).
   - Error messages explain *what* failed and *how* to fix it in plain language.
   - Destructive actions require clear confirmation.
5. **Responsive & Reflow**
   - Content remains usable at mobile (~375px) and desktop (~1280px+) without horizontal overflow for primary reading/tasks.
