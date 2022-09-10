# Troubleshooting Actual issues in Edge browser

## Common Problems

<a name="wasm" />"A problem loading the app in this browser version."
1. Check the browser console. If it has an error reading
   ```
   Error: no native wasm support detected
   ```
   Edge (assuming you have a recent version) may be disabling WASM for your Actual domain. This
   seems to be standard behavior for their security features.

   To mitigate this, we will add an exception.
   1. Open Edge's settings and navigate to the section labeled "Enhance your security on the web".
   1. Select the arrow adjacent to "Exceptions":
   [[img/edge-security-00.png]]
1. Click the "Add a site" button and enter the domain where your Actual instance is hosted:
   [[img/edge-security-01.png]]
