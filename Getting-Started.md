# LEAP 2025 | `API Documentation`

This Wiki will be used to document the API endpoints of the LEAP 2025 website.

## When to create pages

Create a page when a creating endpoints for a major feature or model.

Examples:

- Created **User** page for the user model, and all endpoints related to it.
- Created **Analytics** page for all analytics related endpoints. Chances are, this doesn't have a model and lives in the model of other features (e.g.: user, comments, posts, etc.), but is significant enough to be documented separately.

## Endpoint documentation

When creating an endpoint, make sure to describe the following in the file. View [Example API](https://github.com/dlsu-lscs/leap25-backend/wiki/Example-API) for a practical example.

| Field    | Required | Heading Format            | Remarks                                |
| -------- | -------- | ------------------------- | -------------------------------------- | ---------- |
| Method   | Yes      | ``## METHOD `endpoint` `` |                                        |
| Fields   | Yes      | `**Fields**`              | Use an MD table as follows:<br><br>``` |
| Field    | Type     | Description               | Example                                | Required   |
| -------- | -------- | -------------------       | -----------------                      | ---------- |
| name     | string   | The user's name           | "Alice"                                | Yes        |
| age      | int      | The user's age            | 25                                     | No         |
| email    | string   | Contact email             | "a@b.com"                              | Yes        |
| ```      |
