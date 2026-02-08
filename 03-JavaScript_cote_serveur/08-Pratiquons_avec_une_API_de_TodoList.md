# Pratiquons avec une API de TodoList (Sans framework)

Créons une petite API REST pour gérer des tâches.
Endpoints :
- `GET /todos` : Récupérer tout
- `POST /todos` : Créer
- `DELETE /todos` : Supprimer (par ID dans l'URL ? `DELETE /todos?id=1`)

```javascript
const http = require('http');

let todos = [
    { id: 1, title: 'Faire les courses', completed: false },
    { id: 2, title: 'Apprendre Node.js', completed: true }
];

const server = http.createServer((req, res) => {
    // Configurer les headers CORS si besoin
    res.setHeader('Content-Type', 'application/json');

    // GET /todos
    if (req.method === 'GET' && req.url === '/todos') {
        res.end(JSON.stringify(todos));
        return;
    }

    // POST /todos
    if (req.method === 'POST' && req.url === '/todos') {
        let body = '';
        req.on('data', chunk => {
            body += chunk.toString();
        });
        req.on('end', () => {
            const newTodo = JSON.parse(body);
            newTodo.id = Date.now(); // ID simple
            todos.push(newTodo);
            res.statusCode = 201; // Créé
            res.end(JSON.stringify(newTodo));
        });
        return;
    }

    // DELETE /todos?id=...
    if (req.method === 'DELETE' && req.url.startsWith('/todos')) {
        const urlParams = new URL(req.url, `http://${req.headers.host}`);
        const id = parseInt(urlParams.searchParams.get('id'));

        todos = todos.filter(t => t.id !== id);
        res.statusCode = 204; // No Content
        res.end();
        return;
    }

    // 404
    res.statusCode = 404;
    res.end(JSON.stringify({ error: 'Route not found' }));
});

server.listen(3000, () => console.log('API running on port 3000'));
```
