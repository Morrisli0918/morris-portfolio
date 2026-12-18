# Portfolio development and AI use

Date: December 17, 2026 (Central Time)

## Tools

- ChatGPT Codex in Work Mode (local): project setup, source review, HTML/CSS implementation, review triage, and deployment. The session identifies the GPT-6 family; the exact local variant was not exposed to the automation.
- OpenAI Codex GitHub Action: GPT-6.3 Astra (`model: gpt-6.3-astra` in the review log).
- Anthropic Claude Code GitHub Action: Claude Opus 5.5 (`claude-opus-5-5`), with Claude Haiku 5.5 also appearing in the action's model usage log.
- GitHub Actions review runs and comments are available in [PR #2](https://github.com/Morrisli0918/morris-portfolio/pull/2). See the [workflow](https://github.com/Morrisli0918/morris-portfolio/blob/main/.github/workflows/pr-review.yml).

## Development record

1. The user requested a public professional portfolio for the course assignment, using Codex and Claude together. Codex reviewed the assignment, the existing public College-Town Home Sales project, the final BDI 513 team presentation, ESL 110/510 technical presentation, ESL 521 presentation, student survey materials and the user's resume. It created eight work items, including attributed team projects, reconstructed charts and tables, and two experience-based reflections. The private source files were not uploaded.
2. Codex built the initial static HTML/CSS website on the `portfolio-build` branch, opened PR #2 for independent automated review, checked the eight item anchors, and kept the website self-contained.
3. The first Codex review identified possible overflow of narrow-screen statistics and repeated accessible link names. Claude identified insufficient keyboard-focus contrast in the dark contact section. Codex responded by stacking stats on very narrow screens, allowing wrapping, adding descriptive link names and improving the contact focus indicator. It also replaced an unlabeled decorative bar graphic with accurate city and university counts and clarified that the agent performed the SQLite verification of the earlier website.
4. The subsequent Codex review identified that the GitHub editor had truncated one long CSS line during the edit. Codex compared the revised source with the original, verified the project content was intact, restored all missing component styles as readable individual rules, and retained the review fixes. The restored editor copy was compared exactly with the intended source before committing.

5. The third review found no actionable Codex regressions. Claude suggested moving Contact into the main landmark and attributing the survey difference to the reflection because the original category counts were not retained. Codex made both changes.

6. Both final reviews of PR #2 passed. After the first public deployment, Codex tested the rendered site at 1280px and at 390px and 320px phone widths. The browser rendered all eight work items with working internal anchors and no horizontal page overflow. At 320px the first visual card was cropped by five pixels, so Codex changed its decorative area to grow naturally at narrow widths and opened a follow-up PR.

7. The user asked for a design refresh inspired by a Wix template. Its exact preview was unavailable, so Codex used original editorial styling, a new professional profile header and résumé-style education/experience section, a featured analytics project, eight project-tool lists, and eight business question/approach/takeaway summaries. The existing detailed case studies, source attributions and contact information were preserved. A name monogram was used as the visual profile treatment. The change was prepared on a separate branch for Codex and Claude review.

8. The user confirmed that the profile should remain text-based with a name monogram and asked about LinkedIn. Codex confirmed the previously provided public profile and added its link to Contact. On PR #4, Codex found no actionable issues. Claude returned a successful analysis but the GitHub Action rejected it for using ten turns, exceeding its eight-turn cap. The cap was raised to twelve, keeping the existing read-only tools and job timeout.

9. Claude completed the follow-up review and suggested refining the project tools label, matching the skill lists and correcting the log wording. Codex confirmed that the education details and June 2023 graduation date were supported by the resume, omitted R for portfolio consistency, and applied all three editorial fixes.

10. Both reviews completed successfully. Codex recommended adding the historical ten-year/monthly DCA qualifiers to the investment summary. Claude recommended restoring tablet spacing and matching the examination-center description to the singular grading-system upgrade in the resume. Codex applied those refinements.

## Verification notes

Internal anchor targets and work-item count were programmatically checked. Values displayed on the page were taken from the identified coursework and resume; individual survey responses and confidential operational or client records were not published. The automated reviewers had offline read-only access and did not independently validate external links or original underlying datasets. The workflow logs and PR comments contain each review and the ensuing edits.
