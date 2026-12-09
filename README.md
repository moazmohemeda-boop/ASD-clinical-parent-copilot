# Sanad AI — ASD Smart Clinical & Parent Co-Pilot

An AI-powered clinical and parent assistant built with **n8n**, **Google Gemini**, **FastAPI**, and a fine-tuned **Vision Transformer (ViT)** model (~96% AUC) to support parents of children with Autism Spectrum Disorder (ASD) and their specialists.

## Live Bot & Demo
* **Telegram Bot:** [@sanad_asd_2026_bot](https://t.me/sanad_asd_2026_bot)
* **Video Walkthrough:** [Watch Demo Video](https://drive.google.com/file/d/1nuo7vh9DJobb0HQNYXF2X9uxatZmO74L/view?usp=drive_link)

## Repository Contents
* `ASD Smart Clinical & Parent Co-Pilot.json` — Complete n8n agent workflow (input validation, specialist data sheet lookup, ViT screening routing, Gemini situation analysis, Plan B callback loop, and doctor escalation).
* `Copy_of_notebook03ecc51413.ipynb` — Google Colab notebook containing the ViT screening model (~96% AUC) served as an API via FastAPI & tunnel.

## Architecture Overview
1. **Trigger & Validation:** Validates incoming Telegram messages and checks whether child data exists in the specialist's sheet.
2. **Initial Screening (ViT + FastAPI):** Routes image-based ASD screening requests to the ViT model exposed via FastAPI so n8n can send binary images and receive predictions quickly.
3. **Situation Analysis (Gemini):** Uses child diagnosis details, sensory overload triggers, care guidelines, and specialist notes to generate practical responses via Gemini.
4. **Feedback Loop & Escalation:** Callback buttons (`Worked` / `Didn't Work`) log outcomes, trigger a **Plan B** response if needed, or stop the loop and escalate to the doctor if Plan B doesn't work.
