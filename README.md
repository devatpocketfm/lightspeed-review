# Private preview

A private, password-protected static page of design options.

Everything except the lock screen (`index.html`) is encrypted in the browser with AES-256-GCM, using a key derived from the password (PBKDF2-SHA256, 600,000 iterations). The files in this repo can't be read without the password.

This page isn't meant to be indexed.
