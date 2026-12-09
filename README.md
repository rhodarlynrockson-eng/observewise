# ObserveWise
A responsive website and early-years observation prototype for practitioners and students.

## Project Overview

ObserveWise is a responsive informational website and static observation prototype created for early-years practitioners, students and education professionals.

The project explores how a structured digital tool could support clear, objective and efficient early-years observations. It also provides students with guidance to help them develop professional observation-writing skills.

This first version is a front-end prototype. It does not use artificial intelligence, store information or create genuine child records. Users must not enter real children's personal information into the prototype.

## Project Purpose and Goals

Early-years practitioners need to record meaningful observations while spending as much time as possible supporting children. Students also need opportunities to practise writing observations using clear, objective and professional language.

ObserveWise aims to:

- Demonstrate a clear and structured observation process.
- Help practitioners record observations more efficiently.
- Provide a dedicated space for recording the child's exact words.
- Help students develop professional observation-writing skills.
- Promote objective language and reflective practice.
- Keep safeguarding, confidentiality and professional judgement central to the concept.
- Provide an accessible and responsive experience across mobile, tablet and desktop devices.

## Research

Research was completed to understand the professional requirements of early-years observations and the needs and concerns of potential ObserveWise users.

### Secondary Research

Secondary research examined official government guidance, the Early Years Foundation Stage statutory framework and relevant academic literature. The findings informed the project's guidance, observation structure and approach to confidentiality and professional judgement.

#### Early Years Foundation Stage Statutory Framework

