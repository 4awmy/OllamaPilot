# OllamaPilot: Self-Hosted AI Job Application Assistant

## Project Overview
OllamaPilot is a self-hosted, open-source replication of the ApplyPilot workflow. It is designed for users who want full control over their data and privacy by using **Ollama** for local Large Language Model (LLM) processing instead of third-party APIs (like OpenAI or Gemini).

The project consists of a **Server** that manages job data and LLM interactions, and a **CLI** for user interaction.

## Core Features
- **Self-Hosted LLM:** Uses Ollama (running models like Llama 3, Mistral, or Phi-3) for job scoring, resume tailoring, and cover letter generation.
- **Automated Discovery:** Scrapes job boards (LinkedIn, Indeed, etc.) using `python-jobspy`.
- **Intelligent Scoring:** Evaluates job descriptions against your local `profile.json` and `resume.txt`.
- **Resume Tailoring:** Generates customized resumes and cover letters locally.
- **Autonomous Application:** (Future) Browser-based auto-filling of applications.

## Technical Architecture

### 1. Backend Server (Python/FastAPI)
- **Ollama Integration:** Connects to `localhost:11434` to process prompts.
- **Job Database:** SQLite/PostgreSQL to store discovered jobs and their status.
- **Pipeline Orchestrator:** Manages the sequential stages: `Discover -> Enrich -> Score -> Tailor`.

### 2. CLI Client (Node.js/Commander or Python/Typer)
- `ollama-pilot init`: Set up local profile and LLM preferences.
- `ollama-pilot run`: Trigger the discovery and scoring pipeline.
- `ollama-pilot status`: View found and scored jobs.
- `ollama-pilot apply`: Trigger the auto-apply agent.

## Implementation Phases

### Phase 1: Infrastructure & Discovery
- [ ] Set up FastAPI server structure.
- [ ] Implement `python-jobspy` wrapper for discovery.
- [ ] Create basic CLI to trigger discovery.

### Phase 2: Ollama Integration
- [ ] Implement prompt templates for job scoring.
- [ ] Create an LLM service to communicate with Ollama API.
- [ ] Implement "Smart Extract" to parse job details using local models.

### Phase 3: Tailoring & Content
- [ ] Implement resume tailoring logic (Markdown-to-PDF).
- [ ] Create cover letter generation templates.

### Phase 4: Automation
- [ ] Integrate Playwright/Claude Code for browser automation.
- [ ] Implement CAPTCHA solving hooks.

## Why this project?
1. **Privacy:** Your resume and job data never leave your server.
2. **Cost:** Zero API costs once the server is running.
3. **Customization:** Easily tune prompts and models for your specific industry.
