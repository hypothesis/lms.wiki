The Hypothesis LMS app includes an optional feature for Canvas which allows users to select PDFs from their Canvas course file repository. Enabling this feature requires [creating a Canvas developer key](https://web.hypothes.is/help/creating-canvas-developer-credentials-for-the-hypothesis-lms-app/) before proceeding with app installation. 

Canvas allows admins to [create scoped developer keys](https://canvas.instructure.com/doc/api/file.developer_keys.html), so that external apps and tools are not granted access to any data that is not required for the app/tool to function. Our LMS app does not currently [specify scopes when it requests an OAuth token](https://canvas.instructure.com/doc/api/file.oauth_endpoints.html#annotations:gUGvasCWEeizaduERuybMg), so [scoped dev keys do not yet work](https://github.com/hypothesis/lms/issues/256). 

Canvas admins should know that the Canvas File Picker accesses the following Canvas API endpoints:

1. The [List Files API](https://canvas.instructure.com/doc/api/files.html#method.files.api_index) (to show the teacher the list of Canvas files to choose from)
2. The [Inline Preview URL API](https://canvas.instructure.com/doc/api/files.html#method.files.public_url) (to get a "public" URL for the file so we can show the file to the user and let them annotate it)

If a Canvas developer key is not provided during the app install process, users will still be able to create Hypothesis-enabled readings with public URLs and PDFs from their Google Drive accounts. 
