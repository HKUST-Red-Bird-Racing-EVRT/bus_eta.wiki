This is a guide on how to install a CORS proxy on a debian based system. If you are using something else, feel free to ask ChatGPT.

Step 1: install node.js  
`curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -`  
`sudo apt install -y nodejs`  
  
Verify the installation:  
`node -v`  
`npm -v`  
  
Step 2: Create the Proxy Server  
`mkdir ~/cors-proxy`  
`cd ~/cors-proxy`  
`npm init -y`  
`npm install express node-fetch@2 cors`  
  
Create the proxy file:  
`nano index.js`  
  
Paste this code:  
```javascript
const express = require('express');
const fetch = require('node-fetch');
const cors = require('cors');
const { exec } = require('child_process');

const app = express();
const PORT = 3000;

app.use(cors());

// Proxy route
app.get('/proxy', async (req, res) => {
    const targetUrl = req.query.url;
    if (!targetUrl) {
        return res.status(400).json({ error: 'Missing "url" query parameter.' });
    }

    try {
        const response = await fetch(targetUrl);
        const contentType = response.headers.get('content-type');
        res.setHeader('Content-Type', contentType);
        const body = await response.text();
        res.send(body);
    } catch (error) {
        res.status(500).json({ error: 'Failed to fetch target URL.', detail: error.message });
    }
});

// Time sync route
app.get('/sync-time', (req, res) => {
    exec('sudo timedatectl set-ntp true', (error, stdout, stderr) => {
        if (error) {
            console.error(`Error syncing time: ${error.message}`);
            return res.status(500).json({ error: 'Failed to sync time.', detail: error.message });
        }
        if (stderr) {
            console.error(`stderr: ${stderr}`);
            return res.status(500).json({ error: 'Failed to sync time.', detail: stderr });
        }
        console.log(`Time synced successfully: ${stdout}`);
        res.json({ message: 'Time synced successfully.', output: stdout });
    });
});

// Start the proxy server
app.listen(PORT, () => {
    console.log(`CORS proxy running at http://localhost:${PORT}`);
});
```
  
Step 3: change the update.js file.  
```javascript
async function syncTime() {
    try {
        const response = await fetch('http://localhost:3000/sync-time');
        const data = await response.json();
        console.log(data.message);
    } catch (error) {
        console.error('Failed to sync time:', error);
    }
}

// Call the function to sync time
syncTime();
```

Step 4: run the proxy  
`node index.js`  
  
First run the proxy, then start the html.  
