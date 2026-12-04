# Rahmona: Telegram AI agent with memory

A Telegram AI agent that talks naturally, helps with everyday work and remembers the user over time.

The source code is private. This repository describes what the project does and how it is built.

## What it does

Understands text, documents (PDF, DOCX, XLSX, TXT, CSV, code files), photos, voice messages, video, locations and stickers, and can summarize, edit, translate and answer questions about them. It can turn the last answer into a Word file and sends a daily check-in at a chosen time. Access is limited to allowed user IDs.

## Memory

Three layers: the last 60 messages, a notebook of remembered facts updated every 10 messages, and a search over the whole archive that finds old messages relevant to the current one. Users can list what the agent remembers, reset the chat or delete everything.

## Stack

Python, SQLite, Telegram Bot API. Deployed on an Ubuntu VPS with systemd.

## Author

Shohruzbek Aliyev, founder of Altron IT Team MChJ. More projects: https://altron.uz
