## METHOD `/end/point`

> [!IMPORTANT]
> Use this to note something that REALLY REALLY needs to be known about the endpoint before use.

> [!NOTE]
> For minor stuff like clarrifications.

**Fields**

| Field           | Type   | Description               | Example   | Required |
| --------------- | ------ | ------------------------- | --------- | -------- |
| info.name.first | string | User's first name         | `Zel`     | Yes      |
| info.name.last  | string | User's last name          | `Kim`     | Yes      |
| info.username   | string | User's handle/username    | `@zelkim` | Yes      |
| info.batchid    | string | Batch ID of the user      | `123`     | No       |
| info.program    | string | Academic program enrolled | `BSCS-ST` | No       |

**Request Example**

```json
{
  "info": {
    "name": {
      "first": "Test",
      "last": "User"
    },
    "username": "@testuser",
    "batchid": "123",
    "program": "BSCS-ST"
  }
}
```

**Response Example**

```json
{
    "status": "ok",
    "user": {...}
}
```

**Response Codes**
| Response Code | Description | Recommended action |
| ------------- | ----------- | ------------------ |
| 200 | Success. Action pushed through successfully. | N/A |
| 400 | User-ended error. | Double check documentation to check if request is valid. |
| 500 | Server-ended error. | Contact backend team immediately. |

**References**

> [!NOTE]
> link (do not obfuscate) URLs to the files in the repository that handles this endpoint.

---
