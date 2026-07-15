# Kafew Digital Solutions

The official marketing website for **Kafew Digital Solutions**, a Kenyan technology consultancy. It presents the company's digital transformation services, selected work, industry focus, operating approach, practical technology insights, and contact channels.

Built as a responsive single-page React application with an in-app article reading experience.

## Highlights

- Responsive consultancy website for desktop and mobile
- Service pages for custom software, AI solutions, business intelligence, and cloud solutions
- Selected-work showcase with project imagery for Mwas Beauty, Shamba Smart, and Haven Property Manager
- Industry, process, results, testimonial, and contact sections
- Searchable and filterable Insights catalogue
- Consistent long-form article layout for ERP, school websites, AI, agriculture, and WhatsApp-first salon operations
- Article table of contents, print action, and CTA that returns visitors to the contact section
- Dark appearance toggle and mobile navigation
- Direct email, phone, and WhatsApp contact links

## Technology

- [React](https://react.dev/)
- [Vite](https://vite.dev/)
- [Lucide React](https://lucide.dev/)
- Plain CSS with responsive breakpoints

## Getting started

### Prerequisites

- Node.js 18 or newer
- npm

### Install and run

```bash
npm install
npm run dev
```

Vite will print a local development URL, normally `http://localhost:5173`.

### Production build

```bash
npm run build
```

The optimized static site is generated in `dist/`.

To preview the production build locally:

```bash
npm run preview
```

## Project structure

```text
.
├── public/
│   └── images/              # Brand and selected-work visual assets
├── src/
│   ├── main.jsx             # Application content, interactions, and insight articles
│   └── styles.css           # Global design system and responsive styling
├── index.html               # Vite entry document
├── package.json             # Scripts and dependencies
└── README.md
```

## Content maintenance

Most website copy and data are intentionally kept close to the UI in `src/main.jsx` for straightforward maintenance.

| Update | Location |
| --- | --- |
| Services and capabilities | `services` and the capability sections in `src/main.jsx` |
| Selected-work cards | `projects` in `src/main.jsx` |
| Project screenshots | `public/images/` |
| Insight card catalogue | `insights` in `src/main.jsx` |
| Full insight articles | `insightArticles` in `src/main.jsx` |
| Contact details | Contact section in `src/main.jsx` |
| Layout, colours, typography, and responsive rules | `src/styles.css` |

When adding a new selected-work image, place it in `public/images/` and reference it from the corresponding project using a root-relative path, for example `/images/project-name.jpg`.

## Contact links

The site currently points visitors to:

- Email: `hello@kafew.co.ke`
- Phone / WhatsApp: `+254 750 979 233`
- Location: Nairobi, Kenya

Update these values in the contact section before deploying if the business details change.

## Deployment

This is a static Vite application and can be deployed to any static hosting provider, including GitHub Pages, Netlify, Vercel, Cloudflare Pages, or a conventional web host.

Deployment workflow:

1. Run `npm run build`.
2. Upload or deploy the generated `dist/` directory.
3. Configure the hosting provider to serve `index.html` for unknown routes if a future router is introduced.
4. Verify contact links, image paths, the Insights experience, and mobile layout after deployment.

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Starts the Vite development server with hot reload. |
| `npm run build` | Creates the optimized production build in `dist/`. |
| `npm run preview` | Serves the production build locally for final checks. |

## Contributing

Before committing changes, run:

```bash
npm run build
```

Please keep new images optimized, preserve the responsive layouts, and make sure any new insight card has a matching article experience or an intentional destination.

## License

This repository is licensed under the terms in [LICENSE](LICENSE).
