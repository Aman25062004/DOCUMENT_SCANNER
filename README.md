# Document Scanner

A React application that uses OpenCV.js to create a document scanning effect on uploaded images. This application demonstrates how to integrate OpenCV.js with React for image processing tasks.

## Features

- Upload images and apply a scan-like effect
- Real-time image processing with OpenCV.js
- Responsive design with Tailwind CSS
- Optimized for performance

## Optimizations and Bug Fixes

- Added proper loading states for OpenCV.js and image processing
- Implemented memory management with proper cleanup of resources
- Added error handling for image processing and OpenCV loading
- Limited maximum image dimensions for better performance
- Added responsive UI with improved styling
- Fixed URL memory leaks by revoking object URLs when no longer needed
- Used React hooks efficiently (useCallback, useEffect) to prevent unnecessary re-renders

## Code Documentation

The codebase is thoroughly documented with comments to improve readability and maintainability:

### Components

- **ScanPreview.jsx**: The main component that handles image processing with OpenCV.js
  - Includes detailed comments for OpenCV.js loading, image processing functions, and UI rendering
  - Documents memory management techniques and performance optimizations

- **App.jsx**: The root component that provides the application layout
  - Contains comments explaining the component structure and layout organization

### Configuration Files

- **tailwind.config.js**: Configuration for Tailwind CSS
- **vite.config.js**: Configuration for Vite build tool
- **postcss.config.js**: Configuration for PostCSS plugins
- **package.json**: Project dependencies and scripts with explanatory comments

### Styling

- **index.css**: Global styles with Tailwind imports
- **App.css**: Component-specific styles

All files include JSDoc-style comments explaining their purpose and functionality.

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

### Building for Production

```bash
npm run build
```

## How It Works

The application uses OpenCV.js to process images:

1. The image is loaded into a canvas element
2. The canvas content is converted to an OpenCV Mat object
3. The image is converted to grayscale
4. Adaptive thresholding is applied to create a scan-like effect
5. The processed image is displayed alongside the original

## Technologies Used

- React
- OpenCV.js
- Tailwind CSS
- Vite

- Live Link=> https://willowy-kitten-5a62fd.netlify.app
