# Distributed CV Screening & Candidate Ranking Pipeline

An automated, event-driven workflow pipeline built with **n8n**, designed to streamline high-volume talent acquisition. This system ingests incoming candidate resumes, queues and batches processing jobs, converts unstructured PDF data into structured JSON, applies standardized scoring metrics, and persists results—all monitored by a real-time global error notification system.

---

## 🏗️ System Architecture

The pipeline uses a modular, distributed architecture across five core service workflows:

* **Ingestion Layer:** Webhook Queue captures incoming payload submissions asynchronously.
* **Batch Processing Layer:** Raw Data Extractor polls the queue, fetches documents in batches of 50, and extracts raw text.
* **Transformation Layer:** Data Structuring normalizes unstructured text into a validated JSON schema.
* **Evaluation Layer:** Candidate Scoring compares structured profile data against hiring criteria and logs scores in Google Sheets.
* **Observability Layer:** Global Error Handler intercepts execution failures across all workflows and issues immediate alerts via Telegram.

---

## ⚙️ Component Breakdown

### 1. Webhook Queue (Ingestion Layer)
* **Trigger:** Listens for HTTP POST requests sent to the primary endpoint.
* **Function:** Serves as the entry point for incoming candidate submissions, decoupling the submission endpoint from heavy processing tasks to prevent timeout errors and dropped payloads.

### 2. Raw Data Extractor (Batch Processing Layer)
* **Trigger:** Scheduled interval pinging the message queue.
* **Function:** Retrieves pending tasks in controlled batches (up to 50 requests per execution). Downloads the candidate CV from storage, parses the raw document text, and passes the payload to the transformation pipeline.

### 3. Raw Data to JSON (Transformation Layer)
* **Function:** Accepts unstructured text from the extractor and parses core entity fields—including Full Name, Contact Details (Email, Phone), Work Experience, and Educational Qualifications—into a normalized, validated JSON object.

### 4. Candidate Scoring & Persistence (Evaluation Layer)
* **Function:** Benchmarks the structured JSON payload against defined hiring criteria and job requirements. Calculates a normalized suitability score and persists candidate records to a centralized Google Sheets dashboard in real time.

### 5. Global Error Handler (Observability & Incident Management)
* **Trigger:** Invoked automatically upon workflow error execution or unhandled exceptions across any connected module (`Global Error Handler.json`).
* **Function:** Captures error metadata (workflow ID, failed node, execution timestamp, error message) and instantly dispatches structured incident alerts to system administrators via a custom Telegram Bot webhook.

---

## 🛠️ Prerequisites & Integrated Services

* **n8n** (Self-hosted or Cloud instance)
* **Upstash** (Redis queue management for batching and rate-limiting)
* **Google Workspace API** (Google Drive for document handling / Google Sheets for persistence)
* **Telegram Bot API** (Real-time alerting & incident management)

---

## 🚀 Key Highlights & Engineering Impact

* **Resilience & Zero Silent Failures:** Integrated global error reporting ensures immediate visibility into broken webhooks, API limits, or parsing errors before they impact data integrity.
* **Rate-Limit & Spiking Defense:** Asynchronous queueing via Upstash prevents system failure during sudden hiring spikes.
* **Modular Maintainability:** Each workflow operates as an independent node module, allowing individual components (such as the scoring logic or storage destination) to be swapped or updated without breaking the ingestion pipeline.
* **Transferable Logic:** Demonstrates distributed automation patterns directly applicable to marketing operations, including multi-touch lead scoring, data enrichment, and cross-platform payload routing.
