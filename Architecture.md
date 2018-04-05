## Philosophy

The core of wurl is intentionally kept small to keep it in line with the unix philosophy of "doing one thing and doing it well". That one thing is defined as _"Establish a WebSocket connection and keep it active"_. Other features like authentication should *not* become a part of the core wurl CLI and instead be implemented elsewhere.