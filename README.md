# Testimonial Card

A responsive testimonial card built as part of a [GreatFrontEnd Projects](https://www.greatfrontend.com/projects) challenge. The project focuses on translating a provided visual design into a clean, reusable frontend component using semantic HTML and CSS.

## Preview

The final implementation features a centered testimonial card with a profile avatar, user information, and testimonial content on a subtle gradient background.

## Built With

* **HTML5** — Semantic structure and content
* **CSS3** — Layout, styling, responsive behavior, and design tokens
* **Flexbox** — Card and profile layout
* **CSS Custom Properties** — Reusable colors, typography, spacing, radius, and shadow values
* **Noto Sans** — Primary typeface
* **Responsive Design** — Fluid sizing and layout behavior across screen sizes

## Implementation Details

The testimonial card is structured using a semantic `<article>` element containing the user's profile information and testimonial content.

The profile section uses Flexbox to align the avatar, name, and username horizontally. The avatar is styled as a circular image with a fixed size, while typography and spacing are controlled through reusable CSS custom properties.

The page uses a subtle diagonal gradient background, a white card surface, rounded corners, and layered box shadows to match the provided design.

CSS custom properties were used to centralize design values such as:

* Colors
* Font sizes and line heights
* Font weights
* Spacing
* Border radii
* Card dimensions
* Avatar dimensions
* Box shadows

This makes the styling easier to maintain and allows design values to be updated consistently.

## Project Structure

```text
├── README.md
├── css/
│   └── style.css
├── designs/
├── img/
│   ├── favicon.ico
│   └── profile-thumbnail.png
├── index.html
```

## What I Focused On

* Translating the reference design into HTML and CSS
* Creating a clean and semantic HTML structure
* Matching typography, spacing, sizing, and visual hierarchy
* Using Flexbox for component layout
* Creating reusable CSS design tokens with custom properties
* Implementing a responsive card layout
* Keeping the implementation simple and maintainable

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the project

```bash
cd <project-folder>
```

### 3. Open the project

Open `index.html` in your browser or use a local development server such as the VS Code Live Server extension.

## Live Demo

[View Live Demo](https://gf-testimonial-card-project.netlify.app/)

## Repository

[View Source Code](https://github.com/dev-rome/Great-Frontend-Testimonial-Card)

## Challenge

This project was completed as part of a GreatFrontEnd Projects frontend challenge.

[GreatFrontEnd Projects](https://www.greatfrontend.com/projects)

## Author

**Dev-Rome**

* GitHub: [@Dev-Rome](https://github.com/dev-rome)
* Portfolio: [jeromehaynes.com](https://jeromehaynes.com)
* LinkedIn: [Jerome Haynes](https://www.linkedin.com/in/jerome-haynes/)

---

If you have feedback or suggestions for improving the implementation, feel free to open an issue or reach out.
