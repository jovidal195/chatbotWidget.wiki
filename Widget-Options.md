# ChatWidget Options

You can configure the chatbot widget by passing an options object to the constructor:

```js
new ChatWidget({ ... });
```

---

## Available Options

### alignment
**Type:** `string`  
**Default:** `'right'`  
Defines the horizontal position of the widget. Possible values: `'left'` or `'right'`.

---

### padding
**Type:** `number`  
**Default:** `20`  
Distance in pixels between the widget and the edge of the screen.

---

### width
**Type:** `string`  
**Default:** `'300px'`  
Width of the chat widget container.

---

### height
**Type:** `string`  
**Default:** `'200px'`  
Height of the chat message area (not the total widget).

---

### minimized
**Type:** `boolean`  
**Default:** `true`  
If `true`, the widget is collapsed on page load.

---

### botName
**Type:** `string`  
**Default:** `'Bot'`  
Name displayed for bot messages.

---

### user
**Type:** `string`  
**Default:** `'Vous'`  
Name displayed for the user when sending messages.

---

### messageUrl
**Type:** `string`  
**Default:** `''`  
URL endpoint to send text messages (via POST request with JSON body).  
Expected server response:

```json
{
  "reply": "Message content",
  "audio": "Base64-encoded-audio (optional)"
}
```

---

### recordUrl
**Type:** `string`  
**Default:** `''`  
URL to which recorded audio is uploaded (as multipart/form-data).

---

### `getAuthToken`  
**Type:** `function` *(async)*  
**Default:** `undefined`  

Called automatically before each AJAX request.  
Must return an authentication token (e.g., JWT) as a string.  
The token is added to the HTTP header as:  
`Authorization: Bearer <token>`

**Examples**

_Local token:_

```js
getAuthToken: async () => {
  return localStorage.getItem('access_token');
}
```

_Remote token:_

```js
getAuthToken: async () => {
  const res = await fetch('/auth', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ user: 'abc' })
  });
  const data = await res.json();
  return data.token;
}
```

If the function returns `null`, no `Authorization` header is sent.

---

### recordButton
**Type:** `boolean`  
**Default:** `false`  
If `true`, displays a microphone button for voice input.

---

### maintain2Record
**Type:** `boolean`  
**Default:** `true`  
If `true`, voice is recorded only while the button is held (mousedown/mouseup).  
If `false`, a single click toggles recording.

---

### i18n
**Type:** `object`  
**Default:**

```js
{
  title: 'Chat',
  placeholder: 'Votre message...',
  minimizeButton: '–'
}
```

Allows UI text customization:

- `title`: Header title of the widget.
- `placeholder`: Placeholder in the input field.
- `sendButton`: (Optional) Text shown on the send button.
- `minimizeButton`: Symbol or label for minimizing the widget.
