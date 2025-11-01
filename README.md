## Overview
This project is a fully functional Product Listing Page (PLP) built as part of the Appscrip assignment. It replicates the UI design provided in the Figma file, simulating an e-commerce interface with features like a header (including navigation and search), sidebar filters (e.g., categories, price ranges), a responsive grid of product cards, pagination, and a footer. The page is optimized for SEO, responsiveness across devices (desktop, tablet, mobile), and uses mock data from the Fake Store API for dynamic product loading.
The goal is to demonstrate front-end skills in HTML, CSS, React.js, with clean code, minimal dependencies, and efficient structure. No heavy frameworks like Bootstrap are used—styling is done with pure CSS.
Features

Responsive Design: Adapts to desktop (3+ columns), tablet (2 columns), and mobile (1 column) using CSS media queries and Flexbox/Grid.
Product Grid: Displays product cards with images, titles, prices, and "Add to Cart" buttons.
Filters and Search: Sidebar for refining products (e.g., checkboxes for categories, sliders for prices) and a search bar in the header.
SEO Optimizations: Semantic HTML tags, meta descriptions, alt text for images, and optional schema.org JSON-LD for structured data.
Dynamic Data: Fetches products from https://fakestoreapi.com/products using Axios in a React useEffect hook.
Minimal DOM: Avoids unnecessary nesting for performance.
Deployment: Hosted on Netlify for live access.

### Technologies Used

Frontend: React.js (created with Create React App)
Styling: Pure CSS (with media queries for responsiveness)
Data Fetching: Axios (optional, for API integration)
Version Control: Git and GitHub
Deployment: Netlify
Tools: Node.js (v14+), npm, VS Code (with Prettier and ESLint extensions)

No additional heavy libraries are used to keep dependencies minimal.
Setup Instructions
Prerequisites

Node.js (v14 or higher) and npm: Download from https://nodejs.org/
Git: Download from https://git-scm.com/
A GitHub account
Optional: Visual Studio Code for editing

## Installation

Clone the repository:
textgit clone https://github.com/yourusername/Appscrip-task-yourname.git

Navigate to the project directory:
textcd Appscrip-task-yourname

Install dependencies:
textnpm install


Running Locally

Start the development server:
textnpm start

Open http://localhost:3000 in your browser (e.g., Google Chrome or Firefox).
Test responsiveness using browser dev tools (resize window or emulate mobile devices).

Building for Production

Build the app:
textnpm run build

The optimized files will be in the build/ folder.

## Usage

Browsing Products: View the product grid, which loads data from the Fake Store API on page load.
Filtering: Use the sidebar filters to refine products (implemented with React state for interactivity).
Search: Enter keywords in the header search bar to filter products dynamically.
SEO Testing: Use tools like Google's Structured Data Testing Tool to validate markup.
Debugging: Check console logs for API errors or use React Developer Tools.

For full design reference, view the Figma file: https://www.figma.com/file/N0Tv7yYLf3kfMLQjUncUlx/Design-Task---PLP?type=design&node-id=0-1&mode=design&t=mEpvVYQ7GInQPxXk-0
Deployment
The app is deployed on Netlify. Access the live site at: https://your-netlify-site.netlify.app (replace with your actual URL).
To deploy yourself:

Sign up for a free Netlify account at https://www.netlify.com/.
Connect your GitHub repo or drag the build/ folder to Netlify's dashboard.
Netlify will auto-detect the React app and deploy it.

### Project Structure
textAppscrip-task-yourname/
├── public/
│   ├── index.html          # Main HTML with SEO meta tags
│   └── assets/             # Images and icons (exported from Figma)
├── src/
│   ├── components/
│   │   ├── Header.js       # Navigation, logo, search bar
│   │   ├── Filters.js      # Sidebar with filters (checkboxes, sliders)
│   │   ├── ProductCard.js  # Individual product card component
│   │   ├── ProductGrid.js  # Grid layout for products
│   │   └── Footer.js       # Bottom footer
│   ├── App.js              # Main app component (assembles layout, handles state/API)
│   ├── App.css             # Global CSS styles and media queries
│   └── index.js            # React entry point
├── package.json            # Dependencies and scripts
├── .gitignore              # Ignores node_modules, etc.
└── README.md               # This file
Contributing
This is an assignment project, so contributions are not expected. However, if forking, ensure to follow the same clean code practices.
License
This project is for educational/assignment purposes only. No specific license applies unless specified.
### Contact
For questions, reach out via GitHub issues or your assignment evaluator.
GitHub Repo: https://github.com/yourusername/Appscrip-task-yourname
Live Demo: https://your-netlify-site.netlify.app (update with actual links)
