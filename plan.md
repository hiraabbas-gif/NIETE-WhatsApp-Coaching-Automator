# Project: NIETE WhatsApp Coaching Automator

## Overview
A backend application deployed on Railway that acts as a WhatsApp agent. It processes voice notes to schedule teacher observations, sends pre-observation WhatsApp reminders 24 hours in advance, and automatically fetches post-observation feedback directly from the NIETE application's API to deliver to the teacher via WhatsApp.

## Tech Stack
* Backend Framework: FastAPI (Python)
* WhatsApp API: Meta Cloud API 
* Audio Processing: OpenAI Whisper API
* Intelligence/Routing: OpenAI GPT-4o
* Database: SQLite (via SQLAlchemy)
* Task Scheduling: APScheduler
* External Requests: httpx

## Core Workflows
1. Scheduling Flow: User sends a voice note -> Whisper transcribes -> LLM extracts Teacher Name and Time -> DB lookup matches teacher to their `niete_id` and WhatsApp number -> Observation saved to DB -> APScheduler queues a reminder 24 hours prior.
2. Feedback Loop Flow: App queries the NIETE API using the teacher's mapped `niete_id` -> Retrieves the latest observation scores and feedback -> Formats the raw data via LLM -> Sends a constructive WhatsApp message to the teacher.

## Development Phases

### Phase 1: Foundation & WhatsApp Webhook
* Initialize FastAPI project.
* Set up `/webhook` endpoints (GET for Meta verification, POST for receiving messages).
* Create utility functions to send text messages via the Meta API.

### Phase 2: Database & NIETE Mapping
* Set up SQLAlchemy with SQLite.
* Create `teachers` table (mapping `full_name`, `whatsapp_number`, `school_name`, and `niete_id`).
* Create `observations` table to track scheduling.
* Seed the database with a few test teachers using real `niete_id` formats.

### Phase 3: Voice Pipeline & LLM Routing
* Implement function to download media from the WhatsApp voice note URL.
* Integrate OpenAI Whisper API to transcribe the audio file.
* Integrate OpenAI Chat API to parse the transcript and return a structured JSON response (Intent: Schedule vs. Fetch Feedback, Target Teacher, Target Time).

### Phase 4: The Scheduler
* Integrate APScheduler into the FastAPI lifecycle.
* Create a job that triggers 24 hours before a scheduled observation to send the preparation message to the matched teacher's WhatsApp number.

### Phase 5: NIETE API Integration
* Build an `httpx` client to connect to the NIETE application API.
* Create a function to fetch a specific teacher's latest feedback using their `niete_id`.
* Pass the raw JSON feedback from NIETE through the LLM to format it into a conversational, professional WhatsApp message.
* Send the formatted message to the teacher.