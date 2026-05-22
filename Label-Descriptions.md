Github only allows label descriptions to be 100 characters long. We want to use longer descriptions to make the lable's meaning more clear. As a compromise, we use this page to for our long descriptions.

[All Labels](https://github.com/w3c/webextensions/labels)

## [`topic: activeTab`](https://github.com/w3c/webextensions/issues?q=label%3A%22topic%3A%20activeTab%22) <a id="activetab"></a>

The `activeTab` permission allows an extension to receive temporary host permission in response to a user invocation (action click, keyboard shortcut, etc.). This is concept is related to but distinct from host permissions.

See also: [`topic: run-on-click`](#run-on-click)

## [`topic: run-on-click`](https://github.com/w3c/webextensions/issues?q=label%3A%22topic%3A%20run%20on%20click%22) <a id="run-on-click"></a>

"Run on click" is the behavior where a browser will, when an extension doesn't have host permissions, receive a user invocation (action click, keyboard shortcut, etc.), grant activeTab permissions on the current page, and late-inject the content scripts declared in the extension's manifest. This is related to but distinct from [`topic: activeTab`](#activetab). 

See also: [`topic: activeTab`](#activetab)

