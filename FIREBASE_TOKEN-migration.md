Firebase CLI Tools announced the depreciation of token authentication in favor of Service Account ([source](https://github.com/firebase/firebase-tools#general)).

**This means that actions configured with the `token` parameter will stop working as soon as a new major version of `firebase-tools` is released.**

Those guides are prepared to make migration from `token` to Service Account as easy as possible. They both lead to the same result but they differ in the level of detail. Choose what suits you best.

----

# Guide 1 - TLDR;

1. Follow the instructions described in [the official documentation](https://firebase.google.com/docs/app-distribution/authenticate-service-account?platform=ios) until reaching point 3 (create and download private JSON key).
2. Create a new Secret in GitHub (`Settings` > `Secrets` > `Actions`) with the value of the content of the file generated in the previous point (in the sample below, the name of this secret is `CREDENTIAL_FILE_CONTENT`).
3. Update configuration of Github Action:
    1. remove the `token` parameter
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
     
# Guide 2 - the same but with screenshots

1. Open [Google Cloud Console](https://console.cloud.google.com/projectselector2/iam-admin/serviceaccounts)
2. Select your project
<img width="700" alt="Screenshot 2022-10-22 at 23 24 23" src="https://user-images.githubusercontent.com/5845095/197363164-f0003da6-7dbf-4dbd-993b-fb2859c3a58a.png">

3. Click on `Create Service Account`
<img width="700" alt="Screenshot 2022-10-22 at 23 25 22" src="https://user-images.githubusercontent.com/5845095/197363188-98a57093-6aab-4a5f-a8f8-c2464093c7d5.png">

4. Enter some account name, press `Create and continue`
<img width="700" alt="Screenshot 2022-10-22 at 23 26 38" src="https://user-images.githubusercontent.com/5845095/197363192-6fb4393b-ef6c-4c3d-af08-f2f00e7d5ae6.png">

5. Select `Firebase App Distribution Admin` in `Role` input and click `Done`
<img width="700" alt="Screenshot 2022-10-22 at 23 27 53" src="https://user-images.githubusercontent.com/5845095/197363214-ca7de36b-1868-4f84-a561-eaf4638bf107.png">

6. Then, on the list of accounts find your newly created service account. Click on 3-dots menu and click on `Manage keys`
<img width="700" alt="Screenshot 2022-10-22 at 23 29 36" src="https://user-images.githubusercontent.com/5845095/197363247-e4d6a2b5-d6b7-434d-899f-2afb8c3824c2.png">

7. Click on `Add key` and then `Create new key`
<img width="700" alt="Screenshot 2022-10-22 at 23 30 40" src="https://user-images.githubusercontent.com/5845095/197363258-7b7484bd-478f-46b9-93f7-034ea7109270.png">

8. Select type `JSON` and click `Create`
<img width="624" alt="Screenshot 2022-10-22 at 23 30 46" src="https://user-images.githubusercontent.com/5845095/197363274-6586c657-eb68-4409-a48d-210ae59de801.png">

9. After that, the file should be downloaded to your disk. Open the file, and copy its content.
10. Go to GitHub > your repository > `Settings` > `Secrets` > `Actions`
11. Create a new secret. Name it e.g. `CREDENTIAL_FILE_CONTENT`. The value of the secret is the content from the file copied in point 9.
12. Save the secret. **Important!** Remember to remove the fetched file from your disk or store it in some secure place.
13. Update the configuration of your GitHub Actions. E.g.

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
