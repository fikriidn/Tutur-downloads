# Signed dictionary updates

Files the Tutur app downloads automatically (`https://raw.githubusercontent.com/fikriidn/Tutur-downloads/main/updates/`).
Every manifest is signed with Ed25519 and every file is checked with SHA-256 by the app,
so a modified file is rejected. Do not edit these files by hand, except `v1/config.json`
(`ai_url` = address of the Terjemah Gaya service).
