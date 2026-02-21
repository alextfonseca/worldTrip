# WorldTrip

WorldTrip is a travel guide application built with Next.js and Chakra UI. It allows users to explore continents and view details about them, including top cities to visit.

## Features

- **Continent Slider:** Browse through different continents on the home page using an interactive slider.
- **Continent Details:** View detailed information about each continent, including a description, number of countries, languages spoken, and top 100 cities.
- **Responsive Design:** Optimized for various screen sizes.

## Technologies Used

- [Next.js](https://nextjs.org/) - React framework for production.
- [Chakra UI](https://chakra-ui.com/) - Simple, modular and accessible component library.
- [Swiper](https://swiperjs.com/) - Modern mobile touch slider.
- [JSON Server](https://github.com/typicode/json-server) - Full fake REST API.
- [TypeScript](https://www.typescriptlang.org/) - Typed JavaScript at Any Scale.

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
   This will start the mock API at `http://localhost:3333`.

2. Start the Next.js development server:
   ```bash
   npm run dev
   # or
   yarn dev
   ```
   This will start the application at `http://localhost:3000`.

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Project Structure

- `src/pages`: Contains the application's pages and routes.
- `src/components`: Reusable UI components.
- `src/services`: API service configuration.
- `src/styles`: Global styles and theme configuration.
- `server.json`: Mock data for the JSON server.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.
