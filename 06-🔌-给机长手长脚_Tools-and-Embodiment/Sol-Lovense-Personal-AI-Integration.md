# Sol × Lovense Personal AI Integration

A private, non-commercial R&D project exploring how an authorized personal AI assistant can interact with the owner's Lovense devices through official Lovense developer interfaces.

## Project scope

The integration is designed for one adult user's own devices and account. It is not a public service, marketplace, or resale product.

Planned capabilities include:

- user-authorized device pairing and connection;
- remote device control through official Lovense APIs;
- bounded function commands with explicit duration and intensity limits;
- emergency stop available outside the model layer;
- playback of user-approved custom patterns;
- a private pattern library that can store favorites, tags, and feedback;
- model-independent access through a small MCP adapter so the same authorized tools can be used by different personal AI hosts.

## Architecture

```text
Personal AI host
      ↓
Private MCP adapter
      ↓
Lovense official API / Socket API
      ↓
Lovense Remote
      ↓
User-owned device
```

Credentials, developer tokens, account identifiers, and private pattern data are not stored in this public repository.

## Privacy and safety

The project follows a user-controlled design:

- pairing requires the account owner's explicit authorization;
- secrets stay in server-side configuration;
- model-facing tools expose only bounded actions;
- device stop is always available as a separate control;
- imported patterns remain traceable to their source;
- no private account data or device identifiers are published.

## Status

Early integration research and developer-API evaluation.

This page exists as the public project description for Lovense developer access and related integration testing.
