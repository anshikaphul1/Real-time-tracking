Real-Time Location Tracker

A real-time web application that tracks and displays the live location of connected users on an interactive map. Built using Node.js, Express, Socket.io, and Leaflet.js.

🚀 Features

✅ Real-time location sharing using WebSockets
✅ Displays each user as a marker on the map
✅ Updates marker position instantly when the user moves
✅ Removes marker when a user disconnects
✅ Lightweight and fast
✅ Fully browser-based UI

🛠️ Tech Stack
Component	Technology
Backend	Node.js, Express.js
Real-Time Communication	Socket.io
Frontend Map	Leaflet.js
Template Engine	EJS
Styling	CSS
📂 Project Structure
REAL-TIME-TRACKER/
├── public/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
├── views/
│   └── index.ejs
├── app.js
├── package.json
└── package-lock.json

⚙️ Installation & Setup
1️⃣ Clone the Repository
git clone <repo-url>
cd REAL-TIME-TRACKER

2️⃣ Install Dependencies
npm install

3️⃣ Start the Server
node app.js

4️⃣ Open in Browser
http://localhost:3000

🧠 How It Works
✅ 1. User shares location

The browser sends latitude & longitude using Socket.io:

socket.emit("send-location", { latitude, longitude });

✅ 2. Server broadcasts data
socket.on("send-location", (data) => {
    io.emit("receive-location", { id: socket.id, ...data });
});

✅ 3. Frontend updates markers
socket.on("receive-location", (data) => {
    const { id, latitude, longitude } = data;
    if(markers[id]) {
        markers[id].setLatLng([latitude, longitude]);
    } else {
        markers[id] = L.marker([latitude, longitude]).addTo(map);
    }
});

✅ 4. Remove marker when user disconnects
socket.on("user-disconnected", (id) => {
    if(markers[id]) {
        map.removeLayer(markers[id]);
        delete markers[id];
    }
});

✅ Future Enhancements

🔹 User names on markers
🔹 Route history tracking
🔹 Mobile app integration
🔹 Authentication
🔹 Geofencing alerts

👩‍💻 Author

Anshika

Feel free to contribute or raise issues!
