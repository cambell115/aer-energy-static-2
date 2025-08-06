I have analyzed the provided files. Here is the style guide based on my findings:

## AER Energy Website Style Guide

This style guide provides a comprehensive overview of the design system used on the AER Energy website, enabling the creation of new pages with a consistent visual identity.

### 1. Color Scheme

The color palette is based on a few key colors that create a clean, professional, and modern look.

*   **Primary Green:** `#81c391` (Used for buttons, accents, and highlights)
*   **Dark Teal:** `#032933` (Used for the footer background and some text)
*   **Near Black:** `#272b27` (Primary text color)
*   **Light Gray:** `#f7fdf7` (Primary background color)
*   **Medium Gray:** `#e7f0e7` (Secondary background color)
*   **White:** `#ffffff` (Used for text on dark backgrounds and some UI elements)

### 2. Typography

The website uses a single, versatile font family called **BDO Grotesk**. It's a variable font, allowing for a range of weights to be used for different typographic purposes.

*   **Font Family:** `BDO Grotesk, sans-serif`
*   **Headings (h1, h2):** Lighter weights (e.g., `font-variation-settings: "wght" 380;`)
*   **Subheadings (h3, h4):** Medium weights (e.g., `font-variation-settings: "wght" 400;` or `font-variation-settings: "wght" 450;`)
*   **Body Text:** Regular weight (e.g., `font-variation-settings: "wght" 480;`)
*   **Bold Text:** Heavier weight (e.g., `font-variation-settings: "wght" 575;` or `font-weight: 700;`)

### 3. Layout and Structure

The website employs a consistent layout structure based on sections and containers.

*   **`section`:** The primary building block for pages. Sections are used to group related content and often have a top and bottom padding of `72px` and `144px` respectively.
*   **`container---main`:** A centered container with a maximum width of `1452px` and horizontal padding of `24px`. This is used to hold the main content of each section.
*   **Grids:** The site uses CSS Grid for layout, particularly for the `team-grid` and `feature-cards-grid`. These grids are responsive and adapt to different screen sizes.

### 4. Reusable Components

The website features a variety of reusable components that can be easily repurposed for new pages.

#### **Buttons**

*   **`.button`:** The base button class. It has a transparent background, a 1px solid border, and rounded corners.
    *   **`.button.white`:** A white button for use on dark backgrounds.
    *   **`.button.bg-primary-1`:** A button with a solid green background.
    *   **`.button.arrow-right` / `.button.arrow-down`:** Buttons with an arrow icon.

#### **Navigation**

*   **`.navbar`:** The main navigation bar at the top of the page. It includes the logo, navigation links, and a contact button.
*   **`.footer`:** The website footer, which contains the logo, contact information, and a sitemap.

#### **Forms**

*   **`.form-input`:** The standard input field. It has a bottom border and a transparent background.
*   **`.form-button`:** The submit button for forms.

#### **Cards**

*   **`.feature-card`:** Used to display features or key information. It typically includes an icon, a heading, and a short description.
*   **`.team-member`:** Used to display team members with their photo, name, and title.

#### **Other Components**

*   **`.accordion-item`:** A collapsible content area used for the FAQ section.
*   **`.image-bg-header`:** A full-width header with a background image.
*   **`.metrics-promo-section`:** A section for displaying key metrics and statistics.

### 5. Navigation and Page Structure

The website has a clear and logical navigation structure.

*   **Main Navigation:** Home, About, Technologies (with a dropdown), and Carbon Credits.
*   **Footer Navigation:** A more detailed sitemap with links to all major pages.
*   **Page Structure:** Most pages follow a similar structure: a header, followed by a series of sections that present the content in a clear and organized manner.

### How to Create a New Page

To create a new page that matches the existing design, follow these steps:

1.  **Start with the basic HTML structure:** Use the same `DOCTYPE`, `html`, `head`, and `body` tags as the existing pages.
2.  **Include the CSS files:** Link to `normalize.css`, `webflow.css`, and `aer-energy.webflow.css` in the `head` of your HTML file.
3.  **Use the existing components:** Copy and paste the HTML for the navbar and footer into your new page.
4.  **Build the page content:** Use the `section` and `container---main` classes to structure your content.
5.  **Apply the styles:** Use the classes defined in this style guide to style your content, including headings, text, buttons, and other elements.
6.  **Be consistent:** Refer to the existing pages as a guide to ensure that your new page is consistent with the overall design of the website.

By following this style guide, you can create new pages that are visually consistent with the rest of the AER Energy website, ensuring a seamless user experience.