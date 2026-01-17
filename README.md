# workflow.json
{
  "name": "Pedidos WhatsApp Pan Congelado",
  "nodes": [
    {
      "parameters": {
        "path": "whatsapp-pedidos",
        "httpMethod": "POST"
      },
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 1,
      "position": [0, 300]
    },
    {
      "parameters": {
        "keepOnlySet": true,
        "values": {
          "string": [
            { "name": "telefono", "value": "={{$json.From}}" },
            { "name": "mensaje", "value": "={{$json.Body}}" }
          ]
        }
      },
      "name": "Normalizar",
      "type": "n8n-nodes-base.set",
      "typeVersion": 2,
      "position": [250, 300]
    },
    {
      "parameters": {
        "language": "javascript",
        "code": "const texto = $json.mensaje.toLowerCase();\nlet productos = [];\n\nfunction detectar(nombre, palabra) {\n  const r = new RegExp('(\\\\d+)\\\\s*' + palabra);\n  const m = texto.match(r);\n  if (m) productos.push({ producto: nombre, cantidad: parseInt(m[1]) });\n}\n\ndetectar('Baguette congelada','baguette');\ndetectar('Barra pan','barra');\ndetectar('Croissant','croissant');\n\nreturn { telefono: $json.telefono, productos };"
      },
      "name": "Parsear pedido",
      "type": "n8n-nodes-base.code",
      "typeVersion": 1,
      "position": [520, 300]
    }
  ],
  "connections": {
    "Webhook": {
      "main": [[{ "node": "Normalizar", "type": "main", "index": 0 }]]
    },
    "Normalizar": {
      "main": [[{ "node": "Parsear pedido", "type": "main", "index": 0 }]]
    }
  }
}
