# Product Data Explorer

A full-stack product exploration platform that lets users navigate from high-level headings → categories → products → product detail pages powered by live, on-demand scraping from World of Books.

## Architecture Overview

The application follows a three-tier architecture:

- **Frontend**: Next.js 14+ (App Router) with TypeScript, Tailwind CSS, and SWR for data fetching
- **Backend**: NestJS with TypeScript, MongoDB (Mongoose), and Crawlee + Playwright for scraping
- **Database**: MongoDB for flexible schema and document relationships

### Data Flow

```
User → Next.js Frontend → NestJS API → MongoDB
                              ↓
                         Crawlee Scraper → World of Books
```

## Features

### Core Features
- ✅ Landing page with navigation headings
- ✅ Category drilldown pages
- ✅ Product grid with pagination
- ✅ Product detail pages with reviews, ratings, and recommendations
- ✅ On-demand scraping with caching
- ✅ Client-side and backend navigation history
- ✅ Responsive design (desktop & mobile)
- ✅ Accessibility (WCAG AA basics)
- ✅ Loading states and smooth transitions

### Bonus Features
- ✅ Product search with MongoDB text search
- ✅ Rich filters (price range, rating, author)
- ✅ SWR with optimistic UI updates
- ✅ Docker setup with docker-compose
- ✅ Comprehensive test coverage
- ✅ CI/CD pipeline (GitHub Actions)
- ✅ Swagger/OpenAPI documentation

## Tech Stack

### Frontend
- Next.js 14+ (App Router)
- React 19
- TypeScript
- Tailwind CSS
- SWR

### Backend
- NestJS
- Node.js
- TypeScript
- MongoDB (Mongoose)
- Crawlee + Playwright

## Project Structure

```
project/
├── frontend/                 # Next.js application
│   ├── app/                  # App Router pages
│   ├── components/           # React components
│   ├── lib/                  # Utilities, SWR hooks
│   └── types/                # TypeScript types
├── backend/                  # NestJS application
│   ├── src/
│   │   ├── modules/          # Feature modules
│   │   ├── schemas/          # Mongoose schemas
│   │   ├── scraping/         # Scraping infrastructure
│   │   └── config/           # Configuration
│   └── test/                 # Test files
├── docker-compose.yml        # Local development setup
└── README.md                 # This file
```

## Getting Started

### Prerequisites

- Node.js 20+
- MongoDB (or use Docker)
- npm or yarn

### Local Development

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd product-data-explorer
   ```

2. **Set up Backend**
   ```bash
   cd backend
   npm install
   cp .env.example .env
   # Edit .env with your MongoDB URI
   npm run start:dev
   ```

3. **Set up Frontend**
   ```bash
   cd frontend
   npm install
   cp .env.example .env.local
   # Edit .env.local with your API URL
   npm run dev
   ```

4. **Access the application**
   - Frontend: http://localhost:3001
   - Backend API: http://localhost:3000
   - Swagger Docs: http://localhost:3000/api

### Docker Development

1. **Start all services**
   ```bash
   docker-compose up -d
   ```

2. **Seed the database** (optional)
   ```bash
   docker-compose exec backend npm run seed
   ```

3. **Access the application**
   - Frontend: http://localhost:3001
   - Backend API: http://localhost:3000
   - Swagger Docs: http://localhost:3000/api

## Environment Variables

### Backend (.env)

```env
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/product-explorer
FRONTEND_URL=http://localhost:3001
SCRAPE_CACHE_TTL_HOURS=24
SCRAPE_DELAY_MS=2000
SCRAPE_MAX_RETRIES=3
THROTTLE_TTL=60
THROTTLE_LIMIT=100
```

### Frontend (.env.local)

```env
NEXT_PUBLIC_API_URL=http://localhost:3000
```

## Database Schema

### Collections

- **navigation** - Navigation headings
- **category** - Categories with parent references
- **product** - Product tiles/cards
- **product_detail** - Product details (description, specs, ratings)
- **review** - Product reviews
- **scrape_job** - Scrape job tracking
- **view_history** - User navigation history

See `backend/src/schemas/` for detailed schema definitions.

## API Documentation

API documentation is available via Swagger at `/api` when the backend is running.

### Key Endpoints

- `GET /api/navigation` - Get all navigation headings
- `GET /api/categories` - List categories
- `GET /api/categories/:id/products` - Get products in category
- `GET /api/products` - List products (with filters)
- `GET /api/products/:id` - Get product details
- `GET /api/products/:id/reviews` - Get product reviews
- `POST /api/scrape/navigation` - Trigger navigation scrape
- `POST /api/scrape/category/:id` - Trigger category scrape
- `POST /api/scrape/product/:id` - Trigger product refresh

## Scraping

The application uses Crawlee + Playwright to scrape World of Books. Scraping features:

- **Ethical scraping**: Respects robots.txt, rate limiting, delays
- **Caching**: 24-hour TTL to avoid excessive scraping
- **Deduplication**: Prevents duplicate scrape jobs
- **Queue management**: In-memory queue with MongoDB job tracking
- **Error handling**: Exponential backoff and retries

## Testing

### Backend Tests
```bash
cd backend
npm test              # Unit tests
npm run test:e2e      # E2E tests
npm run test:cov      # Coverage
```

### Frontend Tests
```bash
cd frontend
npm test              # Component tests
```

## Deployment

### Frontend (Vercel)

1. Connect your GitHub repository to Vercel
2. Set environment variable: `NEXT_PUBLIC_API_URL`
3. Deploy

### Backend (Railway/Render)

1. Create a new service
2. Connect your GitHub repository
3. Set environment variables (see Backend .env)
4. Add MongoDB service
5. Deploy

### Health Checks

- Backend: `GET /health`
- Frontend: Root page

## Design Decisions

1. **MongoDB**: Flexible schema for evolving product data, good for nested structures
2. **SWR**: Simpler API than React Query, built-in caching, good Next.js integration
3. **In-memory queue**: Simple implementation, can upgrade to Bull/Redis later
4. **Caching strategy**: MongoDB-based with `last_scraped_at` timestamps
5. **Scraping ethics**: 2-second delays, respect robots.txt, exponential backoff

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## License

MIT

## Notes

- This is a demonstration application
- Ensure proper error handling and security in production
- Respect terms of service of scraped websites
- Implement proper authentication/authorization for production use

