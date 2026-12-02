# Aula · Webhook e HTTP Request (n8n)

Workflow n8n que recebe uma requisição GET, busca a temperatura atual na API pública [Open-Meteo](https://open-meteo.com/) e devolve um JSON.

## Fluxo

1. **Webhook** (GET `/clima-aula`) recebe o parâmetro `cidade`.
2. **Definir coordenadas** converte `sp`, `rj` ou `bsb` em latitude e longitude.
3. **HTTP Request** consulta a Open-Meteo.
4. **Formatar resposta** monta o JSON final.
5. **Respond to Webhook** devolve a resposta, com CORS liberado.

## Como usar

1. No n8n, importe o arquivo `workflow.json` (menu do workflow > Import from File).
2. Publique o workflow.
3. Chame: `GET https://<sua-instancia>/webhook/clima-aula?cidade=sp`

Exemplo de resposta:

```json
{
  "cidade": "São Paulo",
  "temperatura": 22.7,
  "unidade": "°C",
  "horarioLocal": "2026-12-02T20:15",
  "fonte": "Open-Meteo"
}
```

Não precisa de credenciais.
