# BookSpace – Online Bookstore

BookSpace is a responsive online bookstore built with Vue 3, Vite, and Tailwind CSS. Visitors can explore books, search and filter categories, view book details, and manage their shopping cart.

## Features

- Responsive design for mobile, tablet, and desktop.
- Dynamic book listing using Vue's `v-for`.
- Reusable Vue components.
- Search books by title or category.
- Filter books by category.
- View book details.
- Add books to the shopping cart.
- Increase and decrease book quantities.
- Remove books from the cart.
- Calculate total book quantity and total price.

## Technologies Used

| Technology | Version |
|---|---|
| Vue.js | 3.x |
| Vite | Check `package.json` |
| JavaScript | ES6+ |
| Tailwind CSS | 4.x |
| HTML5 | - |
| CSS3 | - |
| npm | Check `npm -v` |

**Note:** The exact installed Vue version is available in `package.json` under `dependencies.vue`.

## Requirements

- Node.js
- npm

## Installation

1. Clone or download the project.

2. Open the project directory:

```bash
cd BookSpase
```

3. Install dependencies:

```bash
npm install
```

## Check Vue Version

```bash
npm list vue
```

## Run Development Server

Start the project:

```bash
npm run dev
```

Open the local URL shown in your terminal, usually:

```text
http://localhost:5173/
```

## Build for Production

Build the project:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

## Project Structure

```text
BookSpase/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── books/
│   │   │   ├── BookCard.vue
│   │   │   ├── BookList.vue
│   │   │   └── BookDetails.vue
│   │   ├── cart/
│   │   │   └── ShoppingCart.vue
│   │   ├── home/
│   │   │   └── HeroSection.vue
│   │   └── layout/
│   │       ├── AppHeader.vue
│   │       └── AppFooter.vue
│   ├── data/
│   │   └── books.js
│   ├── App.vue
│   ├── main.js
│   └── style.css
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

## Author

BookSpace – Online Bookstore Project