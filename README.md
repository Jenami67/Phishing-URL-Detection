# Chrome Extension Development for Our AI-Based Phishing URL Detection Project

Let's start from absolute zero. We'll assume no previous knowledge of Chrome extension development and gradually build the actual extension for our **AI-Based Phishing URL Detection project**.

We'll learn using this approach.

**Concept → Mechanism → Connections → Example → Experiment → Implementation**

## 1. What is a Chrome extension?

A Chrome extension is a small application that runs inside the Google Chrome browser and adds new functionality to it.

We've probably already used several extensions.

| Extension | What it does |
|---|---|
| Google Translate | Translates webpages |
| AdBlock | Blocks advertisements |
| Grammarly | Checks our writing |
| Bitwarden | Manages passwords |
| **Our extension** | Detects phishing websites |

An extension can interact with Chrome and, with appropriate permissions, the websites we visit.

For example, it can:

- Read the current website's URL.
- Capture a screenshot of the visible webpage.
- Detect when we open a new website.
- Communicate with a Python server.
- Display warning messages.
- Add elements to webpages.
- Store settings locally.

These are almost everything we need for our project.

## 2. What programming languages do we need?

The good news is that developing a Chrome extension is very similar to developing a website.

| Technology | Responsibility | Required? |
|---|---|---|
| HTML | Structure and elements | Yes, for our popup |
| CSS | Appearance and design | Yes, for styling |
| JavaScript | Logic and functionality | Yes |
| JSON | Extension configuration | Yes |
| Python | Machine learning and backend | For our project |
| Flask | Communication with Python | For our project |
| React | Advanced UI development | No |
| Database | Storing data | No, initially |

We'll use **pure HTML, CSS and JavaScript** for our extension.

We don't need React, Angular, Node.js or complicated development frameworks.

## 3. How does a Chrome extension work?

Imagine that we visit a website and click the extension icon in Chrome's toolbar.

A small window appears. This window is called a **Popup**.

Inside our popup, we eventually want to display something like this.

> 🛡️ **AI Phishing Detector**
>
> **Website:** example.com
>
> 🟢 Likely Legitimate
>
> Phishing probability: 3%
>
> Brand verification: Matched
>
> Detection method: URL + Logo
>
> **[ Scan Again ]**
>
> Automatic detection: Enabled

Or, when a suspicious website is detected:

> 🛡️ **AI Phishing Detector**
>
> 🔴 **Potential Phishing Website**
>
> Phishing probability: 97%
>
> Brand verification: Mismatch
>
> Do not enter passwords or banking information.
>
> **[ Leave Website ]**

These are illustrative results. Eventually, our trained machine learning model will provide the actual predictions.

## 4. What files make up a Chrome extension?

A Chrome extension is basically a folder containing several files.

Our final extension will have approximately this structure.

```text
PhishingDetector/
│
├── manifest.json
├── popup.html
├── popup.css
├── popup.js
├── background.js
├── content.js
│
└── icons/
    ├── icon16.png
    ├── icon48.png
    └── icon128.png
```

Let's understand each file individually.

### 4.1. manifest.json — The identity card

This is the most important file.

It tells Chrome:

- What the extension is called.
- Which version it is.
- What permissions it needs.
- Which files it should execute.
- What happens when the user clicks its icon.

Every Chrome extension requires a manifest file.

Here is a simple example.

```json
{
  "manifest_version": 3,
  "name": "AI Phishing Detector",
  "version": "1.0",
  "description": "Detects suspicious websites",

  "permissions": [
    "activeTab"
  ],

  "action": {
    "default_popup": "popup.html"
  }
}
```

Let's translate it into human language.

| Code | Meaning |
|---|---|
| `manifest_version: 3` | Use Chrome's Manifest V3 architecture |
| `name` | Extension name |
| `version` | Our application's version |
| `description` | What our extension does |
| `permissions` | What Chrome allows us to access |
| `activeTab` | Temporarily access the current tab after user interaction |
| `default_popup` | Open this HTML file when clicked |

