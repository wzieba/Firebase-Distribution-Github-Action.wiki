Firebase CLI Tools announced depreciatiation of token authentication in favor of Service Account ([source](https://github.com/firebase/firebase-tools#general)).

**This means that actions configured with `token` parameter will stop working.**

Those guides are prepared to make migration from `token` to Service Account as easy as possible. They both lead to the same but they differ with level of details. Choose what suits you best.

----

# Guide 1 - TLDR;

1. Follow instructions described in [the official documentation](https://firebase.google.com/docs/app-distribution/authenticate-service-account?platform=ios) until reaching point 3 (create and download private JSON key).
2. Create a new Secret in Github (`Settings` > `Secrets` > `Actions`) with value of content of file generated in the previous point (in sample below, the name of this secret is `CREDENTIAL_FILE_CONTENT`).
3. Update configuration of Github Action:
    1. remove `token` parameter
    2. add `serviceCredentialsFileContent` with value of secret created in point 2.

E.g.

```diff
    - name: upload artifact to Firebase App Distribution
      uses: wzieba/Firebase-Distribution-Github-Action@v1
      with:
        appId: ${{secrets.FIREBASE_APP_ID}}
-       token: ${{secrets.FIREBASE_TOKEN}}
+       serviceCredentialsFileContent: ${{ secrets.CREDENTIAL_FILE_CONTENT }}
        groups: testers
        file: app/build/outputs/apk/release/app-release-unsigned.apk
```
     
# Guide 2 - with screenshots

