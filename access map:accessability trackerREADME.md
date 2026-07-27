const express = require('express');
const sqlite3 = require('sqlite3').verbose();
const cors = require('cors');
const app = express();
const PORT = 4000;
app.use(cors()); app.use(express.json());
const db = new sqlite3.Database('./accessibility.db');
db.serialize(() => {
 db.run(`CREATE TABLE IF NOT EXISTS places (
 id INTEGER PRIMARY KEY AUTOINCREMENT,
 name TEXT NOT NULL, address TEXT,
 latitude REAL NOT NULL, longitude REAL NOT NULL,
 hasRamp INTEGER DEFAULT 0, hasLift INTEGER DEFAULT 0,
 overallRating REAL DEFAULT 0,
 createdAt TEXT DEFAULT (datetime('now')))`);
 db.run(`CREATE TABLE IF NOT EXISTS feedback (
 id INTEGER PRIMARY KEY AUTOINCREMENT,
 placeId INTEGER NOT NULL, rating INTEGER NOT NULL,
 comment TEXT, createdAt TEXT DEFAULT (datetime('now')),
 FOREIGN KEY (placeId) REFERENCES places(id) ON DELETE CASCADE)`);
});
// GET /api/places — fetch all accessible locations
app.get('/api/places', (req, res) => {
 db.all('SELECT * FROM places', [], (err, rows) => {
 if (err) return res.status(500).json({ error: err.message });
 res.json(rows);
 });
});
// POST /api/places — add new location
app.post('/api/places', (req, res) => {
 const { name, latitude, longitude, hasRamp, hasLift, rating } = req.body;
 if (!name || !latitude || !longitude)
 return res.status(400).json({ error: 'Missing required fields' });
 db.run(
 `INSERT INTO places (name,latitude,longitude,hasRamp,hasLift,overallRating)
 VALUES (?,?,?,?,?,?)`,
 [name, latitude, longitude, hasRamp||0, hasLift||0, rating||0],
 function(err) {
 if (err) return res.status(500).json({ error: err.message });
 res.json({ id: this.lastID });
 });
});
// POST /api/places/:id/feedback — submit community feedback
app.post('/api/places/:id/feedback', (req, res) => {
 const { rating, comment } = req.body;
 const placeId = req.params.id;
 db.run('INSERT INTO feedback (placeId,rating,comment) VALUES (?,?,?)',
 [placeId, rating, comment], function(err) {
 if (err) return res.status(500).json({ error: err.message });
 // Recalculate overallRating
 db.get('SELECT AVG(rating) AS avg FROM feedback WHERE placeId=?',
 [placeId], (err, row) => {
 db.run('UPDATE places SET overallRating=? WHERE id=?',
 [row.avg, placeId]);
 res.json({ success: true, newRating: row.avg });
 });
 });
});
app.listen(PORT, () => console.log(`AccessMap API running on port ${PORT}`));
