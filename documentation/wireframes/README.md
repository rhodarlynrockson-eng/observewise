# ObserveWise Wireframes

The original four wireframes were created in Canva before development to plan ObserveWise’s layout, navigation and content. Later additions are identified below.

## Completed wireframes

- [Home page — desktop](observewise-home-desktop.png)
- [Home page — mobile](observewise-home-mobile.png)
- [Home page — tablet](observewise-home-tablet.png)
- [Observation prototype — desktop](observewise-prototype-desktop.png)
- [Observation prototype — mobile](observewise-prototype-mobile.png)
- [Observation prototype — tablet](observewise-prototype-tablet.png)
- [Observation Guide — desktop](observewise-guide-desktop.png)
- [Observation Guide — tablet](observewise-guide-tablet.png)
- [Observation Guide — mobile](observewise-guide-mobile.png)
- [Student Learning Hub — desktop](observewise-students-desktop.png)
- [Student Learning Hub — tablet](observewise-students-tablet.png)
- [Student Learning Hub — mobile](observewise-students-mobile.png)
- [404 page — desktop](observewise-404-desktop.png)
- [404 page — tablet](observewise-404-tablet.png)
- [404 page — mobile](observewise-404-mobile.png)

The desktop and mobile layouts show how the content will adapt to different screen sizes. The prototype includes structured observation fields, the child's voice, areas of development, learning and next steps, with a reminder to use fictional information.

## Design decisions

### Why Canva was used

Canva's drag-and-drop tools made it straightforward to arrange navigation, content and form fields while I developed my design skills. Duplicating elements helped maintain consistency between layouts. Exporting the wireframes as PNG files made them easy to include in the project documentation.

### Why the original four wireframes were created

The original four wireframes covered the Home page and observation prototype at desktop and mobile sizes. The Home page introduces ObserveWise and directs users towards its resources. The prototype supports the main observation-writing activity and contains the most detailed form.

These pages were selected to plan both the introductory experience and the main task. Desktop and mobile versions explored how navigation, spacing and content could adapt to different screen widths.

The shared navigation, typography and footer established a consistent starting point for the Observation Guide, Student Hub and 404 page. Additional wireframes and responsive testing support further refinement.

### Later tablet additions

The Home page tablet wireframe was created after the initial implementation to extend the responsive design documentation. It shows stacked hero content, three information cards and footer social links.

The observation prototype tablet wireframe was also created after the initial implementation. It shows the form fields in a single column, with the fictional-information reminder before the form and social links in the footer.

### Student Learning Hub wireframes

These wireframes were created after the initial implementation to document the Student Learning Hub at desktop, tablet and mobile sizes.

The activities follow a single-column sequence: identify assumptions, build a fictional observation and reflect on the writing. This order supports students as they move from reviewing an example to practising independently.

The example answer is shown collapsed so students can attempt the task before revealing it. A link to the Observation Guide provides further support.

The layouts retain the shared header and footer, with a collapsed navigation menu on mobile. Text wraps within the narrower layouts while keeping the same activity order.

### 404 page wireframes

These wireframes were created after implementation to document the custom 404 page at desktop, tablet and mobile sizes.

The layout explains that the requested page could not be found and provides a clear link back to the Home page. Keeping the message brief helps users find their way back to the site's guidance and practice activities.

The shared header and footer maintain consistency with the rest of ObserveWise. Navigation links sit below the logo on the tablet wireframe, while the mobile version shows a collapsed menu. Text wraps within the narrower layouts.

### Footer social links

Social links were added during development to represent possible future ObserveWise channels. Their consistent footer position makes them easy to find without distracting from the observation-writing content.

The website identifies these as demonstration links. They open the platforms' home pages rather than ObserveWise accounts.

### Observation Guide layout refinement

The Observation Guide wireframes were created after the initial implementation to plan improvements to the desktop, tablet and mobile layouts.

The original page presented its guidance in a single text column. Related examples were grouped into cards to make assumptions and objective descriptions easier to compare, and to show the connection between possible learning and next steps.

The revised layout places paired example cards side by side on desktop and tablet, then stacks them on mobile. UK guidance cards appear four per row on desktop, two on tablet and one on mobile. The mobile wireframe also shows a collapsed navigation menu.

The cards were implemented using custom HTML and CSS Grid. They reuse the site's existing colours, borders and rounded corners to maintain a consistent design.

Bootstrap was not used because the layout only required a small number of card styles and responsive grid rules. Custom CSS allowed these to fit the existing stylesheet without adding a framework or overriding its default styles. This approach also deepened the practice of using CSS Grid and media queries, promoting the understanding and explanations how layouts adapts to different screen widths.