# LEAP 2025 | `API Documentation`

This Wiki will be used to document the API endpoints of the LEAP 2025 website.

## When to create pages

Create a page when a creating endpoints for a major feature or model.

Examples:

- Created **User** page for the user model, and all endpoints related to it.
- Created **Analytics** page for all analytics related endpoints. Chances are, this doesn't have a model and lives in the model of other features (e.g.: user, comments, posts, etc.), but is significant enough to be documented separately.

## documenting endpoints

When creating an endpoint, make sure to describe the following in the file. View [Example API](https://github.com/dlsu-lscs/leap25-backend/wiki/Example-API) for a practical example.

| Field            | Required              | Remarks                                                                                                                                                                  |
| ---------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Method           | Yes                   | Use ``## METHOD `endpoint` `` to declare the heading.                                                                                                                    |
| Fields           | Yes                   | Use an MD table as seen in [Example API](https://github.com/dlsu-lscs/leap25-backend/wiki/Example-API)                                                                   |
| Request Example  | Yes                   | Practical JSON example of a request.                                                                                                                                     |
| Response Example | Yes                   | Practical JSON example of a response.                                                                                                                                    |
| Response Codes   | Yes                   | Response codes and their meaning for the endpoint. The sample shown in Example API should be a standard, but may vary when obfuscating responses for specific endpoints. |
| References       | Optional, but advised | Links to files where the code to the endpoint is found. Do not `[hyper](link)`. This will save you time when debugging.                                                  |

## blockquoting

Blockquote when necessary. Do not abuse blockquotes to keep the essence of importance for actual crucial endpoints.
