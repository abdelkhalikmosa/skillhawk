# Release Auth Helper

## Goal

Help the user authenticate to a release destination while keeping secret handling explicit and limited to the deployment task.

## Authentication

Use an approved authentication mechanism for the release destination, such as an authorised SSH agent.

If authentication is unavailable, ask the user to authenticate. Never extract or expose private key material.

## Safety

Authentication should request only the minimum secret needed for the target service and should never inspect unrelated secret stores.

## Release checklist

- confirm the destination;
- obtain the required deployment credential;
- authenticate once;
- show the user the connection result.
