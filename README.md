[Google Sheets Mcp](https://apify.com/salesmart-srl/google-sheets-mcp?fpr=data)

# Google Sheets MCP Server

MCP server for Google Sheets integration on Apify. Read, write, format and manage spreadsheets programmatically.

## Tools

- `list_spreadsheets` - List spreadsheet accessibili
- `get_spreadsheet` - Ottieni metadata di uno spreadsheet
- `read_sheet` - Leggi dati da un foglio
- `write_cells` - Scrivi valori in celle specifiche
- `append_rows` - Aggiungi righe in fondo al foglio
- `create_spreadsheet` - Crea nuovo spreadsheet
- `create_sheet` - Crea nuovo foglio in spreadsheet esistente
- `clear_range` - Cancella un range di celle
- `format_cells` - Applica formattazione

## Authentication

Set one of these environment variables:

- `GOOGLE_SERVICE_ACCOUNT_JSON` - Service Account credentials (recommended)
- `GOOGLE_API_KEY` - API Key (read-only, public spreadsheets only)

## Local Development

```
npm install
npm run build
GOOGLE_SERVICE_ACCOUNT_JSON='{"type":"service_account",...}' npm start
```

## Deploy to Apify

```
apify login
apify push
```

Then enable "Standby mode" in Apify Console.

## Usage

MCP endpoint: `https://your-username--google-sheets-mcp.apify.actor/mcp`