# Troubleshooting

A guide dedicated for trying to troubleshoot Cultivation.

## The launcher doesn't appear to open.

Try running the launcher with **administrative privileges**.\
If this fixes your issue, you can force enable it in the **Compatability**\
tab for the launcher's executable.

If it still does not open you likely do not have webview2. Download the `Evergreen Standalone Installer` for your system (typically `x64`) from the webview2 page and run it to install. https://developer.microsoft.com/en-us/microsoft-edge/webview2/#download-section

***

![webview2Install](https://user-images.githubusercontent.com/107363768/222927245-248667e3-ef44-4cca-aec6-e747f2749414.png)

***

## Unable to play on `localhost`.

Make sure your server is running with **encryption disabled** and `useInRouting` to **false**.\
Additionally, make sure Cultivation **is set to not use HTTPS**.

## "I can't do anything requiring the internet after closing Cultivation!"

You probably didn't close Cultivation properly.\
Go to your _Windows Settings_, then _Network_, then _Proxy_, then _Manual Proxy Setup_, and turn off _Use a proxy server_.

***

![windowsProxy](https://user-images.githubusercontent.com/107363768/222927324-00612675-2f91-4bc7-b5a0-f66bef4f225f.png)

***