[Manifest V3](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world) is the architecture we'll use. This simple manifest covers the popup. Automatic scanning and content scripts require additional configuration.

### 4.2. popup.html — The structure

This file defines what the user sees when clicking the extension.

For example:

```html
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="popup.css">
</head>

<body>

    <h2>AI Phishing Detector</h2>

    <p id="website">Loading...</p>

    <button id="scan">
        Scan Website
    </button>

    <script src="popup.js"></script>

</body>
</html>
```

This creates three main elements:

- A title.
- A paragraph displaying the website.
- A scanning button.

### 4.3. popup.css — The appearance

CSS controls colors, sizes, spacing, fonts and other visual properties.

```css
body {
    width: 320px;
    background: #171c24;
    color: white;
    padding: 20px;
}

button {
    background: #38796b;
    color: white;
    border-radius: 8px;
    padding: 12px;
}
```

### 4.4. popup.js — The logic

This is where things become interesting.

JavaScript allows our extension to communicate with Chrome.

For example:

```javascript
async function getWebsite() {

    const [tab] = await chrome.tabs.query({
        active: true,
        currentWindow: true
    });

    document.getElementById("website")
        .textContent = tab.url;

}

getWebsite();
```

This code reads the current webpage's address and displays it inside our popup. The scan button is only a visual example at this point.

Let's understand it slowly.

#### What is `chrome`?

Chrome provides a JavaScript object called `chrome` containing special functions that extensions can use.

We call these functions the **Chrome Extension APIs**.

For example:

| API | Function |
|---|---|
| `chrome.tabs` | Interact with browser tabs |
| `chrome.storage` | Save and retrieve information |
| `chrome.runtime` | Manage extension communication |
| `chrome.action` | Control the toolbar icon |
| `chrome.scripting` | Execute permitted scripts on webpages |
| `chrome.webNavigation` | Monitor navigation events |

Think of it like the Windows API for applications running on Windows.

#### What does `chrome.tabs.query()` mean?

It means:

> Hey Chrome, give me information about the tabs that meet my conditions.

```javascript
{
    active: true,
    currentWindow: true
}
```

These are our conditions.

- `active: true` means the currently selected tab.
- `currentWindow: true` means the current Chrome window.

Chrome returns a list of tabs. The first tab's information may look like this:

```json
{
    "id": 125,
    "title": "Google",
    "url": "https://www.google.com/",
    "active": true,
    "windowId": 1
}
```

We can then access individual properties.

```javascript
tab.url
```

Returns:

```text
https://www.google.com/
```

