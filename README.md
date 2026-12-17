# A beginner’s guide to our Chrome phishing detector

Imagine opening a page that looks exactly like a familiar sign-in screen. The logo looks right, but the website address is unfamiliar. How could our browser help us decide whether to enter a password?

Our project combines a Chrome extension with a trained model. The extension gathers information about the page and displays the result. A Python service runs our trained model on the same computer.

## 1. What is a Chrome extension?

A Chrome extension is a small program that adds a feature to the browser. A translation extension can translate a paragraph. A password manager can fill a sign-in form. Our extension can warn us about a possible phishing page.

**Phishing** is an attempt to trick someone into revealing sensitive information, such as a password or payment details. One common example is a fake sign-in page that imitates a trusted website.

## 2. What tools do we use?

| Tool | What it does in our project |
| --- | --- |
| HTML | Defines what appears in the popup, such as a heading and a result |
| CSS | Controls the layout, colors and spacing |
| JavaScript | Reads the website address, requests a scan and displays the result |
| JSON | Represents settings and messages as named values |
| Python | Prepares the input and runs our trained model |
| Flask | Lets our extension send requests to the Python program |

The browser part uses plain HTML, CSS and JavaScript. We can build a simple popup before connecting it to Python.

## 3. What does the user see?

Our design has two places to show information.

- **Toolbar popup** — Clicking the extension icon opens a small window. It can show the website address, scan result and a **Scan again** button.
- **In-page warning** — If a scan detects a possible phishing attempt, a message can appear inside the open webpage while the popup is closed.

For example, our warning might look like this.

> **Possible phishing page**  
> The website address does not match the brand we recognized.  
> Avoid entering passwords or payment details.

A prediction can be wrong. Even a low-risk result cannot guarantee that a website is safe.

## 4. What does each file do?

Chrome loads an extension from a folder. The first four examples below work together as a small **address viewer**. The last two files explain how automatic scanning and warnings fit into the full design.

### 4.1. `manifest.json` tells Chrome how to load the extension

Chrome reads this configuration file to find the extension’s name, permissions and popup.

```json
{
  "manifest_version": 3,
  "name": "Website Address Viewer",
  "version": "1.0",
  "permissions": ["activeTab"],
  "action": {
    "default_popup": "popup.html"
  }
}
```

- `manifest_version` tells Chrome which extension format we use.
- `version` is the release number of our own extension.
- `activeTab` gives temporary access to the current tab when the user clicks our extension icon.
- `default_popup` names the page Chrome opens after that click.

This example supports a manual check. Automatic scanning requires additional configuration and permissions.

### 4.2. `popup.html` defines the popup

The popup is a small HTML page. The paragraph starts with “Reading the address…” and has an ID so JavaScript can find it.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>Website Address Viewer</title>
    <link rel="stylesheet" href="popup.css">
    <script src="popup.js" defer></script>
  </head>
  <body>
    <h1>Current website</h1>
    <p id="website">Reading the address…</p>
  </body>
</html>
```

### 4.3. `popup.css` controls the appearance

These rules give the popup a dark background and allow long addresses to wrap onto another line.

```css
body {
  width: 300px;
  padding: 16px;
  background: #18212c;
  color: #edf2fa;
  font: 16px/1.5 system-ui;
}

h1 {
  font-size: 19px;
}

#website {
  overflow-wrap: anywhere;
}
```

### 4.4. `popup.js` asks Chrome for the current address

A **URL** is the address of a page, such as `https://example.com/help`. Chrome provides functions that extensions can call to get information about browser tabs. Together, these functions are part of the Chrome Extension API.

```javascript
async function showAddress() {
  const output = document.getElementById("website");

  try {
    const [tab] = await chrome.tabs.query({
      active: true,
      currentWindow: true
    });

    if (tab?.url && /^https?:/i.test(tab.url)) {
      output.textContent = tab.url;
    } else {
      output.textContent = "Open a regular website and try again.";
    }
  } catch {
    output.textContent = "Could not read the address.";
  }
}

showAddress();
```

Here is what happens when the popup opens.

1. `getElementById("website")` finds the paragraph we created in the HTML.
2. `chrome.tabs.query` asks Chrome for the selected tab in the current window.
3. `await` pauses this function until Chrome replies. Chrome returns a list, and `[tab]` takes the first item.
4. The code checks whether the address starts with `http:` or `https:`.
5. `textContent` replaces the paragraph’s text with the address or a short message.

### 4.5. `background.js` coordinates scans

The popup closes when we click outside it. How can our extension still respond when a new page loads?

Chrome can run a **service worker**, a JavaScript file that responds to events. In our design, we call it `background.js`. Chrome can wake it when an event occurs and stop it when it becomes idle.

