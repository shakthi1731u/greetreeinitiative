# Green Tree Initiative 🌱

A responsive website for a non-profit environmental organization focused on protecting the environment, fighting climate change, and encouraging people to take action for a sustainable future.

The website presents the organization's mission, stories, environmental initiatives, and donation opportunities through a clean and accessible interface.

## Project Overview

Green Tree Initiative is a front-end website project built using HTML and CSS. The website is designed to provide information about environmental issues, showcase the organization's work, encourage community participation, and allow visitors to support the cause through donations.

The project focuses on:

- Responsive web design
- Clean and structured HTML
- CSS layout techniques
- Mobile-first development
- Media queries for different screen sizes
- Reusable styling patterns
- Organized assets and stylesheets

## Pages

### 1. Home — `index.html`

The homepage introduces the organization and its mission.

It contains sections such as:

- Navigation and header
- Introduction to the organization
- Environmental mission and goals
- Featured stories
- Calls to action
- Footer and navigation links

### 2. About Us — `aboutus.html`

The About Us page provides more information about the organization, its purpose, and its environmental initiatives.

It helps visitors understand the organization and the work it is doing to make a positive environmental impact.

### 3. Donation — `donation.html`

The donation page allows visitors to learn about supporting the organization and provides a donation form interface.

It contains:

- Donation introduction
- Donation amount selection
- Donor information fields
- Payment information fields
- Donation form layout
- Footer

## Technologies Used

- **HTML5** — Structuring website content
- **CSS3** — Styling and layout
- **CSS Grid** — Creating structured layouts
- **Flexbox** — Aligning and distributing elements
- **Media Queries** — Responsive layouts for mobile, tablet, and desktop
- **Local Assets** — Images and fonts stored within the project

## Project Structure

```text
green-tree-initiative/
│
├── index.html
├── aboutus.html
├── donation.html
│
├── assets/
│   ├── about-us/
│   ├── donation/
│   ├── fonts/
│   └── ...
│
├── styles/
│   ├── reset.css
│   │
│   ├── style.css
│   ├── mobile.css
│   ├── tablet.css
│   ├── desktop.css
│   │
│   ├── style_aboutus.css
│   ├── mobile_about.css
│   ├── tablet_about.css
│   ├── desktop_about.css
│   │
│   ├── style_donation.css
│   ├── mobile_donation.css
│   ├── tablet_donation.css
│   └── desktop_donation.css
│
└── README.md
```

*The structure above represents the project's stylesheet organization; filenames should match the actual files in the repository.*

## Responsive Design

The website is designed to adapt to different screen sizes.

### Mobile

- Layouts optimized for smaller screens
- Stacked content sections
- Mobile-friendly navigation
- Readable typography
- Images adjusted to fit the viewport

### Tablet

- Improved spacing and alignment
- Adjusted content widths
- Grid and multi-column layouts where appropriate
- Better use of available screen space

### Desktop

- Wider layouts
- Multi-column sections
- Overlapping content and images where required by the design
- Larger typography and spacing
- Balanced content positioning

## CSS Architecture

The project separates styles based on page and viewport size.

| Stylesheet | Purpose |
|---|---|
| `reset.css` | Resets browser default styles |
| `style.css` | Base styles for the home page |
| `mobile.css` | Mobile-specific styles |
| `tablet.css` | Tablet layout adjustments |
| `desktop.css` | Desktop layout adjustments |
| `style_aboutus.css` | Base About Us styles |
| `mobile_about.css` | Mobile About Us styles |
| `tablet_about.css` | Tablet About Us styles |
| `desktop_about.css` | Desktop About Us styles |
| `style_donation.css` | Base Donation page styles |
| `mobile_donation.css` | Mobile Donation styles |
| `tablet_donation.css` | Tablet Donation styles |
| `desktop_donation.css` | Desktop Donation styles |

The base stylesheets establish the common design, while the viewport-specific stylesheets adjust the layout for different screen sizes.

## Assets

The `assets/` directory contains resources used throughout the website.

It may include:

- Images used in different page sections
- Background images
- Organization and campaign images
- Locally downloaded fonts
- Other visual resources

Assets are organized into folders to make them easier to maintain and reference from HTML and CSS.

## How to Run the Project

This is a static front-end project. No backend server or package installation is required to view the pages.

### Option 1: Open directly

1. Clone or download the repository.
2. Navigate to the project folder.
3. Open `index.html` in a browser.

### Option 2: Use VS Code Live Server

1. Open the project folder in VS Code.
2. Install the **Live Server** extension if it is not already installed.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

The website will open in your browser, and changes to the HTML and CSS can be viewed during development.

## Development Goals

The primary goals of this project are:

- Build a complete multi-page website.
- Practice semantic HTML structure.
- Develop responsive layouts using CSS.
- Understand the relationship between HTML structure and CSS styling.
- Implement layouts using Grid and Flexbox.
- Organize CSS by page and screen size.
- Work with local images and font assets.
- Reproduce a design reference while maintaining a structured codebase.

## Future Improvements

Potential improvements include:

- Adding form validation to the donation form.
- Integrating a backend for donation processing.
- Improving accessibility and keyboard navigation.
- Optimizing images for performance.
- Adding interactive components using JavaScript.
- Improving SEO and metadata.
- Adding more environmental stories and campaign pages.

## License

This project was developed for learning and front-end development practice. Assets used within the project may belong to their respective owners.