The [`activeTab` permission](https://developer.chrome.com/docs/extensions/develop/concepts/activeTab) gives us temporary access to this information when the user invokes the extension.

### 4.5. background.js — The background worker

Imagine that the user never clicks our extension icon.

How can we automatically detect phishing websites?

This is where the **Service Worker** comes into play.

In Manifest V3, a service worker responds to events even when the popup is closed. Chrome can suspend it when it is idle and wake it when needed.

For example:

- A website finishes loading.
- The user switches tabs.
- The extension receives a message.
- The user changes a setting.

For our phishing project, it will coordinate automatic detection.

### 4.6. content.js — Interaction with webpages

Suppose our AI determines that a website is dangerous.

We want to display a large warning directly inside the webpage, even if the extension popup is closed.

**Does this mean that `content.js` injects content into the open webpage?**

Yes. With the appropriate permissions, Chrome runs our [content script](https://developer.chrome.com/docs/extensions/develop/concepts/content-scripts) in the open webpage. The script can then add a new HTML element, such as a warning banner, to that page.

Imagine a website with a logo and a login form. We want our warning to appear above them. When our service worker sends a warning message, our content script could run these lines:

```javascript
const warning = document.createElement("div");
warning.textContent = "Possible phishing website. Do not enter passwords.";
document.body.prepend(warning);
```

Let's look at what each line does.

1. `createElement("div")` creates an empty HTML element in memory.
2. `textContent` puts our warning message inside it.
3. **`document.body.prepend(warning)`** inserts the element at the beginning of the open webpage's body. This is the line that makes the warning part of the page.

The browser's live representation of the page is called the **Document Object Model (DOM)**. Our script changes the DOM in our tab. The original files on the website's server stay unchanged. Reloading the page removes the warning unless our extension adds it again.

A content script can:

- Display warning dialogs.
- Add buttons.
- Read permitted webpage elements.
- Communicate with the service worker.

## 5. How do these components communicate?

This is the internal architecture of our future extension.

```mermaid
flowchart TD
    A["Google Chrome"] --> B["manifest.json"]
    B --> C["Popup"]
    B --> D["Service Worker"]
    B --> E["Content Script"]

    C --> F["popup.html"]
    C --> G["popup.css"]
    C --> H["popup.js"]

    H <-->|Messages| D
    D <-->|Messages| E
    E <--> I["Current Webpage"]
    D <-->|HTTP requests| J["Python Flask API"]
```

The most important distinction to remember is:

| Component | Responsibility |
|---|---|
| Popup | Communicates with the user |
| Service Worker | Coordinates operations |
| Content Script | Interacts with the webpage |
| Flask API | Connects the extension to our AI |

## 6. How will our AI phishing project work?

According to our project report, we have two major applications.

### Application 1 — Chrome extension

Developed using JavaScript.

Responsible for collecting information and displaying results.

### Application 2 — Machine learning backend

Developed using Python.

Responsible for extracting features, recognizing logos and predicting phishing websites.

The complete architecture will look like this.

```mermaid
flowchart TD
    A["User visits a website"] --> B["Chrome Extension"]

    B --> C["Read URL"]
    B --> D["Capture screenshot"]

    C --> E["Local Flask API"]
    D --> E

    E --> F["URL Feature Extraction"]
    E --> G["Logo Recognition"]

    G --> H["Brand and Domain Matching"]

    F --> I["Our Trained Model"]
    H --> I

    I --> J{"Prediction"}

    J -->|Likely legitimate| K["Display result"]
    J -->|Phishing| L["Display warning"]

    E -->|Service unavailable| M["Unable to analyze"]
```

Our trained model will run in Python.

The extension only needs to know how to communicate with Python and display the prediction.

## 7. How can JavaScript communicate with Python?

This is probably the most important concept in the entire project.

We use something called an **API**.

Imagine that we run a Python application on our computer at this address:

```text
http://127.0.0.1:5000
```

| Part | Meaning |
|---|---|
| `http` | Communication protocol |
| `127.0.0.1` | Our own computer |
| `5000` | TCP port |
| `/predict` | Prediction endpoint |

Our extension sends an HTTP request to:

```text
http://127.0.0.1:5000/predict
```

### Step 1 — JavaScript sends information

For a simplified URL-only example:

```json
{
    "url": "https://www.google.com/"
}
```

### Step 2 — Python analyzes the information

Python extracts the features and passes them to our trained model.

### Step 3 — Python returns a response

An illustrative response could be:

```json
{
    "prediction": "legitimate",
    "phishing_probability": 0.03,
    "detection_mode": "url_only"
}
```

### Step 4 — JavaScript displays the result

🟢 **Likely Legitimate — 3% phishing probability**

This communication happens through HTTP requests using JSON data.

Our complete version will also support screenshots and brand verification. We'll keep processing local and avoid collecting credentials or storing sensitive screenshots.

## 8. How to install a Chrome extension for development

1. Place the extension files in a folder with `manifest.json` directly inside it.
2. Open Google Chrome on a desktop or laptop.
3. Enter `chrome://extensions/` in the address bar.
4. Enable **Developer mode** in the upper-right corner.
5. Click **Load unpacked**.
6. Select the folder containing `manifest.json`.
7. Click the puzzle-piece icon in Chrome's toolbar and pin the extension.
8. Open a website and click the extension icon.

## 9. Our development roadmap

| Step | What we'll do |
|---|---|
| 1. Build the popup | Display the current website's address. |
| 2. Connect to Python | Send the page information and receive a prediction from our trained model. |
| 3. Display the result | Show the result in the popup and warn the user on suspicious pages. |
