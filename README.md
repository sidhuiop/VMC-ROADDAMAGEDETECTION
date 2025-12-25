# VMC-ROADDAMAGEDETECTION
This project is an AI-powered pothole monitoring platform that detects road defects using YOLO, allows citizens to report issues, and provides administrators with a dashboard to track and resolve them. It combines computer vision, backend automation, and user interfaces to make road maintenance faster and smarter.  Topics

#Features
Citizen web app (Vite + React + TypeScript) with Firebase authentication and protected routes.
Report creation with image upload, geolocation and metadata, stored in MongoDB.
AI-powered image analysis via a Flask /predict-image endpoint.
Government admin dashboard (Create React App) with map visualization using Leaflet and analytics using Recharts.
Admin login with token-based authentication against http://localhost:5000/api/login.

#Project Structure
This section summarizes the main modules and how they relate.

user-panel/ – Citizen UI (Vite + React + TS + Tailwind + shadcn/ui).
user-panel/backend/ – Node/Express API integrating with MongoDB and Flask AI.
user-panel/models/Report.js – MongoDB schema for stored reports.
user-panel/integrations/firebase/ – Firebase auth, Firestore and Storage client.
admin-panel/ – Admin dashboard (CRA + Tailwind).
Flask AI service – Python app with /predict-image route listening on port 5001.

#High-Level Architecture
This diagram shows how the pieces connect.
flowchart LR

  %% CLUSTERS
  subgraph CitizenApp ["Citizen Web App - User Panel"]
      U["User Browser"]
  end

  subgraph Firebase ["Firebase Services"]
      FA["Auth"]
      FD["Firestore and Storage"]
  end

  subgraph NodeAPI ["Node Express API - User Backend"]
      E["Express API 5000"]
      M["MongoDB Database"]
  end

  subgraph FlaskAI ["Flask AI Detection Service"]
      F["Predict Image API 5001"]
  end

  subgraph AdminApp ["Admin Dashboard Panel"]
      A["Admin Browser"]
  end

  %% CONNECTIONS
  U -->|Login and Signup| FA
  U -->|Submit Report with Image| E

  E -->|Store and Query Data| M
  E -->|Send Image to AI| F
  F -->|AI Response| E

  FA -->|Authentication State| U
  U -->|Retrieve Dashboard Data| FD

  A -->|Login Request| E
  A -->|Fetch Reports and Stats| E
  E -->|Return Aggregated Data| A

#Prerequisites
Make sure you have these installed before running the project.

Node.js (LTS) and npm or bun.
Python 3 for the Flask AI service.
MongoDB instance (Atlas or self-hosted).
A Firebase project (Web app) with Email/Password auth enabled.

