# APImiddlelayer
This project is a Python async service that fetches data from a REST API, validates it against a schema, and streams it into Apache Kafka in real-time.
Features

🔄 Periodically fetches data from an external API (Mockaroo / configurable API).

✅ Validates records against a schema (pydantic models).

⚡ Async processing with asyncio and aiohttp.

🔌 Sends records to Kafka using aiokafka.

🛡️ Circuit Breaker pattern to handle API failures gracefully.

📝 Structured logging for observability.

🔑 Configurable Kafka topic, bootstrap servers, and schema version.