For example, when a page finishes loading, the worker can request a scan. If the result is suspicious, it can send a message to the content script in that tab.

### 4.6. Does `content.js` inject content into the open webpage?

**Yes.** With the appropriate permissions, Chrome can run our content script inside an open webpage. The script can then add a visible element, such as a warning banner, to that page.

There are two separate actions here.

1. **Chrome injects the script.** Chrome runs our JavaScript file in a permitted page. Running the file alone does not necessarily change anything visible.
2. **The script adds the warning.** Our code creates an HTML element and inserts it into the page’s live structure. This structure is called the **Document Object Model**, or **DOM**.

Imagine a page with a logo and a sign-in form. Our content script can place a warning above them. The original logo and form are still there.

Here is a simplified example of the code that runs when the worker sends a warning message.

```javascript
chrome.runtime.onMessage.addListener((message) => {
  if (message.type !== "SHOW_WARNING") return;
  if (document.getElementById("phishing-warning")) return;

  const banner = document.createElement("div");
  banner.id = "phishing-warning";
  banner.setAttribute("role", "alert");
  banner.textContent = "Possible phishing page. Avoid entering passwords.";
  banner.style.background = "#842323";
  banner.style.color = "white";
  banner.style.padding = "16px";

  document.body.prepend(banner);
});
```

The key line is **`document.body.prepend(banner)`**. It inserts the new element at the beginning of the webpage’s body. Until that line runs, the banner exists only in memory.

The change affects the page displayed in our tab. The files on the website’s server stay unchanged. Reloading the page removes the inserted banner unless our extension adds it again.

The page can also change or remove elements in its DOM. For that reason, our design keeps the scan result available in the extension popup too.

The example above needs a registered content script and a worker that sends the message. The four-file address viewer runs independently.

## 5. How do the parts communicate?

Follow a single scan through our design.

```mermaid
sequenceDiagram
    participant P as Popup
    participant W as Service worker
    participant A as Python service
    participant C as Content script
    P->>W: Request a scan
    W->>A: Send the URL and available screenshot
    A->>A: Run our trained model
    A-->>W: Return the result
    W-->>P: Show the result if open
    opt Possible phishing
        W->>C: Send SHOW_WARNING
        C->>C: Add a banner to the page
    end
```

For an automatic scan, a browser event starts the process at the service worker. The popup can stay closed.

## 6. What does our trained model use?

Our Python service looks at two kinds of information.

| Input | What we can learn from it |
| --- | --- |
| Website address | How long is it? How many dots or digits does it contain? |
| Screenshot of the visible page | Is there a recognizable logo? Does the website’s domain match that brand? |

A **feature** is a piece of information our model can use. For example, the hostname in `https://shop.example.com/help` is `shop.example.com`. It contains two dots. Counting them gives us one feature. That count alone tells us very little about safety.

Our Python service prepares the features in the same way they were prepared during training. It then runs **our trained model** and returns the prediction. The Chrome extension handles the browser interaction and displays the result.

Screenshots and URLs can contain private information. Our design keeps processing on the same computer and avoids saving raw screenshots or full addresses in logs.

## 7. How does JavaScript talk to Python?

An **API** is a set of ways for one program to ask another program to do something. Our Python service uses Flask to receive requests and send replies.

For example, we could use `http://127.0.0.1:5000/predict`.

| Part | Meaning |
| --- | --- |
| `127.0.0.1` | The computer running Chrome |
| `5000` | The port where our example Flask service listens |
| `/predict` | The endpoint that accepts scan requests |

Here is a simplified example showing only the address field. A full scan also includes the screenshot.

```json
{
  "url": "https://example.com/"
}
```

An example reply might look like this.

```json
{
  "prediction": "likely_legitimate",
  "phishing_probability": 0.03
}
```

The popup could display **Estimated phishing probability — 3%**. This number is an illustration. If the service cannot complete a scan, the popup should say **Unable to analyze**.

## 8. How to load an extension in Chrome

1. Save the extension files in one folder with `manifest.json` directly inside it.
2. Open Chrome on a desktop or laptop.
3. Enter `chrome://extensions/` in the address bar and press Enter.
4. Turn on **Developer mode**.
5. Click **Load unpacked**.
6. Select the folder containing `manifest.json`.
7. Open the **Extensions** menu in the toolbar and pin the extension.
8. Visit [example.com](https://example.com/) and click the extension icon to open its popup.
9. After editing the files, return to `chrome://extensions/`, click **Reload** on the extension card and refresh the test webpage.

## 9. Our project in three steps

1. **Read** — Our extension collects the webpage address and, when permitted, a screenshot.
2. **Analyze** — Our local Python service runs our trained model.
3. **Display** — Our extension shows the result and adds a warning to the page if needed.