The [Early Years Foundation Stage statutory framework](https://www.gov.uk/government/publications/early-years-foundation-stage-framework--2) sets the mandatory standards that early-years providers in England must follow. These standards are intended to support children's learning and development, protect their health and safety, and prepare them for school.

This influenced the decision to make safeguarding, confidentiality and children's learning and development central to ObserveWise. It also demonstrated that the prototype should support practitioners rather than attempt to replace their professional responsibilities or judgement.

#### Development Matters

[Development Matters](https://www.gov.uk/government/publications/development-matters--2) is non-statutory curriculum guidance for early-years practitioners. It explains that assessment involves noticing what children know and can do and should not become an exercise in collecting large quantities of data and evidence.

This supported the decision to create a concise, structured observation form. ObserveWise is intended to help practitioners organise meaningful information without encouraging excessive recording or taking practitioners away from their interactions with children.

#### Education Endowment Foundation

The [Education Endowment Foundation Early Years Evidence Store](https://educationendowmentfoundation.org.uk/early-years/evidence-store) encourages educators to combine research evidence with their professional expertise when developing high-quality practice.

This influenced the decision to present ObserveWise as a support tool rather than an authority that makes decisions for practitioners. Suggestions produced by a future version of the service would need to be reviewed by a qualified professional before use.

#### Academic Journal Research

Cowan and Flewitt's peer-reviewed article, [Moving from paper-based to digital documentation in Early Childhood Education: democratic potentials and challenges](https://doi.org/10.1080/09669760.2021.2013171), examines the move from paper-based observations to digital documentation. The research suggests that digital documentation can support inclusive and participatory assessment by helping practitioners notice different forms of learning, including children's gestures, movements and other non-verbal expressions.

This influenced the decision to include separate structured fields rather than relying on one general text box. A future version of ObserveWise could support different forms of evidence, but practitioners would remain responsible for interpreting children's learning within its full context. As this was a small-scale study, its findings should not be treated as universally applicable.

Berson, Berson and Luo's peer-reviewed scoping review, [Innovating responsibly: ethical considerations for AI in early childhood education](https://doi.org/10.1007/s44436-025-00003-5), examined 42 studies. It identified important concerns involving children's data privacy, child development, algorithmic bias and regulation.

This research reinforced several ObserveWise decisions:

- The Project 1 prototype must not collect or store real children's information.
- Users should use a pseudonym or identifier rather than a child's full name.
- Any future AI suggestions must be reviewed by a practitioner.
- AI must not replace professional judgement.
- A future working service would require transparent data controls, strong security and further legal and ethical research.

### Primary User Research

Primary research was conducted using a Google Forms questionnaire. The questionnaire received 21 responses from people connected with early-years practice and education.

The questionnaire explored:

- Respondents' roles and experience.
- Confidence in writing or reviewing observations.
- Difficulties experienced during the observation process.
- The time needed to write or review an observation.
- Features respondents would find useful.
- The usefulness of a dedicated Child's Voice field.
- Concerns about an AI-supported observation tool.
- Preferred devices for accessing ObserveWise.
- Respondents' likelihood of trying the proposed service.

 #### Key Survey Findings

The survey findings helped determine which problems and features should receive the greatest attention in ObserveWise.

| Finding | Survey result | Influence on ObserveWise |
|---|---:|---|
| Early-years practitioners were the largest respondent group | 52.4% | Practitioners became the primary target audience |
| Writing objectively was the most selected challenge | 33.3% | Objective-language guidance became a planned feature |
| Respondents taking more than 10 minutes to write or review an observation | 57.2% | The prototype uses a concise, structured form |
| A structured observation form was the most requested feature | 42.9% | The structured form became the prototype's central feature |
| Safeguarding and confidentiality were selected as useful features | 38.1% | Safety guidance and a no-real-data warning were prioritised |
| Accuracy was the most selected concern about AI | 52.4% | Future AI output must be checked by a practitioner |
| Loss of professional judgement was an AI concern | 38.1% | ObserveWise is presented as support rather than a replacement for practitioners |
| Respondents rating the Child's Voice field as 4 or 5 | 71.4% | A dedicated Child's Voice field was included |
| Tablet was the most selected device | 38.1% | Tablet-responsive design became an important requirement |
| Respondents rating their likelihood of trying ObserveWise as 4 or 5 | 71.4% | The result supported continuing with the prototype |

#### Research Limitations

The questionnaire was exploratory and received 21 responses. This was a useful starting point, but the sample was relatively small and cannot represent the entire early-years sector.

Early-years practitioners made up 52.4% of respondents, meaning that practitioners were represented more strongly than students, lecturers, managers and departmental heads. The findings may therefore reflect practitioner needs more strongly than the needs of every intended user group.

Some open-text responses were brief or did not provide enough detail to influence a design decision. Further research should involve a larger and more balanced group of participants, followed by usability testing with practitioners, students and education professionals.

A question about payment was deliberately excluded because ObserveWise is still at the problem-validation and prototype stage. Understanding users' needs, concerns and willingness to try the concept was considered more appropriate than asking respondents to evaluate pricing before a working service exists.

#### Survey Evidence

The following anonymised charts provide supporting evidence for the survey findings and resulting design decisions.

![Respondent roles](documentation/research/survey-respondent-roles.png)

![Observation challenges](documentation/research/survey-observation-challenges.png)

![Time required for an observation](documentation/research/survey-time-required.png)

![Most useful features](documentation/research/survey-useful-features.png)

![Usefulness of the Child's Voice field](documentation/research/survey-childs-voice.png)

![Concerns about AI](documentation/research/survey-ai-concerns.png)

![Preferred devices](documentation/research/survey-preferred-devices.png)

![Likelihood of trying ObserveWise](documentation/research/survey-likelihood-to-try.png)

## Target Audience

### Primary Audience

ObserveWise is primarily designed for early-years practitioners. Practitioners were the largest group in the user survey, representing 52.4% of the 21 respondents. They need an efficient and structured way to record clear, objective observations while keeping professional judgement, safeguarding and confidentiality central to their practice.

### Secondary Audiences

ObserveWise also supports:

- Early-years students who are developing their observation-writing skills.
- Nursery and early-years managers who may support consistency and review practice.
- College and university lecturers who teach and assess early-years students.
- Early-years departmental heads who may oversee teaching, training and quality.
- Other professionals connected with early-years practice and education.

Although these groups have different responsibilities, they share a need for clear observation structures, objective language and appropriate safeguarding guidance.

## User Stories

The user stories were developed from the primary and secondary research. They describe what each audience needs from ObserveWise and provide a basis for deciding which features to include in the first version.

### Early-years Practitioners

- As an early-years practitioner, I want to practise recording an observation using a clear, structured form, so that I can organise what I saw and heard, what the child demonstrated, and possible next steps.
  - **Acceptance criterion:** When I complete the required fields using fictional details and select **Review observation**, I can see what happened, what the child demonstrated and possible next steps under separate labels.
- As an early-years practitioner, I want guidance on using objective language, so that my observations remain factual and professional.
  - **Acceptance criterion:** In the Observation Guide, I can find an example that shows the difference between what was observed and what was assumed.
- As an early-years practitioner, I want a dedicated Child’s Voice field, so that I can practise recording a fictional child’s exact words or describing their gestures separately from my interpretation.
  - **Acceptance criterion:** When I enter a fictional quote or description of a gesture in the **Child’s voice** field, it appears under its own label in the review, separate from the learning interpretation.
- As an early-years practitioner, I want prompts for possible areas of learning and next steps, so that I can reflect on how to support the child's development.
  - **Acceptance criterion:** I can select a relevant area of learning and enter a possible next step. Both appear under separate labels in the review.
- As an early-years practitioner, I want a clear reminder to use fictional information before I start the form, so that I can practise without entering a real child’s personal details.
  - **Acceptance criterion:** The prototype displays a reminder to use only fictional information before the first form field.
- As an early-years practitioner, I want the website to work on tablets, smartphones and computers, so that I can use it on the device available to me.
  - **Acceptance criterion:** At phone, tablet and desktop widths, I can use the main navigation, read the page content and complete the practice form without scrolling sideways.

### Early-years Students

- As an early-years student, I want examples of effective observations, so that I can understand the difference between objective description and personal interpretation.
  - **Acceptance criterion:** In the Student Learning Hub, I can compare an example that makes assumptions with a rewritten version that describes what was seen and heard.
- As an early-years student, I want a structured practice form, so that I can develop my observation-writing skills.
  - **Acceptance criterion:** I can complete the form with fictional details, open the review and select **Return to editing** without losing my answers.
- As an early-years student, I want guidance explaining each part of an observation, so that I can understand what information to include.
  - **Acceptance criterion:** The Observation Guide explains what to include when describing what happened, recording the child’s voice, identifying learning and suggesting next steps.
- As an early-years student, I want a reminder to use fictional details in the practice form, so that I can develop my observation-writing skills without sharing a real child’s information.
  - **Acceptance criterion:** The prototype displays a reminder to use only fictional information before the first form field.

### Managers and Education Professionals

- As an early-years manager, I want a structured fictional practice form, so that I can use it to discuss what a clear observation should include with my team.
  - **Acceptance criterion:** The practice form has separate labelled sections for observation details, what happened, areas of learning and development, and learning and next steps.
- As a lecturer, I want ObserveWise to provide observation-writing examples and practice activities, so that I can use it to support early-years students.
  - **Acceptance criterion:** The Student Learning Hub provides a worked example, steps for practising observation writing and reflection questions students can discuss.
- As a lecturer, I want an example that separates what was observed from what it might mean, so that I can help students practise making professional judgements based on evidence.
  - **Acceptance criterion:** The Observation Guide gives an example that describes what a child did and explains what that action might demonstrate.
- As an early-years departmental head, I want the practice form to clearly tell learners to use fictional information, so that I can use the resource in training without asking learners to enter real children’s details.
  - **Acceptance criterion:** The prototype displays a reminder to use only fictional information before the first form field.

## Feature Prioritisation

The MoSCoW method was used to prioritise features. This keeps the first version achievable while ensuring that the most important needs identified through research are addressed.

### Must Have

- Clear information explaining ObserveWise and its purpose.
- A responsive layout that works on mobile, tablet and desktop devices.
- Simple and consistent navigation.
- A structured early-years observation form.
- A field for a child pseudonym or identifier instead of a real name.
- A dedicated Child's Voice field for recording the child's exact words.
- Fields for observations, learning and possible next steps.
- Guidance encouraging clear and objective language.
- Safeguarding and confidentiality warnings.
- A warning that users must not enter real children's personal information.
- Accessible form labels, headings, colour contrast and keyboard navigation.
-  A custom 404 page that helps users return to the website.

### Should Have

- Examples showing the difference between objective and subjective language.
- Guidance explaining each section of the observation form.
- Suggested areas of learning for users to consider.
- Information for students developing observation-writing skills.
- Information for managers, lecturers and departmental heads.
- Clear confirmation after the prototype form is completed.

### Could Have

- Additional observation-writing practice activities.
- A downloadable blank observation template.
- More examples covering different early-years situations.
- A frequently asked questions section.
- An optional form for users to provide feedback about the prototype.

### Won't Have in This Version

- Artificial-intelligence-generated observations or recommendations.
- User accounts or login functionality.
- Storage of observations or children's information.
- Creation of genuine child records.
- Automatic progress tracking or summative reports.
- Payment or subscription functionality.
- Communication between settings, practitioners, students or families.

These features are outside the scope of Project 1 because ObserveWise is currently a front-end prototype. They may be considered for a future version following further research, technical development and legal, ethical and safeguarding review.

## Website Structure

ObserveWise uses a clear multi-page structure so that each audience can find relevant information easily.

### Pages

- **Home (`index.html`)** — introduces ObserveWise, explains its purpose and directs users to the main areas of the website.
- **Observation Guide (`guide.html`)** — provides guidance on objective language, Child's Voice, safeguarding and effective observation writing.
- **Student Learning Hub (`students.html`)** — provides examples, explanations and practice support for early-years students.
- **Try the Prototype (`prototype.html`)** — contains the structured early-years observation form.
- **Custom 404 Page (`404.html`)** — explains that a requested page could not be found and provides a link back to the homepage.

The four main pages appear in the navigation menu. The 404 page does not appear in the navigation because it is shown when a user visits an address that does not exist.

## Wireframes

Four wireframes were created in Canva to plan the Home page and observation prototype at desktop and mobile sizes.

- [Home page — desktop](documentation/wireframes/observewise-home-desktop.png)
- [Home page — mobile](documentation/wireframes/observewise-home-mobile.png)
- [Home page — tablet](documentation/wireframes/observewise-home-tablet.png)
- [Observation prototype — desktop](documentation/wireframes/observewise-prototype-desktop.png)
- [Observation prototype — mobile](documentation/wireframes/observewise-prototype-mobile.png)
- [Observation prototype — tablet](documentation/wireframes/observewise-prototype-tablet.png)
- [Observation Guide — desktop](documentation/wireframes/observewise-guide-desktop.png)
- [Observation Guide — tablet](documentation/wireframes/observewise-guide-tablet.png)
- [Observation Guide — mobile](documentation/wireframes/observewise-guide-mobile.png)
- [Student Learning Hub — desktop](documentation/wireframes/observewise-students-desktop.png)
- [Student Learning Hub — tablet](documentation/wireframes/observewise-students-tablet.png)
- [Student Learning Hub — mobile](documentation/wireframes/observewise-students-mobile.png)
- [404 page — desktop](documentation/wireframes/observewise-404-desktop.png)
- [404 page — tablet](documentation/wireframes/observewise-404-tablet.png)
- [404 page — mobile](documentation/wireframes/observewise-404-mobile.png)

Home page and observation prototype tablet wireframes were added later to extend the responsive design documentation. The original four wireframes have been retained to show the initial planning.

Student Learning Hub wireframes were created after the initial implementation to document the desktop, tablet and mobile layouts. They show the practice activity, expandable example answer, observation-writing steps and reflection questions.

 The Observation Guide wireframes were created after the initial implementation to plan improvements to the responsive layout. They demonstrate comparison cards and the UK guidance cards arranged for desktop, tablet and mobile screens.

 The 404 page wireframes were created after implementation to document its desktop, tablet and mobile layouts. They show a clear error message and a link back to the Home page, alongside the shared navigation and footer.

[Read the design rationale, including why Canva and four wireframes were chosen](documentation/wireframes/README.md).

## Technologies and Tools

| Technology or tool | Use in ObserveWise |
| --- | --- |
| HTML5 | Page structure, navigation and labelled form controls. |
| CSS3 | Colours, spacing, responsive layouts and visible keyboard focus. |
| JavaScript | Form validation, observation review and return-to-editing behaviour. |
| Font Awesome | Navigation and social media icons. |
| VS Code | Writing and editing the project files. |
| Git and GitHub | Version control and repository hosting. |
| GitHub Pages | Hosting the deployed website. |
| Canva | Creating wireframes. |
| Google Forms | Collecting primary research responses. |
| Microsoft Paint | Resizing the Home page photograph. |
| Chrome DevTools and Lighthouse | Responsive checks, console checks and automated audits. |
| Microsoft Edge | Additional browser testing. |
| W3C validators | Checking HTML and CSS. |
| Python 3 | Running a local web server during testing. |

## Testing

### HTML validation

All five deployed pages were checked using the W3C Nu HTML Checker on 3 December 2026.

| Page | Errors | Warnings | Evidence |
| --- | --- | --- | --- |
| Home | 0 | 0 | [Validation result](documentation/screenshots/html-validation-home.png) |
| Observation Guide | 0 | 0 | [Validation result](documentation/screenshots/html-validation-guide.png) |
| Student Learning Hub | 0 | 0 | [Validation result](documentation/screenshots/html-validation-students.png) |
| Observation prototype | 0 | 0 | [Validation result](documentation/screenshots/html-validation-prototype.png) |
| 404 page | 0 | 0 | [Validation result](documentation/screenshots/html-validation-404.png) |

The Observation Guide returned five informational messages about trailing slashes on void elements. These were not errors or warnings. The attributes were quoted, so no changes were needed.

#### Final HTML recheck — 9 December 2026

All five deployed pages were rechecked after the favicon was added. Each page returned no errors or warnings. The Observation Guide still showed five informational messages about trailing slashes on void elements.

- [Home](documentation/screenshots/html-validation-home-final.png)
- [Observation Guide](documentation/screenshots/html-validation-guide-final.png)
- [Student Learning Hub](documentation/screenshots/html-validation-students-final.png)
- [Observation prototype](documentation/screenshots/html-validation-prototype-final.png)
- [404 page](documentation/screenshots/html-validation-404-final.png)

### CSS validation

The deployed stylesheet, `assets/css/style.css`, was checked using the W3C CSS Validation Service on 3 December 2026. It passed with no errors under the CSS Level 3 + SVG profile.

[View CSS validation result](documentation/screenshots/css-validation.png)

### Manual testing: Observation prototype

**Observation review — Pass.** I completed the required fields with fictional information and selected **Review observation**. The description, learning demonstrated and possible next steps appeared under their own labels and matched the answers I entered.

[View the observation review screenshot](documentation/screenshots/observation-review.png)

**Spaces-only answers — Pass.** I entered only spaces in each of the four required text fields in turn, keeping the other required answers valid. Each field showed a validation message and prevented the review from opening. After I replaced the spaces with valid text, the review opened.

**JavaScript disabled — Pass.** I disabled JavaScript in Chrome and refreshed the prototype. The page displayed a message asking me to enable JavaScript, and the Review observation button did not submit the form. After I enabled JavaScript and refreshed, the review worked again.

On 3 December 2026, Chrome DevTools showed no console errors when loading the deployed prototype or attempting empty and spaces-only submissions.

[View spaces-only validation and browser console](documentation/screenshots/prototype-spaces-validation.png)

### Lighthouse testing

All five deployed pages were tested on 3–4 December 2026 using Chrome DevTools Lighthouse in Navigation mode with mobile and desktop emulation.

| Page and test | Performance | Accessibility | Best Practices | SEO |
| --- | --- | --- | --- | --- |
| Home — mobile before favicon fix | 88 | 100 | 96 | 100 |
| Home — mobile after favicon fix | 94 | 100 | 100 | 100 |
| Home — desktop | 99 | 100 | 100 | 100 |
| Observation Guide — mobile | 95 | 100 | 100 | 100 |
| Observation Guide — desktop | 100 | 100 | 100 | 100 |
| Student Learning Hub — mobile | 98 | 100 | 100 | 100 |
| Student Learning Hub — desktop | 92 | 100 | 100 | 100 |
| Observation prototype — mobile | 95 | 100 | 100 | 100 |
| Observation prototype — desktop | 99 | 100 | 100 | 100 |
| 404 page — mobile | 99 | 100 | 100 | 100 |
| 404 page — desktop | 91 | 100 | 100 | 100 |

The initial Home page report identified a failed request for `/favicon.ico`, which returned a 404 error. An SVG favicon was added and linked from all five pages, using a root-relative path on the 404 page to support nested missing addresses. After deployment, the favicon loaded and the repeated audit scored 100 for Best Practices.

An initial desktop audit of the Observation Guide scored 67 for Performance and displayed a warning that Chrome extensions affected the run. The audit was repeated in Incognito mode and scored 100 for Performance. Subsequent audits were also run in Incognito mode to reduce extension interference. No website code was changed between these Guide audits.

Performance scores can vary with network conditions, computer workload and browser settings. The Home page increase from 88 to 94 cannot be attributed solely to the favicon change. These results represent individual test runs.

A score of 100 for automated accessibility checks does not guarantee full accessibility. Manual keyboard and usability checks are also needed.

#### Lighthouse screenshots

- [Home — mobile before favicon fix](documentation/screenshots/lighthouse-home-mobile-before.png)
- [Home — mobile after favicon fix](documentation/screenshots/lighthouse-home-mobile-after.png)
- [Home — desktop](documentation/screenshots/lighthouse-home-desktop.png)
- [Observation Guide — mobile](documentation/screenshots/lighthouse-guide-mobile.png)
- [Observation Guide — desktop](documentation/screenshots/lighthouse-guide-desktop.png)
- [Student Learning Hub — mobile](documentation/screenshots/lighthouse-students-mobile.png)
- [Student Learning Hub — desktop](documentation/screenshots/lighthouse-students-desktop.png)
- [Observation prototype — mobile](documentation/screenshots/lighthouse-prototype-mobile.png)
- [Observation prototype — desktop](documentation/screenshots/lighthouse-prototype-desktop.png)
- [404 page — mobile](documentation/screenshots/lighthouse-404-mobile.png)
- [404 page — desktop](documentation/screenshots/lighthouse-404-desktop.png)
### Custom 404 page
**Result Pass after fixing relative paths.**  The  missing pages were tested `/observewise/missing-page.html` and `/observewise/test/missing-page.html` on the deployed website through GITHUB pages.

The nested address initially displayed an unstyled 404 page, and the return link did not take the user back to the homepage e=when the link was clicked on. The relative paths were resolving inside the missing page's folder.

**Before Fixing:**

![Nested 404 page before the path fix](documentation/screenshots/404-before-fix.png)

 The stylesheet and internal links in `404.html` was udated to start with `/observewise/` then, after deploying commit `16c750a`, the page was retested using the nested address. The styling loaded correctly, and **Return to the home page** link opened the Home page.

**After fixing:**

![Styled 404 page after the path fix](documentation/screenshots/404-page.png)

### Observation Guide responsive layout

The deployed Observation Guide was checked using Chrome DevTools responsive mode.

| Width | Expected layout | Observed result |
| --- | --- | --- |
| 375 px | All cards stacked in one column | Passed; text fitted without clipping or sideways scrolling |
| 768 px | Example pairs side by side; UK guidance cards two per row | Passed; no text clipping observed |
| 1440 px | Example pairs side by side; four UK guidance cards in one row | Passed; layout displayed as intended |

During local testing, the preview initially appeared clipped. The viewport and document widths both measured 375 px. Resetting browser zoom and refreshing resolved the clipping without a CSS change.

### Keyboard accessibility checks

The following checks were completed in Chrome on the deployed website on 6 December 2026.

| Check | Observed result |
| --- | --- |
| Home navigation | The Observation Guide link showed a visible focus outline when reached with Tab and opened with Enter. |
| Student Hub example answer | The answer opened and closed with Enter, with focus remaining visible on the summary. |
| Collapsed navigation menu | Space opened and closed the menu. Tab and Shift + Tab moved between the menu control and navigation links, with visible focus. |
| Links checked during keyboard testing | Navigation, guidance and demonstration social links opened successfully. |
| Observation prototype | Completed the form using the keyboard, selected learning areas with Space and opened the review with Enter. Return to editing restored focus to the child identifier and preserved the answers and checkbox selections. |

[Home navigation keyboard focus](documentation/screenshots/keyboard-focus-home.png)

[Collapsed-menu keyboard focus](documentation/screenshots/keyboard-focus-mobile-menu.png)

### Microsoft Edge testing

The deployed website was checked in Microsoft Edge on Windows on 9 December 2026.

| Check | Observed result |
| --- | --- |
| Navigation | Home, Observation Guide, Student Learning Hub and Observation prototype opened successfully. |
| Student Hub example | The example answer opened and closed. |
| Narrow-window navigation | The Menu control opened and closed, and its links worked. |
| Prototype review | The review displayed the entered fictional answers. Return to editing preserved the answers and selected learning areas. |
| Nested missing page | `/observewise/test/missing-page.html` displayed the styled custom 404 page. Return to the home page opened Home successfully. |

[Edge narrow-window navigation](documentation/screenshots/edge-responsive-menu.png)


## Deployment

ObserveWise is deployed using GitHub Pages.

[View the live ObserveWise website](https://rhodarlynrockson-eng.github.io/observewise/)

### GitHub Pages deployment steps

1. Open the ObserveWise repository on GitHub.
2. Select **Settings**, then **Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select the **main** branch and **/ (root)** folder.
5. Click **Save** and wait for the deployment to complete.
6. Open the published website using the link displayed on the Pages settings screen.

Updates pushed to the main branch trigger a new deployment. After deployment, check the live website to confirm that the changes appear and work as expected.

### Running the project locally

Git and Python 3 are required. No additional packages are needed.

Create a folder for the project and open a terminal in that folder. Clone the repository:

```bash
git clone https://github.com/rhodarlynrockson-eng/observewise.git
```

Remain in the folder containing the newly created `observewise` folder. Start a local web server:

```bash
python -m http.server 8000 --bind 127.0.0.1
```

On Windows, use this command if `python` is unavailable:

```bash
py -m http.server 8000 --bind 127.0.0.1
```

Keep the terminal open and visit [the local website](http://localhost:8000/observewise/).

The server runs from the parent folder so that the `/observewise/` paths used in `404.html` work locally. The `--bind 127.0.0.1` option makes the server accessible only from your computer.

To preview the custom error page, open [the local 404 page](http://localhost:8000/observewise/404.html). Python's basic server does not automatically display this custom page for missing addresses, so missing-address behaviour must also be tested on GitHub Pages.

To edit the code, open the cloned `observewise` folder in VS Code. Press **Ctrl + C** in the server terminal when you want to stop the server.

 These instructions were tested on Windows using Python 3.12. The Home page loaded with its stylesheet and photograph. The directly opened custom 404 page was styled, and its return link opened the local Home page.

## Credits

### Learning Resources and Development Support

- Code Institute lessons provided the foundation for my HTML, CSS, responsive design and Git workflow.
- Font Awesome supplied the navigation and social media icons.
- ChatGPT was used for code explanations, debugging support, testing guidance and reviewing README text.
- No code was copied or adapted from other websites, tutorials or people beyond the sources acknowledged above.

### Research and Content

The sources linked in the Research section informed the project's purpose and design decisions. The fictional observation examples and practice activities were developed for ObserveWise based on current early years practices.

### Media

The Home page photograph, [Photo of a Kid’s Hand Placing a Wooden Block](https://www.pexels.com/photo/photo-of-a-kid-s-hand-placing-a-wooden-block-7269694/), is by Kaboompics and was downloaded from Pexels under the [Pexels licence](https://www.pexels.com/license/).

 The photograph was resized from 6720 × 4480 pixels to 1200 × 800 pixels using Microsoft Paint, hence ,reducing its file size from approximately 2.66 MB to 173 KB to help the page load faster.

 This photograph chosen because it illustrates block play, which relates to ObserveWise’s focus on early-years observations. The framing shows the activity without showing children’s faces.
