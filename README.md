# Pudukkottai Heritage Portal

A web-based cultural heritage portal showcasing the historical places and monuments of Pudukkottai District, Tamil Nadu.

## Features

- Browse heritage sites by categories (Temples, Forts, Caves, Palaces, Marine, Ponds, Museums)
- Interactive map view with GPS navigation using Leaflet.js
- Image galleries for major heritage sites (6 photos each)
- Responsive design for all devices
- Simple student-friendly code for MCA project

## Tech Stack

- **Frontend**: React + TypeScript + Vite
- **Styling**: Tailwind CSS
- **Maps**: Leaflet.js with OpenStreetMap
- **Backend**: Node.js + Express (optional)
- **Database**: MySQL (optional - static data available)

## Installation

### Frontend
```bash
npm install
npm run dev
```

### Backend
```bash
cd backend
npm install
node server.js
```

## Database Setup

1. Create MySQL database: `heritage_portal`
2. Import schema: `backend/database.sql`
3. Update database credentials in `backend/server.js`

## Project Structure

```
├── src/
│   ├── assets/         # Images and static files
│   ├── components/     # React components
│   ├── pages/          # Page components
│   └── data/           # Static data
├── backend/
│   ├── server.js       # Express API
│   └── database.sql    # Database schema
└── public/             # Public assets
```

## Heritage Sites with Galleries

1. Sittannavasal Cave Temple - Jain frescoes (6 photos)
2. Kudumiyanmalai Temple - Musical inscriptions (6 photos)
3. Thirumayam Fort - Military architecture (6 photos)
4. Avudaiyarkovil Temple - Stone rings (6 photos)
5. Narthamalai Temple - Chola architecture (6 photos)
6. Government Museum - Archaeological artifacts (6 photos)
7. Muthumariamman Temple - Goddess temple (6 photos)
8. Pudukkottai Palace - Royal residence (6 photos)

## All Heritage Sites

1. Kudumiyanmalai Temple
2. Thirumayam Fort
3. Sittannavasal Cave Temple
4. Pudukkottai Palace
5. Avudaiyarkovil Temple
6. Narthamalai Vijayalaya Choleeswaram
7. Government Museum, Pudukkottai
8. Arulmigu Muthumariamman Temple

## URLs

- Home: http://localhost:8082
- Map View: http://localhost:8082/map
- Galleries: http://localhost:8082/place-gallery/[place-id]
- Places: http://localhost:8082/places

## License

MIT
