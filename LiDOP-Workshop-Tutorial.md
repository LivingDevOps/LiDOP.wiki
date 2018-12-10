## Step 1 Create Service
**Use Jenkins**
1. Go to Environment <br/>
2. Use Create_Service and build with Parameters for each Service <br/>
 a. Selenium <br/>
 b. SonarQube <br/>


## Step 2 Load Plugins
1. Go to LiDOP <br/>
2. Load Plugin <br/>
3. Build with Parameters <br/>
 a. Select Repo <br/>
 b. Set Clone Repo (Tick CopyRepository)<br/>
 c. Build the pipeline<br/>


## Step 3 Build App
1. Move back to the Jenkins main overview <br/> 
2. Select your {PROJECTNAME} folder <br/>
3. Select [Build_Application] pipeline <br/>
4. Build Now<br/>


## Step 4 Check Demo Page
1. Check build history to find the link [goto APP] <br/>
2. Right-click on APP and open in new TAB <br/>
3. See the demo page displayed <br/>

## Step 5 Change Demo Page
**Use GitBucket**  
1. Sign in <br/>
2. DemoProject/app/src/app.js <br/>
3. Change message in Line 19 <br/>
4. Checkin<br/>


## Step 6 Pipeline Check
1. Check pipeline in Jenkins <br/>
2. Check App page <br/>


## Step 7 Check Test GitBucket
**Use GitBucket**
