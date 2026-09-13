# Chat and Admin Console

Allislet v1.0.0-alpha includes built-in operational tabs for realtime communication and remote administration. These features are designed for connected or collaborative tooling scenarios where the injected shell acts more like a management console than a static UI overlay.

## Built-in tabs

The app can surface built-in tabs for:

- realtime chat
- direct messaging
- public room communication
- remote execution administration
- user operation controls

## Realtime chat system

The chat system is built around a realtime socket-driven model that supports:

- username persistence
- public room communication
- direct messages
- connected-client message updates

This is especially useful for workflows where multiple users or operator sessions need to coordinate around the same runtime environment.

## Direct messaging and room support

The messaging system can support:

- community room conversations
- targeted DM operations
- session-aware user identity
- room state and message routing

The design fits a browser-side operational UI where collaboration and message-based coordination are part of the user experience.

## AdminStore and admin gating

The remote execution admin flow uses AdminStore.isAdmin and an admin state toggle to decide whether a user can perform privileged actions.

This provides clear separation between:

- user-facing tools
- operational controls
- remote execution actions
- moderation and session management

## Remote execution

Remote execution is one of the most powerful operational features in the SDK. It enables an authorized admin to dispatch JavaScript payloads across connected clients.

This can be used for:

- coordinated runtime actions
- testing or validation across multiple sessions
- controlled operational changes
- remote client-side actions inside managed environments

## Moderation controls

The admin console can support actions such as:

- mute user
- kick user
- track connection state
- observe active sessions

This creates a useful operational surface for managing connected runtime participants in a controlled and visible way.

## Security and governance

Because the admin console can trigger remote execution and user management actions, it is critical that the runtime enforce access control and keep the surface separated from untrusted users.

The SDK architecture supports this through:

- isolated mount boundaries
- runtime service cleanly separated from host pages
- explicit app-level feature gating
- config-driven tab activation

## Operational fit

This feature set is best suited for:

- collaborative browser debugging workflows
- internal tool dashboards
- multi-user automation tools
- operator orchestration shells
- controlled environments where session management matters

## Summary

The chat and admin console features expand Allislet beyond a single-user overlay. They turn it into a collaborative runtime shell with realtime messaging, direct communication, remote execution, and session governance while maintaining the same isolated mount and application model as the rest of the framework.
