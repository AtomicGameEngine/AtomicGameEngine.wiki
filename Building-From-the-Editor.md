### Android Deployment - Building From the Editor

Once the [setup steps](Android-Deployment-Setup) are completed, the project is ready to be deployed from the editor.

---

#### 1. Name the Application

* **Shift + Ctrl (Cmd ) + B** – Opens the Build Settings dialog. Click the Android icon and then select Set Current Platform.
* Assign App Name, App Package (_a unique name using app store naming guidelines_), Company Name, and Product Name.

#### 2. Add the Paths to the Build Settings

* Assign the Android SDK Path. Once this is selected the API Level should update automatically.
* Assign the Ant Path
* Assign the JDK Root (_windows only_)
* Click Ok to save the changes.

#### 3. Build the Project

* **Ctrl (Cmd) + B** – Opens the Build window
* Choose a folder to save the deployment. The Android-Build folder will be generated here, this folder  contains the application's libraries and serialized assets.
* Click Build  

The application will launch on device once the build is complete.