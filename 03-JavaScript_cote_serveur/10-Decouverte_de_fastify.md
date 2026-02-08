# Découverte de Fastify

Fastify est un framework web pour Node.js moderne, rapide (low overhead) et orienté performance. C'est une excellente alternative à Express.

## Installation

```bash
npm install fastify
```

## Serveur de base

```javascript
/* Import ESM (nécessite "type": "module" dans package.json) */
import Fastify from 'fastify'

const fastify = Fastify({
  logger: true // Active les logs automatiques
})

// Déclarer une route
fastify.get('/', async function handler (request, reply) {
  return { hello: 'world' } // Retourne automatiquement du JSON
})

// Lancer le serveur
try {
  await fastify.listen({ port: 3000 })
} catch (err) {
  fastify.log.error(err)
  process.exit(1)
}
```

## Pourquoi Fastify ?
1.  **Vitesse** : Un des frameworks les plus rapides du marché.
2.  **Validation de schéma** : Intégrée (via JSON Schema). Vérifie automatiquement que les données reçues sont correctes.
3.  **Extensible** : Système de plugins puissant.
4.  **Support natif de TypeScript**.

## Exemple avec validation

```javascript
const schema = {
  body: {
    type: 'object',
    required: ['name'],
    properties: {
      name: { type: 'string' }
    }
  }
}

fastify.post('/user', { schema }, async (req, reply) => {
  // Si on arrive ici, req.body est valide !
  return { id: 1, name: req.body.name }
})
```
