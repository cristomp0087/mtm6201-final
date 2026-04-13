# Plant Pallet — Modern Plant-Based Dining in Ottawa

## Figma Designs

https://www.figma.com/design/Lx4EetEXfuEKcQDwnpF58H/Untitled?node-id=0-1&p=f&t=oa32UgseIxG9MzwZ-0


## My Process

This project started long before I wrote any code. In my UX Design course, I did research on the target audience and built three personas that ended up guiding the entire site:

- **The Event Planner** — needs catering info fast, wants to see packages and book easily.
- **The Takeout Customer** — wants to order quickly, no patience for complex navigation.
- **The Menu Browser** — wants to explore the food, see images, and get a feel for the restaurant before visiting.

From there I mapped out user journeys and built wireframes and mockups in Figma. The core idea was simple: most restaurant websites are confusing and cluttered. I wanted Plant Pallet to feel practical — each persona should find what they need in seconds. That is why the hero section has three clear call-to-action buttons (View Menu, Catering, Order Takeout) right away, and the rest of the site follows that same direct approach.

For the visual identity, I drew inspiration from nature and plant-based food. The color palette uses sage green, olive gray, warm cream, earthy clay, and charcoal — all defined as CSS custom properties so they stay consistent across the site. For typography, I picked **Fraunces** for headings because it has an organic, serif character that brings style without being too formal, and **Inter** for body text because it is clean and easy to read at any size.

I used a lot of images throughout the site on purpose. A plant-based restaurant needs to show that its food looks beautiful and appetizing — text alone would not do it justice. The images help maintain the premium feel of the restaurant.

## Challenges and How I Overcame Them

**Responsive design with three distinct layouts** was the biggest challenge. I did not want the tablet and mobile versions to just be shrunken versions of the desktop. On desktop, the hero has a full-width image with text overlay. On tablet, it becomes a two-column layout with the title and buttons on the left and the image on the right. On mobile, the image sits on top as a banner with the buttons below. Getting this to work required CSS Grid on the hero wrapper and careful ordering of media queries — I learned that when using `max-width` queries, the more specific (smaller) breakpoint must come after the broader one in the CSS, otherwise it gets overridden.

**Balancing Bootstrap with custom styles** was tricky at first. Bootstrap gives you a lot out of the box, but making it look like my Figma design meant overriding many defaults. I learned to identify which Bootstrap classes to keep (like the grid system and modal functionality) and where to add my own classes on top. Keeping track of which styles were Bootstrap and which were mine was important, so I added comments throughout the code to mark that distinction.

**The CSS-only dietary filters** were something I really wanted to try. Instead of using JavaScript, I used the `:has()` selector to show and hide menu items based on checkbox state. It was challenging to get the selector specificity right, but it works without a single line of JS, which I think is pretty cool.

**Optimizing images** for different screen sizes was more work than I expected. I created multiple versions of the hero image (different crops and sizes for mobile, tablet, and desktop) and used the `<picture>` element with `srcset` to serve the right one. This made a real difference in load times — the mobile hero is around 12KB compared to 281KB for the full desktop version.

## What I Learned

This project taught me how to go from design to code in a structured way. Starting in Figma meant I was not guessing while coding — I had a clear target to build toward. It also showed me that responsive design is not just about making things fit on smaller screens. Each screen size changes how people use the site, and the layout should reflect that.

Working with Bootstrap taught me that a framework is a starting point, not the final product. The real skill is knowing when to use it and when to write your own CSS. I also got much more comfortable with CSS Grid, custom properties, and modern selectors like `:has()`.

If I were to do this project again, I would plan my image sizes and breakpoints together from the start, instead of adjusting them later. That was the part that caused the most back-and-forth during development.

## Assets and Resources

### Frameworks and Libraries
- [Bootstrap 5](https://getbootstrap.com/) — grid system, navbar, modals, tabs, carousel
- [Bootstrap Icons](https://icons.getbootstrap.com/) — icon library

### Fonts
- [Fraunces](https://fonts.google.com/specimen/Fraunces) — Google Fonts (headings)
- [Inter](https://fonts.google.com/specimen/Inter) — Google Fonts (body text)

### Images
- All restaurant and food images are stock images sourced from royalty-free platforms with appropriate usage rights.
- Hero images were optimized and cropped into multiple sizes (480w, 768w tablet, 1200w, 1920w) in WebP format using [ImageResizer.com](https://imageresizer.com/).

### Tools
- [Figma](https://figma.com/) — wireframes, mockups, and prototyping
- [ImageResizer.com](https://imageresizer.com/) — image cropping and WebP conversion
