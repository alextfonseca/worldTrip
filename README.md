# WorldTrip

WorldTrip is a travel guide application built with Next.js and Chakra UI. It allows users to explore continents and view details about them, including top cities to visit.

This project was developed as a challenge for the Ignite bootcamp by Rocketseat.

## Features

- **Continent Slider:** Browse through different continents on the home page using an interactive slider.
- **Continent Details:** View detailed information about each continent, including a description, number of countries, languages spoken, and top 100 cities.
- **Responsive Design:** Optimized for various screen sizes (mobile, tablet, desktop).
- **Travel Types:** Visual representation of different travel categories (nightlife, beach, modern, classic, etc.).

## Technologies Used

- [Next.js](https://nextjs.org/) - React framework for production (SSG/SSR).
- [Chakra UI](https://chakra-ui.com/) - Simple, modular and accessible component library.
- [Swiper](https://swiperjs.com/) - Modern mobile touch slider.
- [JSON Server](https://github.com/typicode/json-server) - Full fake REST API.
- [TypeScript](https://www.typescriptlang.org/) - Typed JavaScript at Any Scale.
- [Axios](https://axios-http.com/) - Promise based HTTP client for the browser and node.js.

## Architecture & Configuration

### API Configuration (`src/services/api.ts`)
The application uses `axios` to communicate with the backend. By default, it connects to a local JSON Server instance at `http://localhost:3333`. This can be overridden by setting the `API_URL` environment variable.

### Theme (`src/styles/theme.ts`)
The project uses a custom Chakra UI theme.
- **Colors:** Custom palettes for `whiteAlpha`, `dark` (grays/blacks), and `yellow`.
- **Fonts:** Uses the 'Poppins' font family for both headings and body text.
- **Global Styles:** Sets the default background color to `white.200` and text color to `dark.100`.

### Main Components (`src/components`)
- **Header:** Displays the logo. On inner pages (slug pages), it includes a back button to return to the home page.
- **Banner:** A large hero section on the home page featuring a background image and a call-to-action text. On larger screens, it also displays an airplane illustration.
- **TravelTypes:** A grid section displaying icons representing different types of travel (Nightlife, Beach, Modern, Classic, More...).
- **SliderContent:** The content within each slide of the Swiper component, showing the continent's image, title, and a brief subtitle.

## Data Structure (`server.json`)
The application relies on `server.json` to mock the backend data. It contains a `continent` array where each object represents a continent with properties like:
- `id`: Unique identifier.
- `name`: Name of the continent.
- `about`: Detailed description.
- `bannerUrl`: URL for the banner image.
- `cities_100`: An array of top cities to visit in that continent.

## Getting Started

### Prerequisites

Make sure you have Node.js and npm (or yarn) installed on your machine.

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd worldtrip
   ```

2. Install dependencies:
   ```bash
   npm install
   # or
   yarn
   ```

### Running the Application

To run the application, you need to start both the Next.js development server and the JSON server (which mocks the API).

1. Start the JSON server:
   ```bash
   npm run server
   # or
   yarn server
   ```
   This will start the mock API at `http://localhost:3333` using the data in `server.json`.

2. Start the Next.js development server:
   ```bash
   npm run dev
   # or
   yarn dev
   ```
   This will start the application at `http://localhost:3000`.

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Scripts

- `dev`: Starts the Next.js development server.
- `build`: Builds the application for production.
- `start`: Starts the production server.
- `lint`: Runs ESLint checks.
- `server`: Starts the JSON Server on port 3333 with a 750ms delay to simulate network latency.

## Project Structure

- `src/pages`: Contains the application's pages and routes.
  - `index.tsx`: The home page.
  - `continents/[slug].tsx`: Dynamic route for continent details.
- `src/components`: Reusable UI components.
- `src/services`: API service configuration.
- `src/styles`: Global styles and theme configuration.
- `server.json`: Mock data for the JSON server.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.
