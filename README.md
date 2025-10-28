// backend/server.js
const express = require('express');
const cors = require('cors');
const mongoose = require('mongoose');

const app = express();
app.use(cors());
app.use(express.json());

// Replace with your MongoDB URI (could be local or a hosted MongoDB Atlas)
const MONGO_URI = process.env.MONGO_URI || 'mongodb://localhost:27017/testdb';

mongoose.connect(MONGO_URI, {
  useNewUrlParser: true,
  useUnifiedTopology: true,
})
.then(() => console.log('MongoDB connected'))
.catch(err => console.error('MongoDB connection error:', err));

const MessageSchema = new mongoose.Schema({
  text: String,
  createdAt: { type: Date, default: Date.now }
});

const Message = mongoose.model('Message', MessageSchema);

// Health check
app.get('/health', (req, res) => {
  res.json({ status: 'UP' });
});

// Web API endpoint
app.get('/api/messages', async (req, res) => {
  const msgs = await Message.find().sort({ createdAt: -1 });
  res.json(msgs);
});

app.post('/api/messages', async (req, res) => {
  const { text } = req.body;
  const msg = new Message({ text });
  await msg.save();
  res.json(msg);
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
  console.log(`Backend server running on port ${PORT}`);
});
<!-- frontend/index.html -->
<!DOCTYPE html>
<html>
  <head>
    <title>Full-Stack App</title>
    <meta charset="UTF-8" />
  </head>
  <body>
    <div id="root"></div>

    <script>
      const apiBase = window.API_BASE || 'http://YOUR_ALB_DNS_OR_IP:5000';

      async function fetchMessages() {
        const res = await fetch(`${apiBase}/api/messages`);
        const msgs = await res.json();
        return msgs;
      }

      async function postMessage(text) {
        const res = await fetch(`${apiBase}/api/messages`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ text })
        });
        const msg = await res.json();
        return msg;
      }

      async function renderApp() {
        const root = document.getElementById('root');

        const form = document.createElement('form');
        const input = document.createElement('input');
        input.type = 'text';
        input.placeholder = 'Enter message';
        const btn = document.createElement('button');
        btn.textContent = 'Send';

        form.append(input, btn);
        root.append(form);

        const list = document.createElement('ul');
        root.append(list);

        async function load() {
          list.innerHTML = '';
          const msgs = await fetchMessages();
          msgs.forEach(m => {
            const li = document.createElement('li');
            li.textContent = `${new Date(m.createdAt).toLocaleString()}: ${m.text}`;
            list.append(li);
          });
        }

        form.addEventListener('submit', async (e) => {
          e.preventDefault();
          if (input.value.trim() === '') return;
          await postMessage(input.value);
          input.value = '';
          await load();
        });

        await load();
      }

      renderApp().catch(err => {
        console.error(err);
        document.getElementById('root').textContent = 'Error loading app';
      });
    </script>
  </body>
</html>
